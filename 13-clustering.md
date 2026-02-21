# ZooKeeper: Clustering & Ensemble Setup

## Why Clustering?

```
Single Server (No HA):
├─ Single point of failure
├─ No redundancy
├─ Can't upgrade without downtime
└─ Development/testing only

Clustered Ensemble:
├─ Fault tolerant
├─ High availability
├─ Rolling updates possible
└─ Production ready
```

## Ensemble Sizes

### Recommended Configuration

```
Size  Tolerates  Fault Tolerance  Quorum  Use Case
────────────────────────────────────────────────
 1    None       None             1       Dev/Test
 3    1 fail     33%              2       Small prod
 5    2 fails    40%              3       Medium prod
 7    3 fails    42%              4       Large prod
```

### Quorum Calculation

```
Ensemble Size N:
  Quorum = (N / 2) + 1

Examples:
├─ 3 servers: Quorum = 2
├─ 5 servers: Quorum = 3
├─ 7 servers: Quorum = 4
└─ 9 servers: Quorum = 5

Rule: Odd numbers only (even number not recommended)
```

## Setting Up a 5-Node Cluster

### Step 1: Infrastructure

```
Server setup:
┌─────────────┬──────────────┬──────────┐
│ Hostname    │ IP Address   │ Role     │
├─────────────┼──────────────┼──────────┤
│ zk1.local   │ 192.168.1.10 │ Leader   │
│ zk2.local   │ 192.168.1.11 │ Follower │
│ zk3.local   │ 192.168.1.12 │ Follower │
│ zk4.local   │ 192.168.1.13 │ Follower │
│ zk5.local   │ 192.168.1.14 │ Follower │
└─────────────┴──────────────┴──────────┘

Requirements per server:
├─ Java 8+
├─ 4GB RAM minimum
├─ 10GB storage minimum
├─ Network latency <10ms between servers
└─ Dedicated network interface (no shared)
```

### Step 2: Create Configuration Files

**zk1: /etc/zookeeper/conf/zoo.cfg**

```properties
# Basic config
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181

# Cluster config
initLimit=10
syncLimit=5
autopurge.snapRetainCount=3
autopurge.purgeInterval=1

# Server instances
server.1=zk1.local:2888:3888
server.2=zk2.local:2888:3888
server.3=zk3.local:2888:3888
server.4=zk4.local:2888:3888
server.5=zk5.local:2888:3888
```

**zk2-zk5: Identical zoo.cfg**

```properties
# Identical content on all servers
# Port numbers (2888, 3888) are standard
# 2888: Communication between servers
# 3888: Leader election communication
```

### Step 3: Create Identity Files

```bash
# On zk1
echo "1" > /var/lib/zookeeper/myid

# On zk2
echo "2" > /var/lib/zookeeper/myid

# On zk3
echo "3" > /var/lib/zookeeper/myid

# On zk4
echo "4" > /var/lib/zookeeper/myid

# On zk5
echo "5" > /var/lib/zookeeper/myid
```

### Step 4: Start All Servers

```bash
# On each server
zkServer.sh start

# Verify status
zkServer.sh status

# Expected outputs:
# Server 1: Mode: leader
# Server 2-5: Mode: follower
```

### Step 5: Verify Cluster Health

```bash
# On any server
zkCli.sh -server zk1.local:2181

# List ensemble members
zkCli> stat
Zookeeper version: 3.8.1
Latency min/avg/max: 1/2/15
Received: 1234
Sent: 1232
Connections: 5
Outstanding: 0
Zxid: 0x500000000
Mode: leader/follower
Node count: 100
```

## Server Ports

```
Port Configuration:

2181:  Client port (default)
       └─ Where clients connect

2888:  Server-to-server communication
       └─ Followers -> Leader quorum

3888:  Leader election port
       └─ During election process

Example for custom ports:
server.1=zk1.local:2888:3888
         └─ Communication: 2888
         └─ Election: 3888
```

## Rolling Updates (Zero Downtime)

```
Standard production update process:

1. Update follower 1
   Cluster: Leader + 3 followers
           (Quorum: 3/5 maintained)

2. Restart follower 1
   └─ Reloads new config/code
   └─ Rejoin cluster (syncs automatically)

3. Repeat for follower 2, 3

4. Update leader
   └─ Last because it's critical
   └─ Cluster automatically elects new leader
   └─ Old leader rejoins as follower after update

5. Verify cluster health
   └─ All in ensemble
   └─ Leader reelected
```

### Rolling Update Script

```bash
#!/bin/bash

SERVERS=("zk1" "zk2" "zk3" "zk4" "zk5")

for server in "${SERVERS[@]}"; do
    echo "Updating $server..."
    
    if [ "$server" = "zk1" ]; then
        continue  # Update leader last
    fi
    
    ssh "$server" "
        echo 'Stopping ZooKeeper...'
        zkServer.sh stop
        
        echo 'Updating...'
        # Run update/upgrade here
        
        echo 'Starting ZooKeeper...'
        zkServer.sh start
        
        echo 'Waiting for sync...'
        sleep 10
    "
done

# Now update leader
ssh "zk1" "
    echo 'Stopping leader...'
    zkServer.sh stop
    
    echo 'Updating leader...'
    # Run update/upgrade
    
    echo 'Starting leader...'
    zkServer.sh start
"

echo "Rolling update complete!"
```

## Monitoring Multi-Server Cluster

### Check Cluster Status

```bash
# From any server
for server in zk1 zk2 zk3 zk4 zk5; do
    echo "=== $server ==="
    ssh "$server" "zkServer.sh status"
done
```

### Monitor Replication Lag

```bash
# Check if followers are in sync
echo cons | nc zk1 2181 | grep "recvd="

# Zxid differences between leader and followers
# Should be minimal (usually 0)
```

### Network Connectivity Check

```bash
# Test inter-server communication
for server in zk2 zk3 zk4 zk5; do
    for port in 2888 3888; do
        nc -zv $server $port
    done
done
```

## Cluster Failure Scenarios

### Scenario 1: One Follower Down (5-node cluster)

```
Before:
  Leader (zk1) + 4 followers
  Quorum available: 3/5 ✓
  
Follower zk2 crashes:
  Leader + 3 followers
  Quorum available: 3/5 ✓
  
Status: OPERATIONAL ✓
  All writes proceed normally
  Read traffic redirects to other followers
  
Recovery:
  Start zk2 again
  Auto-syncs with cluster
  Back to 5 servers
```

### Scenario 2: Leader Goes Down (5-node cluster)

```
Before:
  Leader (zk1) + followers (zk2, zk3, zk4, zk5)

Leader crashes:
  Followers detect no heartbeat
  Election triggered
  New leader elected (usually highest zxid)
  
Duration: ~10-30 seconds

Status: Might be unavailable briefly
  (Writes blocked during election)
  By quorum agreement, election completes
  New leader takes over in seconds

Recovery:
  Old leader (zk1) comes back
  Rejoins as follower
  Syncs state
  Back to normal
```

### Scenario 3: Majority Lost (5-node cluster)

```
Before:
  5 servers: zk1-zk5

Network partition:
  Partition A: zk1, zk2 (2 servers, quorum=3)
  Partition B: zk3, zk4, zk5 (3 servers, quorum=3)

Result:
  Partition A: UNAVAILABLE ✗
    Quorum not available
    No operations possible
    Ephemeral znodes NOT deleted yet
    (grace period)
    
  Partition B: OPERATIONAL ✓
    Has quorum (3 >= 3)
    All operations work normally
    
Reconciliation:
  When partition heals:
    Partition A journals are outdated
    Get overwritten by Partition B
    Data consistency maintained!
    (Partition B was authoritative)
```

## Adding/Removing Servers (Advanced)

### Adding a New Server

```bash
# 1. Prepare new server (zk6)
# 2. Add to configuration on all servers
server.6=zk6.local:2888:3888

# 3. Create new zoo.cfg with server.1-6
# 4. Create /var/lib/zookeeper/myid with "6"
# 5. Start new server
zkServer.sh start

# 6. Verify status
zkServer.sh status
# Mode: follower (after election if needed)
```

### Removing a Server

```bash
# 1. Stop the server
zkServer.sh stop

# 2. Remove from zoo.cfg on remaining servers
# (Remove line: server.X=...)

# 3. Restart remaining servers
# Optional in 3.5+, required in earlier versions
zkServer.sh restart

# 4. Verify cluster still operational
```

## Typical Production Cluster Layout

```
Data Center A (Primary):
├─ zk1: Server 1 (192.168.1.10)
├─ zk2: Server 2 (192.168.1.11)
└─ zk3: Server 3 (192.168.1.12)

Data Center B (Secondary):
└─ zk4: Server 4 (192.168.2.10)

Data Center C (Disaster Recovery):
└─ zk5: Server 5 (192.168.3.10)

Quorum: 3/5 (any 3 datacenters can form quorum)

Fault tolerance:
├─ Handle 1 full DC failure (maintain quorum)
└─ Handle 2 server failures total
```

## Performance Characteristics

```
Ensemble impact on latency:

Single server:
├─ Write: ~5ms (local persistence)
├─ Read: ~1ms (memory)

3-server cluster:
├─ Write: ~10-20ms (replication to 2)
├─ Read: ~1-5ms (local cache)

5-server cluster:
├─ Write: ~20-30ms (farther replication)
├─ Read: ~1-5ms (local cache)

7-server cluster:
├─ Write: ~30-50ms (even more replication)
├─ Read: ~1-5ms (still fast!)
```

## Summary

| Aspect | Details |
|--------|---------|
| **Minimum** | 3 servers (tolerance = 1) |
| **Recommended** | 5 servers (tolerance = 2) |
| **Maximum** | Usually 7 (diminishing returns) |
| **Quorum** | (N/2) + 1 servers |
| **Replication** | Required for all writes |
| **Election** | <30s typically |
| **Update** | Rolling, one server at a time |

## Next Steps

1. Learn ZooKeeper internals (Zab protocol)
2. Production deployment guide
3. Troubleshooting and diagnosing issues
