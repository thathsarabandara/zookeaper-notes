# ZooKeeper: Znodes (Data Model)

## What is a Znode?

A **Znode** is the atomic unit of data in ZooKeeper - the equivalent of a **file or folder in a filesystem**.

### Characteristics

```
Znode Properties:
├── Path: /app/config (unique identifier)
├── Data: {"version": "1.0", "mode": "prod"}
├── ACL: Access control permissions
├── Stat: Metadata (version, timestamp, etc)
└── Children: List of child znodes
```

## Znode Hierarchy

```
/                          (root)
├── /app                   (Znode: folder-like)
│   ├── /app/config        (Znode: with data)
│   ├── /app/task          (Znode: with data)
│   └── /app/status        (Znode: with data)
├── /kafka
│   ├── /kafka/brokers
│   │   └── /kafka/brokers/ids
│   └── /kafka/topics
└── /locks
    ├── /locks/resource1
    └── /locks/resource2
```

## Znode Types

### 1. **Persistent Znode**
- Exists until explicitly deleted
- Data persists across sessions
- Created with: `create /path data`

```
Created → Remains → Manual Delete
  │       (session ends)        │
  └─────────────────────────────┘
```

**Example:**
```bash
zkCli> create /app/config "version=1.0"
Created /app/config

# Even after client disconnect, znode persists
zkCli> get /app/config
version=1.0
```

### 2. **Ephemeral Znode**
- Deleted when client session ends
- Automatic cleanup
- Created with: `create -e /path data`

```
Created → Session Active → Session Ends
         (znode exists)    (auto-deleted)
```

**Example:**
```bash
# Server 1: Create ephemeral znode
zkCli> create -e /locks/lock1 "server-1"
Created /locks/lock1

# Server 2: Can see the lock
zkCli> get /locks/lock1
server-1

# Server 1: Disconnect (connection dies)
# ZooKeeper automatically deletes /locks/lock1

# Server 2: Lock is gone!
zkCli> get /locks/lock1
Node does not exist
```

### 3. **Sequential Znode**
- Automatically appends sequence number
- Created with: `create -s /path data` (persistent) or `create -s -e /path data` (ephemeral)
- Useful for ordering operations

**Example:**
```bash
zkCli> create -s /queue/task "job1"
Created /queue/task0000000000

zkCli> create -s /queue/task "job2"
Created /queue/task0000000001

zkCli> create -s /queue/task "job3"
Created /queue/task0000000002

# Retrieve in order
zkCli> ls /queue
[task0000000000, task0000000001, task0000000002]
```

### 4. **Container Znode** (3.5.3+)
- Parent container for child nodes
- Auto-deletes when all children removed
- Created with: `create -c /path data`

```
Container /locks
       ↓
  /locks/lock1 ─→ Deleted
  /locks/lock2 ─→ Deleted
       ↓
Container /locks → Auto-deleted (no children)
```

## Znode Stat Information

Every znode has **metadata** attached (similar to file timestamps):

```bash
zkCli> stat /app/config
cZxid = 0x1000b           # Created transaction id
ctime = Thu Feb 20 12:34:56 EST 2026  # Creation time
mZxid = 0x1000f           # Modified transaction id
mtime = Thu Feb 20 12:35:10 EST 2026  # Modification time
pZxid = 0x1000f           # Last modified child transaction
cversion = 1              # Version of children changes
dataVersion = 2           # Version of data changes
aclVersion = 0            # Version of ACL changes
ephemeralOwner = 0        # Session ID if ephemeral, 0 if persistent
dataLength = 10           # Size of data in bytes
numChildren = 0           # Number of children
```

### Important Stat Fields

| Field | Meaning | Use Case |
|-------|---------|----------|
| **dataVersion** | Data change counter | Optimistic locking |
| **cversion** | Children change counter | Detecting new children |
| **mtime** | Last modification time | Check freshness |
| **ephemeralOwner** | Session ID (if ephemeral) | Identify owner |
| **numChildren** | Child count | Container status |

## Creating Different Znode Types

### Interactive CLI

```bash
# Connect to ZooKeeper
zkCli.sh -server localhost:2181

# Persistent znode (survives session)
create /persistent "data"

# Ephemeral znode (deleted on session end)
create -e /ephemeral "session-data"

# Sequential persistent (ordered)
create -s /queue/item "item-1"
# Output: Created /queue/item0000000000

# Sequential ephemeral (useful for distributed locks)
create -s -e /locks/lock "server-1"
# Output: Created /locks/lock0000000000

# Container znode (parent container)
create -c /parent "container"
```

## Common Patterns Using Znode Types

### Pattern 1: Service Registry (Persistent)

```bash
# Service registers itself
create /services/api-server "host:3000"
create /services/db-server "host:5432"
create /services/cache-server "host:6379"

# Service discovery
ls /services
# [api-server, db-server, cache-server]
```

### Pattern 2: Service Health Check (Ephemeral)

```bash
# Service creates ephemeral znode while alive
create -e /alive/api-server "running"

# If service dies → session closes → znode auto-deleted
# Others can watch and detect failure!
```

### Pattern 3: Queue Processing (Sequential + Ephemeral)

```bash
# Producer adds jobs
create -s /queue/job "process_order"
# Creates: /queue/job0000000000

create -s /queue/job "send_email"
# Creates: /queue/job0000000001

# Consumer claims and processes
# Consumer creates ephemeral lock on job
create -s -e /queue/claimed "job0000000000-worker1"

# Job done → consumer closes → lock released
```

### Pattern 4: Distributed Counter (Persistent)

```bash
# Master maintains counter
create /counter "10"

# Incrementers modify data
set /counter "11"
set /counter "12"
```

## Znode Data Size Limitations

```
Default maximum data size: 1 MB

⚠️ IMPORTANT:
- Don't store large files in Znodes
- Don't store binary data directly
- ZooKeeper is NOT a filesystem

✓ Use for:
  - Configuration (JSON/YAML)
  - Metadata
  - References to actual data
```

**Example - Right Way:**

```bash
# Store metadata, not actual data
zkCli> create /tasks/task1 '{"status":"pending", "dataPath":"/s3/bucket/file"}'

# Application fetches from S3
URL = get(/tasks/task1).dataPath  # /s3/bucket/file
actualData = s3.get(URL)
```

## List Operations

### Listing Children

```bash
# List immediate children
ls /app
# [config, task, status]

# List with full details
ls -s /app
# [config, task, status]
# Children: 3, ...
```

### Recursive Listing

```bash
# No built-in recursive command
# Must iterate manually in application code

def list_recursive(path):
    children = ls(path)
    for child in children:
        full_path = path + "/" + child
        print(full_path)
        list_recursive(full_path)

list_recursive("/")
```

## Read/Write Operations

### Read Data

```bash
# Get znode data
get /app/config
# Output: {"version": "1.0"}

# Get with stat info
get -s /app/config
# Output:
# {"version": "1.0"}
# cZxid, ctime, mZxid, ... (stat info)
```

### Write Data

```bash
# Set data (overwrites, increments dataVersion)
set /app/config "{\"version\": \"2.0\"}"

# Conditional set (only if dataVersion matches)
set -v 2 /app/config "{\"version\": \"2.1\"}"
# If version mismatch: ERROR
```

## Delete Operations

### Delete Znode

```bash
# Delete (must be empty)
delete /app/task
# Works only if /app/task has no children

# Delete with children
delete -r /app
# Recursively deletes /app and all children

# Conditional delete (only if dataVersion matches)
delete -v 1 /app/config
# Fails if dataVersion != 1
```

## Best Practices

```
DO:
✓ Use persistent for stable data
✓ Use ephemeral for temporary state
✓ Use sequential for ordered processing
✓ Keep data small (<1KB typically)
✓ Structure hierarchically
✓ Use meaningful path names

DON'T:
✗ Store large files/binaries
✗ Use deeply nested paths excessively
✗ Ignore ACLs for shared nodes
✗ Forget to handle non-existent znodes
```

## Summary

| Type | Lifetime | Use Case |
|------|----------|----------|
| **Persistent** | Until deleted | Configuration, Service registry |
| **Ephemeral** | Until session ends | Service health, Lock ownership |
| **Sequential** | Ordered numbering | Queues, Elections, Ordering |
| **Container** | Until empty | Parent containers |

## Next Steps

1. Learn basic operations (create/read/write/delete)
2. Master watches for notifications
3. Understand sessions and timeouts
