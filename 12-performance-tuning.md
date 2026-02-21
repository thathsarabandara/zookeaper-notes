# ZooKeeper: Performance Tuning & Optimization

## Performance Fundamentals

```
Typical Latencies:
├─ Read operation: 1-5ms (local cache)
├─ Write operation: 5-20ms (consensus)
├─ Watch notification: <10ms (push-based)
└─ Connection establishment: 100-500ms

Throughput:
├─ Small ensembles: 1,000-10,000 ops/sec
├─ Medium ensembles: 5,000-50,000 ops/sec
└─ Large ensembles: 10,000-100,000 ops/sec
```

## Configuration Tuning

### 1. tickTime (Server Heartbeat)

```properties
# zoo.cfg
tickTime=2000  # 2 second heartbeat interval

Lower value (1000):
  ✓ Faster failure detection
  ✗ More network traffic
  ✗ Higher CPU usage

Higher value (3000-5000):
  ✓ Less network overhead
  ✗ Slower failure detection
```

### 2. initLimit & syncLimit

```properties
# zoo.cfg
initLimit=10    # Followers wait 10 ticks for election
syncLimit=5     # Followers wait 5 ticks to sync with leader

Tuning:
├─ High-latency networks → Higher values (15-20)
├─ LAN with fast disks → Lower values (5-10)
├─ Default (10, 5) works for most cases
```

### 3. Global Outstanding Limit

```properties
# zoo.cfg
globalOutstandingLimit=1000

Max concurrent requests from clients.
┌─ Increase if:
│  ├─ Many clients
│  ├─ High throughput
│  └─ Memory available
└─ Decrease if:
   ├─ Memory constrained
   └─ Want to throttle clients
```

### 4. snapCount

```properties
# zoo.cfg
snapCount=100000

Create snapshot after 100k transactions
┌─ Lower (10k):
│  ✓ Faster recovery
│  ✗ More disk I/O
│  ✗ Larger disk usage
└─ Higher (500k):
   ✓ Less disk I/O
   ✗ Longer recovery time
```

### 5. Autopurge Settings

```properties
# zoo.cfg
autopurge.snapRetainCount=3    # Keep 3 snapshots
autopurge.purgeInterval=1      # Purge every 1 hour

Automatically deletes old snapshots/logs
Risk: No old snapshots for manual recovery
Benefit: Saves disk space
```

## JVM Tuning

### Heap Size Configuration

```bash
# zkEnv.sh or zkServer.sh
export SERVER_HEAP_SIZE_TO_MEMORY_RATIO=0.25
export MAX_ALLOWED_HEAP_SIZE=4G

# Or explicit
export SERVER_JVMFLAGS="-Xms4G -Xmx4G"

Allocation rules:
├─ Small cluster (dev): 1-2GB
├─ Medium cluster: 4-8GB  
└─ Large cluster: 8-16GB (rarely needed)
```

### Garbage Collection

```bash
# zkServer.sh
export SERVER_JVMFLAGS="
  -Xms4G -Xmx4G
  -XX:+UseG1GC
  -XX:MaxGCPauseMillis=50
  -XX:+PrintGCDetails
  -XX:+PrintGCDateStamps
  -Xloggc:gclog.txt"

G1GC better for:
├─ Large heaps (>4GB)
├─ Low GC pause targets
└─ Consistent latency
```

## Network Optimization

### 1. Server-to-Server Communication

```properties
# zoo.cfg
# Use IPv4 explicitly
serverCnxnSocket=org.apache.zookeeper.server.NettyServerCnxnSocket

# Disable IPv6
export SERVER_JVMFLAGS="-Djava.net.preferIPv4Stack=true"
```

### 2. Client-Server Optimization

```properties
# zoo.cfg
# Use Netty (better than NIO)
serverCnxnSocket=org.apache.zookeeper.server.NettyServerCnxnSocket

# Connection socket buffer sizes
serverCnxnSocket.portUnification=true
serverCnxnSocket.secureClientPort=2281
```

## Data Structure Optimization

### 1. Znode Data Size

```
Optimal: <1KB per znode
Maximum: 1MB per znode

Best practice:
├─ Store only metadata
├─ Reference large data externally
└─ Use separate data store if needed

Example: Reference approach
┌─ Znode: /task/123 → "{dataUrl: s3://bucket/task.json}"
└─ Client fetches from S3 instead
```

### 2. Tree Depth

```
Avoid deep hierarchies:

BAD:
/app/tenant1/instance1/service1/config/database/host
└─ 7 levels deep
└─ More path traversal

GOOD:
/tenants/tenant1/services/service1/config
└─ 5 levels
└─ Flatter structure
```

### 3. Sequential Znode Cleanup

```
Problem: Sequential znodes accumulate

/queue/item0000000000  ← Old, already processed
/queue/item0000000001  ← Old, already processed
/queue/item0000000999  ← Current

Solution: Active cleanup
├─ Delete processed items immediately
├─ Auto-expire with ephemeral+sequential
└─ Batch delete old items periodically
```

## Watch Optimization

### 1. Watch Scope

```
BAD: Watching high-change nodes
watch /logs  # Changes 1000x/sec
└─ Get notification 1000/sec!
└─ Network overloaded

GOOD: Specific paths
watch /config  # Changes rarely
└─ Few notifications

watch /status/server-1  # Targeted
└─ Only for needed data
```

### 2. Batch Watch Operations

```java
// BAD: Multiple separate watches
for (String server : servers) {
    zk.exists("/servers/" + server, event -> {
        handleChange(server);
    });
}
// Many network requests

// GOOD: Batch with children watch
zk.getChildren("/servers", event -> {
    List<String> current = zk.getChildren("/servers", null);
    for (String server : current) {
        checkServerStatus(server);
    }
});
// Single watch for all!
```

## Read Optimization

### 1. Local Read Performance

```
ZooKeeper reads from local replica:
└─ No network to other servers
└─ Memory cache lookup
└─ ~1-5ms latency

Implication:
✓ Can do thousands of reads/sec
✓ Read-heavy workloads friendly
✗ Writes still need consensus
```

### 2. Batch Reads

```java
// BAD: Sequential reads
for (String path : paths) {
    byte[] data = zk.getData(path, null, null);
    process(data);
}
// N network requests

// GOOD: Get children then read
List<String> children = zk.getChildren("/config", null);
for (String child : children) {
    byte[] data = zk.getData("/config/" + child, null, null);
    process(data);
}
// Fewer requests, better cache locality
```

### 3. Connection Pooling (Python)

```python
from kazoo.client import KazooClient

# Connection pooling
zk = KazooClient(hosts='127.0.0.1:2181',
                 hosts=['zk1:2181', 'zk2:2181', 'zk3:2181'])

# Reuse same connection for all operations
for i in range(10000):
    data = zk.get("/config")  # Same connection
    # Much faster than creating new connection each time
```

## Write Optimization

### 1. Batch Operations (Multi)

```java
// BAD: Individual writes
for (String path : paths) {
    zk.create(path, data, acl, mode);  // 3x RTT
}

// GOOD: Multi operation
List<Op> ops = new ArrayList<>();
for (String path : paths) {
    ops.add(Op.create(path, data, acl, mode));
}
zk.multi(ops);  // 1 RTT
// 3x faster!
```

### 2. Asynchronous Writes

```java
// Async callback
zk.create(path, data, acl, mode, 
    (rc, path, ctx, name) -> {
        if (rc == KeeperException.Code.OK.intValue()) {
            System.out.println("Created: " + name);
        }
    }, 
    "context"
);

// Don't wait for response
// Application continues
// Callback fires when done
```

## Monitoring & Profiling

### 1. 4-Letter Commands

```bash
# Monitor server status
echo stat | nc localhost 2181
# Shows: Zxid, mode, connections, packets

echo mntr | nc localhost 2181
# Monitoring format (Prometheus compatible)

echo cons | nc localhost 2181
# Show all connections
```

### 2. JMX Monitoring

```bash
# Enable in zkServer.sh
export SERVER_JVMFLAGS="-Dcom.sun.management.jmxremote"

# Connect with JConsole
jconsole localhost:9999

# Monitor:
├─ Heap usage
├─ GC activity
├─ Thread count
├─ Request queue depth
```

### 3. Key Metrics to Watch

```
Latency:
├─ Read latency p99 < 10ms
├─ Write latency p99 < 50ms
└─ Watch notification < 100ms

Throughput:
├─ Requests/sec
├─ Writes/sec (depends on quorum)
└─ Watch events/sec

Resource:
├─ Heap usage (should be stable)
├─ Disk I/O (snapshots)
└─ Network bandwidth (replication)
```

## Common Performance Pitfalls

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Large znodes** | Slow reads | Split data smaller |
| **Too many watches** | Network bloat | Filter watches |
| **Synchronous API** | Blocking calls | Use async |
| **No connection pool** | Connection overhead | Reuse connections |
| **Deep hierarchy** | Path traversal slow | Flatten structure |
| **Poor GC** | Latency spikes | Tune JVM heap |
| **Large snapCount** | Slow recovery | Reduce value |

## Performance Checklist

```
├─ tickTime: 2000ms (default)
├─ snapCount: 100000 (default good)
├─ Heap size: 4-8GB (adequate)
├─ GC: G1GC for large heap
├─ Batch: Use multi for writes
├─ Async: Use callbacks
├─ Watches: Minimal scope
├─ Data: Keep small (<1KB)
├─ Connections: Reuse clients
└─ Monitoring: Enable metrics
```

## Summary

Optimize in this order:
1. Use multi() for batch writes
2. Batch reads where possible
3. Scope watches carefully
4. Keep znode data small
5. Tune JVM heap & GC
6. Monitor metrics
7. Analyze bottlenecks

## Next Steps

1. Learn clustering (multi-server setup)
2. Understand internals (Zab protocol)
3. Production deployment guide
