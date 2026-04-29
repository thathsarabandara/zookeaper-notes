# 05 - Installation and Configuration

ZooKeeper can run in two modes: **Standalone** (for development) and **Ensemble** (for production).

## Prerequisites

- **Java Runtime (JRE/JDK)**: ZooKeeper is written in Java and requires Java 8 or higher.
- **Stable Network**: Low latency and high bandwidth are preferred.

## Basic Configuration (`zoo.cfg`)

The main configuration file is usually named `zoo.cfg` and located in the `conf` directory. Here are the key parameters:

```properties
# The number of milliseconds of each tick
tickTime=2000

# The number of ticks that the initial synchronization phase can take
initLimit=10

# The number of ticks that can pass between sending a request and getting an acknowledgement
syncLimit=5

# The directory where the snapshot is stored.
dataDir=/var/lib/zookeeper

# The port at which the clients will connect
clientPort=2181

# The maximum number of client connections.
# Increase this if you expect many clients.
maxClientCnxns=60
```

## Running an Ensemble (Cluster)

In production, you define multiple servers in the `zoo.cfg`:

```properties
server.1=zk1.example.com:2888:3888
server.2=zk2.example.com:2888:3888
server.3=zk3.example.com:2888:3888
```

- **Port 2888**: Used by followers to connect to the leader.
- **Port 3888**: Used for leader election.

### The `myid` File
Each server in an ensemble must have a file named `myid` in its `dataDir`. This file contains a single number corresponding to the server index (e.g., `1`, `2`, or `3`).

## Starting ZooKeeper

On Linux/macOS, use the provided script:
```bash
bin/zkServer.sh start
```

To check the status (whether it's a leader or follower):
```bash
bin/zkServer.sh status
```

## JVM Tuning

- **Heap Size**: Don't set it too high to avoid long GC pauses. Usually, 1-4 GB is enough for many use cases.
- **Swapping**: Disable swapping for the ZooKeeper process. If ZooKeeper swaps to disk, its response time will spike, potentially causing session timeouts.

---
**Next Step**: Get hands-on with the command line in [06 - CLI and API Basics](./06-cli-and-api-basics.md).
