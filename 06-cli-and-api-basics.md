# 06 - CLI and API Basics

The easiest way to interact with ZooKeeper is through the `zkCli.sh` shell.

## Using the CLI

To connect to a local ZooKeeper instance:
```bash
bin/zkCli.sh -server 127.0.0.1:2181
```

Once connected, you can use the following commands:

### 1. Listing Nodes
```bash
ls /
ls /zookeeper
```

### 2. Creating Nodes
- **Persistent Node**: `create /my-node "hello world"`
- **Ephemeral Node**: `create -e /my-temp-node "i will vanish"`
- **Sequential Node**: `create -s /my-seq-node "number 1"`

### 3. Getting Data and Metadata
```bash
get /my-node
```
This returns both the data and the `Stat` (metadata) of the node.

### 4. Updating Data
```bash
set /my-node "new data"
```

### 5. Deleting Nodes
```bash
delete /my-node
```
Note: `delete` only works if the node has no children. To delete a node and all its children, use `deleteall /path`.

### 6. Watching for Changes
```bash
get -w /my-node
```
The `-w` flag sets a watch on the node. If another client updates `/my-node`, you will see a notification in your shell.

## Client Libraries

While you can use the raw Java API, it is often complex because you have to handle session expiration, connection loss, and watch re-registration manually.

### Apache Curator (Recommended)
[Apache Curator](https://curator.apache.org/) is a Java library that makes using ZooKeeper much easier. It includes "recipes" for:
- Leader Election
- Distributed Locks
- Service Discovery
- Path Caching

### Other Languages
- **Python**: `kazoo`
- **Node.js**: `node-zookeeper-client`
- **Go**: `go-zookeeper`

---
**Next Step**: Dive into [07 - Advanced ZooKeeper Concepts](./07-advanced-zookeeper-concepts.md).
