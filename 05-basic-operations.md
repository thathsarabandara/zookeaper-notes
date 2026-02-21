# ZooKeeper: Basic Operations

## CRUD Operations

ZooKeeper primarily involves four operations: **Create, Read, Update, Delete**.

## CREATE Operation

### Syntax

```bash
create [-s] [-e] [-c] /path data
```

| Flag | Meaning |
|------|---------|
| `-s` | Sequential (auto-incrementing number) |
| `-e` | Ephemeral (deleted on session close) |
| `-c` | Container (auto-delete when empty) |

### Examples

#### 1. Create Persistent Znode

```bash
zkCli> create /app/config "database_host=localhost"
Created /app/config

# Verify it exists
zkCli> ls /
[app, zookeeper]

zkCli> ls /app
[config]
```

**Use in Code (Java):**
```java
ZooKeeper zk = new ZooKeeper("localhost:2181", 3000, event -> {});
String path = zk.create("/app/config", "db_host=localhost".getBytes(),
    ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT);
System.out.println("Created: " + path);
```

#### 2. Create Ephemeral Znode

```bash
zkCli> create -e /service/server1 "running"
Created /service/server1

# Exit zkCli (session closes)
quit

# In new session, znode is gone!
zkCli> ls /service
[]  # Empty!
```

**Use in Code (Java):**
```java
String path = zk.create("/service/server1", "running".getBytes(),
    ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL);
// When session closes, /service/server1 auto-deleted
```

#### 3. Create Sequential Znode

```bash
# Create multiple sequential znodes
zkCli> create -s /queue/job "task1"
Created /queue/job0000000000

zkCli> create -s /queue/job "task2"
Created /queue/job0000000001

zkCli> create -s /queue/job "task3"
Created /queue/job0000000002

# List shows ordered
zkCli> ls /queue
[job0000000000, job0000000001, job0000000002]
```

**Python Example:**
```python
from kazoo.client import KazooClient

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# Create sequential ephemeral (useful for distributed locks)
path = zk.create("/locks/lock-", value=b"server1", 
                  makepath=True, sequence=True, ephemeral=True)
print(f"Lock acquired: {path}")  # Output: /locks/lock-0000000000
```

## READ Operation

### get - Read Znode Data

```bash
# Basic read
zkCli> get /app/config
database_host=localhost

# Read with stat information
zkCli> get -s /app/config
database_host=localhost
cZxid = 0x100
ctime = Thu Feb 20 12:34:56 EST 2026
mZxid = 0x100
mtime = Thu Feb 20 12:34:56 EST 2026
pZxid = 0x100
cversion = 0
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0
dataLength = 21
numChildren = 0
```

### Reading in Code

**Java:**
```java
byte[] data = zk.getData("/app/config", false, null);
String configValue = new String(data, "UTF-8");
System.out.println("Config: " + configValue);
```

**Python:**
```python
data, stat = zk.get("/app/config")
print(f"Data: {data.decode()}")
print(f"Version: {stat.version}")
print(f"Last modified: {stat.mtime}")
```

### ls - List Children

```bash
# List children
zkCli> ls /app
[config, logs, data]

# List with stats
zkCli> ls -s /app
[config, logs, data]
cZxid = 0x101
ctime = Thu Feb 20 12:35:00 EST 2026
mZxid = 0x101
mtime = Thu Feb 20 12:35:00 EST 2026
pZxid = 0x102
cversion = 3
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0
dataLength = 0
numChildren = 3
```

## UPDATE Operation

### set - Modify Znode Data

```bash
# Simple update (overwrites complete data)
zkCli> set /app/config "database_host=prod-server"
```

### Update with Version Check (Optimistic Locking)

```bash
# Current state
zkCli> get -s /app/config
database_host=localhost
dataVersion = 0

# Update with version check
zkCli> set -v 0 /app/config "database_host=prod-server"
# SUCCESS - version matched

# Try with wrong version
zkCli> set -v 0 /app/config "database_host=another"
# FAIL - version mismatch (now it's 1)

zkCli> set -v 1 /app/config "database_host=another"
# SUCCESS
```

**Why Version Check Matters:**

```
Scenario: Concurrent updates without version check

Client A reads:        config = "v1"
Client B reads:        config = "v1"
Client A writes:       config = "v2"
Client B writes:       config = "v3"  ← Loses Client A's write!

Scenario: With version check

Client A reads:        config = "v1", version=5
Client B reads:        config = "v1", version=5
Client A writes:       set -v 5 config="v2" → SUCCESS, version becomes 6
Client B writes:       set -v 5 config="v3" → FAIL! (version is now 6)
                       Re-read and retry
```

### Update in Code

**Java:**
```java
Stat stat = new Stat();
byte[] data = zk.getData("/app/config", false, stat);
int currentVersion = stat.getVersion();

// Update with optimistic locking
try {
    zk.setData("/app/config", "new_data".getBytes(), currentVersion);
    System.out.println("Update successful");
} catch (KeeperException.BadVersionException e) {
    System.out.println("Update failed - concurrent modification");
    // Retry logic
}
```

**Python:**
```python
data, stat = zk.get("/app/config")
current_version = stat.version

try:
    zk.set("/app/config", b"new_data", version=current_version)
    print("Update successful")
except kazoo.exceptions.BadVersionError:
    print("Version mismatch - concurrent update")
```

## DELETE Operation

### delete - Remove Znode

```bash
# Simple delete (only if no children)
zkCli> delete /app/config
# SUCCESS

# Try deleting parent with children
zkCli> delete /app
# FAIL - [Directory not empty]
```

### Recursive Delete

```bash
# Delete with children (new feature)
zkCli> delete -r /app
# Recursively deletes /app and all descendants
```

### Delete with Version Check

```bash
zkCli> get -s /app/config
some_data
dataVersion = 3

# Delete only if version matches
zkCli> delete -v 3 /app/config
# SUCCESS

# With version mismatch
zkCli> delete -v 2 /app/config
# FAIL - version doesn't match
```

### Delete in Code

**Java:**
```java
try {
    zk.delete("/app/config", -1);  // -1 = any version
    System.out.println("Deleted successfully");
} catch (KeeperException.NotEmptyException e) {
    System.out.println("Node has children, delete recursively");
}
```

**Python:**
```python
try:
    zk.delete("/app/config", version=-1)
    print("Deleted successfully")
except kazoo.exceptions.BadArgumentsError:
    print("Node not found or has children")
```

## Practical Examples

### Example 1: Configuration Management

```bash
# Set up configuration hierarchy
create /myapp/config ""
create /myapp/config/database "host=localhost:5432"
create /myapp/config/cache "host=localhost:6379"
create /myapp/config/queue "host=localhost:5672"

# Read configuration
get /myapp/config/database      # host=localhost:5432
get /myapp/config/cache         # host=localhost:6379

# Update configuration
set /myapp/config/database "host=prod-db:5432"

# List all configurations
ls /myapp/config
# [database, cache, queue]
```

### Example 2: Service Registry

```bash
# Register services
create -e /services/api "hostname=api.prod.com:3000"
create -e /services/auth "hostname=auth.prod.com:4000"
create -e /services/worker "hostname=worker.prod.com:5000"

# Service discovery: find all services
ls /services
# [api, auth, worker]

# Get specific service details
get /services/api
# hostname=api.prod.com:3000

# When service dies, ephemeral znode auto-deleted
# Clients watching detect change instantly
```

### Example 3: Job Queue

```bash
# Add jobs with sequential ordering
create -s /queue/job "process_order_123"
# Created /queue/job0000000000

create -s /queue/job "send_email_456"
# Created /queue/job0000000001

# Worker claims job
create -s -e /queue/claimed "0000000000-claimed_by_worker1"

# Execute job, then delete
delete /queue/job0000000000
delete /queue/claimed0000000000

# Process next
get /queue/job0000000001
```

## Advanced: Batch Operations

### Multi Operation (Atomic)

```java
List<Op> ops = new ArrayList<>();
ops.add(Op.create("/app/config", "data1".getBytes(),
    ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT));
ops.add(Op.create("/app/status", "data2".getBytes(),
    ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT));

List<OpResult> results = zk.multi(ops);
// Both succeed or both fail (atomicity)
```

## Error Handling

### Common Exceptions

```java
try {
    zk.create("/path", data, ids, mode);
} catch (KeeperException.NodeExistsException e) {
    // Znode already exists
} catch (KeeperException.NoNodeException e) {
    // Parent doesn't exist
} catch (KeeperException.KeeperException e) {
    // Connection or server error
}
```

## Performance Tip: Batch Creates

```bash
# BAD: Sequential creates
create /parent/child1 "data1"
create /parent/child2 "data2"
create /parent/child3 "data3"
# 3 network round trips

# GOOD: Batch operation
# See Multi Operation section above
# Single network round trip
```

## Summary Table

| Operation | Syntax | Effect |
|-----------|--------|--------|
| **Create** | `create /path data` | New persistent znode |
| **Create Sequential** | `create -s /path data` | Auto-numbered |
| **Create Ephemeral** | `create -e /path data` | Session-bound |
| **Read** | `get /path` | Read data |
| **List** | `ls /path` | List children |
| **Update** | `set /path data` | Overwrite |
| **Update Safe** | `set -v X /path data` | Version check |
| **Delete** | `delete /path` | Remove |
| **Delete Recursive** | `delete -r /path` | With children |

## Next Steps

1. Master watches (be notified of changes)
2. Learn sessions and timeouts
3. Implement recipes (locks, leader election)
