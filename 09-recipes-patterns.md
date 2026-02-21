# ZooKeeper: Recipes & Common Patterns

## What are Recipes?

**Recipes** are proven patterns for solving common distributed system problems using ZooKeeper primitives.

## Recipe 1: Distributed Lock

### Lock Pattern Using Sequential Ephemeral Znodes

```
Lock Acquisition Process:

1. Request lock
         │
         ▼
2. Create sequential ephemeral znode
   /locks/lock0000000001
         │
         ▼
3. Check if you're first in sorted list
   /locks → [lock0000000000, lock0000000001, lock0000000002]
              ↑───────────────
              First? GRANTED!
              
   If not first, watch previous node
         │
         ▼
4. Wait for watch notification (previous deleted)
   /locks → [lock0000000001, lock0000000002]
              ↑────────────
              Now first? GRANTED!
         │
         ▼
5. Lock acquired! Perform critical section
         │
         ▼
6. Release: Delete your sequential znode
   /locks → [lock0000000002]
```

### Java Implementation

```java
import org.apache.zookeeper.*;
import org.apache.zookeeper.data.Stat;
import java.util.Collections;
import java.util.List;

public class DistributedLock {
    private ZooKeeper zk;
    private String lockPath;
    private String lockNode;
    
    public DistributedLock(ZooKeeper zk, String path) {
        this.zk = zk;
        this.lockPath = path;
    }
    
    // Acquire lock
    public void lock() throws Exception {
        // Step 1: Create sequential ephemeral znode
        lockNode = zk.create(
            lockPath + "/lock-",
            "locked".getBytes(),
            ZooDefs.Ids.OPEN_ACL_UNSAFE,
            CreateMode.EPHEMERAL_SEQUENTIAL
        );
        System.out.println("Created: " + lockNode);
        
        // Step 2: Wait until we're first
        while (!tryAcquire()) {
            Thread.sleep(100);
        }
        System.out.println("Lock acquired!");
    }
    
    private boolean tryAcquire() throws Exception {
        // Get all locks
        List<String> locks = zk.getChildren(lockPath, false);
        Collections.sort(locks);
        
        // Extract node name (remove path prefix)
        String myNode = lockNode.substring(lockPath.length() + 1);
        
        if (locks.get(0).equals(myNode)) {
            // We're first!
            return true;
        }
        
        // Watch previous node
        int myIndex = locks.indexOf(myNode);
        String prevNode = locks.get(myIndex - 1);
        String prevPath = lockPath + "/" + prevNode;
        
        // Set watch on previous node
        try {
            zk.exists(prevPath, event -> {
                System.out.println("Previous node changed: " + event);
            });
        } catch (KeeperException.NoNodeException e) {
            // Previous node already deleted, we might be next
            return tryAcquire();
        }
        
        return false;
    }
    
    // Release lock
    public void unlock() throws Exception {
        if (lockNode != null) {
            zk.delete(lockNode, -1);
            System.out.println("Lock released: " + lockNode);
        }
    }
}

// Usage:
DistributedLock lock = new DistributedLock(zk, "/locks");
lock.lock();
try {
    // Critical section - only one thread/process
    System.out.println("In critical section");
    Thread.sleep(5000);
} finally {
    lock.unlock();
}
```

### Python (Using Kazoo)

```python
from kazoo.client import KazooClient
from kazoo.recipe.lock import Lock

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# Create lock
lock = Lock(zk, "/locks/resource1")

# Acquire lock
with lock:
    print("Lock acquired")
    # Critical section
    time.sleep(5)
    print("Lock released")
```

## Recipe 2: Leader Election

### Election with Guaranteed Leadership

```
Election Process:

All candidates create sequential ephemeral znodes:
/election/node0000000001
/election/node0000000002
/election/node0000000003

Server 1 watches /election
          ↓
Finds node0000000001 is FIRST
          ↓
Server 1 = LEADER ✓

Server 2 watches /election
          ↓
Finds node0000000003 is FIRST (wait, that's node0000000001!)
          ↓
Watches node0000000002 (previous node)
          ↓
When node0000000002 deleted:
  Check again...
  Now node0000000003 is FIRST
  Server 2 = LEADER ✓

Server 3 watches node0000000002
  When deleted, Server 3 becomes LEADER
```

### Java Implementation

```java
public class LeaderElection {
    private ZooKeeper zk;
    private String electionPath = "/election";
    private String myNode;
    private boolean isLeader = false;
    private Runnable onLeader;
    private Runnable onFollower;
    
    public LeaderElection(ZooKeeper zk, Runnable onLeader, 
                         Runnable onFollower) {
        this.zk = zk;
        this.onLeader = onLeader;
        this.onFollower = onFollower;
    }
    
    public void startElection(String serverId) throws Exception {
        // Create sequential ephemeral znode
        myNode = zk.create(
            electionPath + "/" + serverId + "-",
            serverId.getBytes(),
            ZooDefs.Ids.OPEN_ACL_UNSAFE,
            CreateMode.EPHEMERAL_SEQUENTIAL
        );
        
        System.out.println("Entered election: " + myNode);
        
        // Start monitoring
        monitorLeadership();
    }
    
    private void monitorLeadership() throws Exception {
        while (true) {
            try {
                List<String> nodes = zk.getChildren(
                    electionPath,
                    event -> {
                        if (event.getType() == 
                            Watcher.Event.EventType.NodeChildrenChanged) {
                            try {
                                monitorLeadership();
                            } catch (Exception e) {
                                e.printStackTrace();
                            }
                        }
                    }
                );
                
                Collections.sort(nodes);
                String myNodeName = myNode.substring(
                    electionPath.length() + 1);
                
                if (nodes.get(0).equals(myNodeName)) {
                    // I'm the leader!
                    if (!isLeader) {
                        isLeader = true;
                        System.out.println("I am the LEADER!");
                        onLeader.run();
                    }
                    break;
                } else {
                    // I'm a follower
                    if (isLeader) {
                        isLeader = false;
                        System.out.println("I am a FOLLOWER");
                        onFollower.run();
                    }
                    break;
                }
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}

// Usage:
LeaderElection election = new LeaderElection(
    zk,
    () -> System.out.println("Became leader - start operations"),
    () -> System.out.println("Became follower - stop operations")
);
election.startElection("server1");
```

### Python (Using Kazoo)

```python
from kazoo.client import KazooClient
from kazoo.recipe.election import Election

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# Create election
election = Election(zk, "/election", identifier="server1")

# This blocks until leadership is acquired
election.run(
    lambda: print("I'm the leader!"),
    lambda: print("I'm a follower")
)
```

## Recipe 3: Barrier

### Synchronization Point

```
Barrier Pattern:

Process 1: Ready!
           │
           ├─→ Create /barrier/p1 (ephemeral)
           │   Wait for /barrier to have N members
           │   BLOCKED...
           │
Process 2: Ready!
           │
           ├─→ Create /barrier/p2 (ephemeral)
           │   Check: /barrier members = [p1, p2]
           │   Still waiting...
           │   BLOCKED...
           │
Process 3: Ready!
           │
           ├─→ Create /barrier/p3 (ephemeral)
           │   Check: /barrier members = [p1, p2, p3]
           │   All 3 here! RELEASE ✓
           │
Results:
Process 1 ← Unblocked!
Process 2 ← Unblocked!
Process 3 ← Unblocked!

All proceed together!
```

### Python Implementation

```python
from kazoo.client import KazooClient
from kazoo.recipe.barrier import Barrier

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# Create barrier for 3 processes
barrier = Barrier(zk, "/barrier", min_participants=3)

print("Waiting for 3 processes...")
barrier.wait()  # Blocks until 3 processes enter
print("All processes ready, proceeding!")
```

## Recipe 4: Queue

### FIFO Queue Processing

```
Producer adds jobs:
create -s /queue/job "process_email"
         ↓
/queue → [job0000000000]

create -s /queue/job "backup_db"
         ↓
/queue → [job0000000000, job0000000001]

Consumer processes in order:
1. Get first child: job0000000000
2. Process: process_email
3. Delete: /queue/job0000000000
4. Next: job0000000001
```

### Python Implementation

```python
from kazoo.client import KazooClient
from kazoo.recipe.queue import Queue

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

queue = Queue(zk, "/queue")

# Producer
queue.put(b"task1")
queue.put(b"task2")
queue.put(b"task3")

# Consumer (blocks until item available)
item = queue.get()  # Returns b"task1"
print(f"Processing: {item}")

item = queue.get()  # Returns b"task2"
print(f"Processing: {item}")
```

## Recipe 5: Counter

### Shared Counter

```
Multiple processes increment shared counter:

/counter data: 10

Process A:
  value = get /counter
  set /counter (value + 1)
  
Process B:
  value = get /counter
  set /counter (value + 1)

Problem: Lost updates! A and B both read 10, set to 11.

Solution: Atomic counter recipe (See Advanced)
```

### Simple Shared Counter

```python
from kazoo.client import KazooClient
from kazoo.recipe.counter import Counter

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

counter = Counter(zk, "/counter", default=0)

# Atomic increment
counter += 1
counter += 1
print(f"Counter value: {counter.value}")
```

## Recipe Summary Table

| Recipe | Problem | Solution |
|--------|---------|----------|
| **Lock** | Mutual exclusion | Sequential znodes |
| **Election** | Single leader | First in sorted list |
| **Barrier** | Synchronization | Wait for all | 
| **Queue** | Job ordering | Sorted children |
| **Counter** | Atomic ops | Watchers |

## Best Practices

```
DO:
✓ Use Kazoo recipes (production-tested)
✓ Handle watch failures gracefully
✓ Set reasonable timeouts
✓ Clean up failed nodes manually if needed

DON'T:
✗ Implement recipes from scratch unless necessary
✗ Assume locks are fair (they are with this pattern)
✗ Hold locks longer than needed
✗ Create too many sequential znodes
```

## Next Steps

1. Learn Multi operations (atomic transactions)
2. Understand consistency guarantees
3. Explore clustering and ensemble
