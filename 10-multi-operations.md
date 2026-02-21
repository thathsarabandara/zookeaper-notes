# ZooKeeper: Multi-Operations (Atomic Transactions)

## What is Multi Operation?

A **multi operation** performs multiple znode operations **atomically** - either all succeed or all fail.

```
Single Operation:
create /app/config → OK
set /app/status → OK
create /app/logs → FAIL!
        ↓
Result: /app/config ✓, /app/status ✓, /app/logs ✗
        (Partial update - inconsistent!)

Multi Operation:
[create /app/config,
 set /app/status,  
 create /app/logs]
        ↓
If ANY fails:
  ALL rolled back!
        ↓
Result: /app/config ✗, /app/status ✗, /app/logs ✗
        (Atomic - all or nothing!)
```

## Multi Operation Syntax (Java)

```java
import org.apache.zookeeper.Op;
import org.apache.zookeeper.OpResult;

List<Op> ops = new ArrayList<>();

// Add operations to list
ops.add(Op.create(path, data, acl, mode));
ops.add(Op.setData(path, data, version));
ops.add(Op.delete(path, version));
ops.add(Op.check(path, version));

// Execute atomically
List<OpResult> results = zk.multi(ops);

// Check results
for (OpResult result : results) {
    if (result instanceof OpResult.CreateResult) {
        String path = ((OpResult.CreateResult) result).getPath();
        System.out.println("Created: " + path);
    }
}
```

## Multi Operation Types

### 1. Create Operation

```java
Op.create("/app/config", 
         "data".getBytes(),
         ZooDefs.Ids.OPEN_ACL_UNSAFE,
         CreateMode.PERSISTENT);
```

### 2. SetData Operation

```java
Op.setData("/app/status", 
          "new-data".getBytes(),
          2);  // version (use -1 for any)
```

### 3. Delete Operation

```java
Op.delete("/app/logs", 
         -1);  // version
```

### 4. Check Operation

```java
// Check condition without modifying
Op.check("/app/config", 1);  // Fails if version != 1
```

## Real Examples

### Example 1: Transactional Update (Insert Configuration)

```java
public void insertConfigTransaction(String appName, 
                                   String configData) 
        throws Exception {
    List<Op> ops = new ArrayList<>();
    
    // Create app directory
    ops.add(Op.create("/apps/" + appName,
        "".getBytes(),
        ZooDefs.Ids.OPEN_ACL_UNSAFE,
        CreateMode.PERSISTENT));
    
    // Create config
    ops.add(Op.create("/apps/" + appName + "/config",
        configData.getBytes(),
        ZooDefs.Ids.OPEN_ACL_UNSAFE,
        CreateMode.PERSISTENT));
    
    // Create status
    ops.add(Op.create("/apps/" + appName + "/status",
        "inactive".getBytes(),
        ZooDefs.Ids.OPEN_ACL_UNSAFE,
        CreateMode.PERSISTENT));
    
    // Execute all or nothing
    try {
        List<OpResult> results = zk.multi(ops);
        System.out.println("All operations succeeded!");
        for (OpResult result : results) {
            if (result instanceof OpResult.CreateResult) {
                System.out.println("Created: " + 
                    ((OpResult.CreateResult) result).getPath());
            }
        }
    } catch (KeeperException e) {
        System.out.println("Transaction failed, all rolled back");
        throw e;
    }
}
```

### Example 2: Compare-and-Swap Update

```java
public void compareAndSwap(String path, String newValue, 
                          int expectedVersion) 
        throws Exception {
    List<Op> ops = new ArrayList<>();
    
    // Check: only proceed if version matches
    ops.add(Op.check(path, expectedVersion));
    
    // If check passes, update
    ops.add(Op.setData(path, newValue.getBytes(), expectedVersion));
    
    try {
        List<OpResult> results = zk.multi(ops);
        System.out.println("Update successful");
    } catch (KeeperException.BadArgumentsException e) {
        // Check failed - version mismatch
        System.out.println("Version mismatch, update failed");
    }
}
```

### Example 3: Move Service (Atomic Rename)

```java
public void moveService(String oldPath, String newPath) 
        throws Exception {
    Stat stat = new Stat();
    byte[] data = zk.getData(oldPath, false, stat);
    
    List<Op> ops = new ArrayList<>();
    
    // Create at new location
    ops.add(Op.create(newPath, data,
        ZooDefs.Ids.OPEN_ACL_UNSAFE,
        CreateMode.PERSISTENT));
    
    // Check old location hasn't changed
    ops.add(Op.check(oldPath, stat.getVersion()));
    
    // Delete old location
    ops.add(Op.delete(oldPath, stat.getVersion()));
    
    try {
        zk.multi(ops);
        System.out.println("Service moved atomically");
    } catch (KeeperException e) {
        System.out.println("Move failed");
        // Data consistency maintained!
    }
}
```

### Example 4: Batch Job Submission

```java
public void submitJobs(List<String> jobs) throws Exception {
    List<Op> ops = new ArrayList<>();
    
    // Add all jobs atomically
    for (int i = 0; i < jobs.size(); i++) {
        ops.add(Op.create("/queue/job",
            jobs.get(i).getBytes(),
            ZooDefs.Ids.OPEN_ACL_UNSAFE,
            CreateMode.PERSISTENT_SEQUENTIAL));
    }
    
    // Add completion marker
    ops.add(Op.create("/batches/" + System.currentTimeMillis(),
        "".getBytes(),
        ZooDefs.Ids.OPEN_ACL_UNSAFE,
        CreateMode.PERSISTENT));
    
    try {
        List<OpResult> results = zk.multi(ops);
        System.out.println("All jobs submitted: " + results.size());
    } catch (KeeperException e) {
        System.out.println("Batch submission failed");
    }
}
```

## Multi Operation Guarantees

### Atomicity

```
ALL operations in multi succeed → All committed
FIRST operation fails            → ALL rolled back
LATER operation fails            → ALL rolled back

No partial updates possible!
```

### Example Failure Handling

```java
List<Op> ops = new ArrayList<>();

// Operation 1: Create parent
ops.add(Op.create("/app", "".getBytes(), acl, PERSISTENT));

// Operation 2: Create child (parent doesn't exist yet!)
ops.add(Op.create("/app/config", data.getBytes(), acl, PERSISTENT));

// Operation 3: Update sibling
ops.add(Op.setData("/other", data.getBytes(), -1));

try {
    zk.multi(ops);
} catch (KeeperException.NoNodeException e) {
    // Parent creation succeeded but child failed
    // Parent creation is ROLLED BACK
    // Result: /app doesn't exist
}
```

## Size Limitations

```
Multi operation rules:

├─ Maximum: ~64Kb per request
│  (includes all operations combined)
│
├─ Each operation counted:
│  ├─ Create: path + data + acl info
│  ├─ SetData: path + data
│  └─ Delete: path + version info
│
└─ Typical limits:
   ├─ Can batch 10-100 creates/updates
   └─ Minimize data to maximize operations
```

## Performance Comparison

### Individual Operations (3 operations)

```java
// 3 network round-trips
zk.create("/a", data1, acl, mode);    // RTT #1
zk.create("/b", data2, acl, mode);    // RTT #2  
zk.create("/c", data3, acl, mode);    // RTT #3

// Total latency: 3 × (network latency + processing)
```

### Multi Operation (3 operations)

```java
// 1 network round-trip
List<Op> ops = new ArrayList<>();
ops.add(Op.create("/a", data1, acl, mode));
ops.add(Op.create("/b", data2, acl, mode));
ops.add(Op.create("/c", data3, acl, mode));

zk.multi(ops);  // RTT #1

// Total latency: 1 × (network latency + processing)
// ~3x faster!
```

## Multi Operation State Machine Example

### Scenario: Account Transfer

```
Account A:   $100
Account B:   $50
Transfer:    $20 from A to B

Using multi operation:

ops.add(Op.setData("/account/A", 
        "$80".getBytes(), versionA));  // Debit

ops.add(Op.setData("/account/B", 
        "$70".getBytes(), versionB));  // Credit

ops.add(Op.create("/transfers/123",
        "A->B $20".getBytes(), acl, PERSISTENT));  // Log

zk.multi(ops);

Result:
✓ Both accounts updated
✓ Transfer logged
✓ Atomic guarantee!

If EITHER account version changed:
✗ ALL rolled back
✗ Accounts stay at original values
✓ Consistency maintained!
```

## Idempotency in Multi

```java
// Safe to retry failed multi operation
while (true) {
    try {
        List<Op> ops = buildOperations();
        zk.multi(ops);
        break;  // Success
    } catch (KeeperException.BadVersionException e) {
        // Version changed, refresh and retry
        refreshVersions();
        continue;
    } catch (KeeperException.NodeExistsException e) {
        // Node already exists - safe to assume success
        break;
    } catch (KeeperException e) {
        // Unexpected error
        throw e;
    }
}
```

## Multi Operation Limits

```
⚠️ IMPORTANT LIMITATIONS:

1. Can't mix conditional and non-conditional
   ├─ Can't use Op.check() with high confidence
   └─ Better to use version checks in setData

2. Operations must be independent
   ├─ Can't rely on side effects from previous ops
   └─ Each op succeeds isolated

3. Error handling is all-or-nothing
   ├─ No partial success information
   └─ Failed op doesn't indicate which one

4. Ordering matters
   ├─ Check before create/update
   └─ Delete last
```

## Best Practices

```
DO:
✓ Use multi for related operations
✓ Batch operations for performance
✓ Handle all-or-nothing semantics
✓ Use version checks for safety
✓ Document dependencies
✓ Test failure modes

DON'T:
✗ Over-complicate multi operations
✗ Exceed ~64Kb payload
✗ Assume operation order outside multi
✗ Ignore version conflicts
✗ Use multi for unrelated operations
```

## Summary

| Aspect | Benefit |
|--------|---------|
| **Atomicity** | All-or-nothing guarantee |
| **Performance** | Single network round-trip |
| **Safety** | Prevent partial updates |
| **Consistency** | Maintains data integrity |

## Next Steps

1. Learn consistency guarantees
2. Understand partitioning & CAP
3. Explore clustering strategies
