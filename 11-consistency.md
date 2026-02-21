# ZooKeeper: Consistency Guarantees

## Consistency Model: FIFO + Linearizability

ZooKeeper provides strong consistency guarantees, not eventual consistency like some systems.

### Four Guarantees

#### 1. **Linearizability for Writes**

```
Writes are atomic and ordered globally.

Client A:
  set /counter "2"  → committed at t=100ms
           │
           ▼
Client B:
  get /counter     → will read "2" (t ≥ 100ms)

NO POSSIBILITY of:
  Client B reading "2" then "1"
  (Once written, always observed)
```

### 2. **FIFO Client Order**

```
Same client's operations appear in order:

Client A:
  Operation 1: create /a "1"    → Succeeds
  Operation 2: set /a "2"       → Sees "1" first
  Operation 3: create /b /a    → Sees "2"

Even if operations go to different servers!
ZooKeeper guarantees ordering.
```

### 3. **Atomicity**

```
Each read/write is atomic:
└─ No torn reads (partial data)
└─ No torn writes (partial updates)

Example: Writing 1MB data
ZooKeeper writes all at once (within 1MB limit)
Reader either sees all or nothing
```

### 4. **Durability**

```
Once write returns to client:
├─ Written to leader's disk
├─ Replicated to majority of followers
├─ Survives server crashes
└─ Survives network partitions
```

## CAP Theorem Application

```
ZooKeeper is CP (Consistency + Partition Tolerance)
                NOT A (Availability)

      ┌─────────────────────┐
      │  Consistency (C) ✓  │
      │  Availability (A) ✗ │
      │  Partition Tol (P)✓ │
      └─────────────────────┘

What this means:

1. CONSISTENCY: Strong consistency always
   ├─ All clients see same state
   └─ No stale reads

2. PARTITION TOLERANCE: Survives network split
   ├─ Continues if minority isolated
   ├─ Stops if minority has quorum?
   │  NO - stops if MAJORITY isolated
   └─ Ensures split-brain impossible

3. AVAILABILITY: Sacrificed
   ├─ Becomes unavailable during partition
   │  (when majority unreachable)
   └─ Acceptable tradeoff for consistency
```

## Zxid (Zookeeper Transaction ID)

### What is Zxid?

```
64-bit number tracking all transactions.

Structure:
┌─ Bits 0-31: Message Counter
│                (increments)
└─ Bits 32-63: Epoch
                (increments on leader election)

Example: 0x100000001
└─ Epoch: 0x1 = 1st leader
└─ Counter: 0x1 = 1st message
```

### Zxid Properties

```
MONOTONIC INCREASE:
  Operation 1: Zxid = 0x100000001
  Operation 2: Zxid = 0x100000002
  Operation 3: Zxid = 0x100000003
  
           └─ Always increasing!
           └─ Can order operations by Zxid

LEADER ELECTION TRACKED:
  Server 1 leads: Zxid = 0x100000000
  Server 2 leads: Zxid = 0x200000000
  Server 3 leads: Zxid = 0x300000000
  
           └─ Epoch changes per leader
```

### Zxid in Znode Stat

```bash
zkCli> get -s /app/config
data_here
cZxid = 0x100000005    # Created with Zxid 5
ctime = ...            # Creation time
mZxid = 0x100000012    # Last modified with Zxid 12
mtime = ...            # Modification time
pZxid = 0x100000012    # Last child modified
```

## Read/Write Ordering

### Write Path (Slower, But Ordered)

```
Client                Leader         Followers
  │                    │              │    │
  ├─ SET request ─────>│              │    │
  │                    │              │    │
  │                    ├─ Broadcast ─────>├─>
  │                    │              │    │
  │                    ├─ Broadcast ─────>├─>
  │                    │              │    │
  │          <─ ACK ───┤── (quorum)   │    │
  │                    │              │    │
  │          <─────────┤ Zxid confirmed   │
  │ (Ordered!)         │              │    │

Guarantee: Write ordered with Zxid
           All servers eventually see same state
```

### Read Path (Fast, Local)

```
Client                Server
  │                    │
  ├─ GET request ─────>│
  │                    │
  │      <─ Data ──────┤
  │   (from local cache)

Question: Can I read stale data?
Answer: Depends on implementation!
```

## Detecting Consistency Issues

### Sync (Read-After-Write)

```java
// Problem: Client writes, then other client reads
// What if second client hits different server
// that hasn't received the update yet?

// Solution: Use sync() before read
zk.setData("/config", "new_data", -1);
zk.sync();  // Wait for all servers updated

byte[] data = zk.getData("/config", null, null);
// Now guaranteed to see latest data
```

## Consistency vs Availability Tradeoff

### Scenario: Network Partition

```
5-Server Ensemble
Partition occurs:

Before:    All connected
           ├─ Server 1
           ├─ Server 2  
           ├─ Server 3
           ├─ Server 4
           └─ Server 5

After partition:
Majority Side:      Minority Side:
├─ Server 1 ✓       ├─ Server 4
├─ Server 2 ✓       └─ Server 5
└─ Server 3 ✓
  (3 servers, has quorum)
  OPERATIONAL ✓

  (2 servers, no quorum)
  UNAVAILABLE ✗

Result:
YES: Majority side continues operations
NO:  Minority side cannot serve requests
     (Prevents split-brain!)
```

## Ordering Guarantees in Detail

### Single Client Ordering

```
Client writes:
  1. set /order "1" → Zxid A
  2. set /order "2" → Zxid B (B > A)
  3. set /order "3" → Zxid C (C > B)

If same client reads:
  Always sees in order: "1", then "2", then "3"
  Never sees: "3" then "2" then "1"
```

### Cross-Client Ordering

```
Servers see globally ordered updates:

Client A: set /x "1" → Zxid 100
Client B: set /y "2" → Zxid 101
Client C: get /x, /y → sees both with Zxid order

All servers agree on order!
```

## Consistency Issues to Avoid

### Issue 1: Stale Read from Follower

```
Client A:              Server1 (Leader)
  write "v2"  ────────>│
             <─ ACK ───┤
                       │
                       ├─ Replicate ──> Server2
                           (slow network)

Client B:
  read from Server2:   Server2 (Follower)
  └─ sees "v1"        (hasn't received "v2" yet)
      (stale!)

Solution:
  A) Use sync() before read
  B) Read from leader
  C) Wait for Zxid propagation
```

### Issue 2: Session Timeout Loss

```
Client A:
  set /config "v2" → Succeeds
                    (ephemeral znode created)
  
  Network fails > 30s timeout
  Session expires
                    
  Ephemeral znode deleted!
  Data lost!
  
Solution:
  A) Handle session expiration
  B) Auto-reconnect logic
  C) Increase timeout if needed
```

## Testing Consistency

```java
public class ConsistencyTest {
    public static void main(String[] args) throws Exception {
        ZooKeeper zk1 = new ZooKeeper("server1:2181", 3000, e->{});
        ZooKeeper zk2 = new ZooKeeper("server2:2181", 3000, e->{});
        
        // Write via server 1
        zk1.setData("/test", "value1".getBytes(), -1);
        
        // Read via server 2 - might be stale
        byte[] data = zk2.getData("/test", null, null);
        
        // Ensure consistency
        zk2.sync();  // Force sync to latest
        data = zk2.getData("/test", null, null);
        
        assert new String(data).equals("value1");
        System.out.println("Consistency verified!");
    }
}
```

## Summary of Guarantees

| Guarantee | What | Implication |
|-----------|------|-------------|
| **Linearizable writes** | Ordered globally | All see same update order |
| **FIFO reads** | Client sees own writes | No backwards time travel |
| **Atomicity** | All or nothing | No partial updates |
| **Durability** | Persisted to majority | Survives failures |

## Key Takeaways

```
ZooKeeper offers:
✓ Strong consistency (CP model)
✓ Total ordering with Zxid
✓ FIFO client ordering
✓ Durable updates

Trade-off:
✗ Loses availability during partitions
✗ Slower writes than eventually-consistent
✓ But suitable for coordination

When to use:
✓ Need strong consistency
✓ Small cluster coordination
✓ Configuration management
✗ High availability is critical
✗ Massive scale (100k+ nodes)
```

## Next Steps

1. Learn performance tuning
2. Explore clustering strategies
3. Understand internal mechanisms
