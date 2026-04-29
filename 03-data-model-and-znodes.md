# 03 - Data Model and ZNodes

ZooKeeper stores data in a hierarchical namespace, much like a standard file system. Each node in this hierarchy is called a **ZNode**.

## The Hierarchical Namespace

- Every ZNode is identified by a **path** (e.g., `/app/config/db_url`).
- Unlike a file system, every ZNode can store data **and** have children.
- Data is typically small (ZooKeeper is not designed for large file storage; the default limit is 1MB per ZNode).

## Types of ZNodes

Understanding ZNode types is crucial for implementing distributed patterns:

### 1. Persistent ZNodes
These nodes stay in ZooKeeper until they are explicitly deleted. They are commonly used for configuration data.

### 2. Ephemeral ZNodes
These nodes exist only as long as the client that created them is connected. If the client's session ends (e.g., due to a crash or disconnect), the ZNode is automatically deleted.
- **Use Case**: Service Discovery (if a service goes down, its ZNode disappears).
- **Note**: Ephemeral nodes cannot have children.

### 3. Sequential ZNodes
When a node is created as sequential, ZooKeeper appends a monotonically increasing counter to its name (e.g., `/task-00000001`).
- **Use Case**: Distributed Queues and Leader Election.

### 4. Container ZNodes (Newer)
Special nodes designed for use cases like locks or recipes where you want the node to be automatically deleted if it has no children left.

### 5. TTL ZNodes
Nodes that are deleted after a specified Time-To-Live if they are not modified.

## ZNode Metadata (Stat)

Every ZNode maintains a `Stat` structure that includes:
- **czxid**: The ZXID (ZooKeeper Transaction ID) of the change that created this ZNode.
- **mzxid**: The ZXID of the last modification.
- **version**: Number of changes to the data of this ZNode.
- **cversion**: Number of changes to the children of this ZNode.
- **aversion**: Number of changes to the ACL (Access Control List).
- **ephemeralOwner**: The session ID of the owner if it is an ephemeral node.
- **dataLength**: Length of the data field.
- **numChildren**: Number of children.

---
**Next Step**: Learn how to react to changes using [04 - Watches and Sessions](./04-watches-and-sessions.md).
