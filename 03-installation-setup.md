# ZooKeeper: Installation & Setup

## Installation (Linux/Mac)

### Prerequisites

```bash
# Java 8 or higher required
java -version
# Should output JDK 1.8 or greater
```

### Download & Extract

```bash
# Download ZooKeeper
wget https://archive.apache.org/dist/zookeeper/zookeeper-3.8.1/apache-zookeeper-3.8.1-bin.tar.gz

# Extract
tar -xzf apache-zookeeper-3.8.1-bin.tar.gz

# Move to installation directory (optional)
mv apache-zookeeper-3.8.1-bin ~/zookeeper
cd ~/zookeeper
```

### Directory Structure

```
zookeeper/
├── bin/                 # Executable scripts
│   ├── zkServer.sh     # Start/stop server
│   ├── zkCli.sh        # CLI client
│   └── zkEnv.sh
├── conf/               # Configuration files
│   ├── zoo.cfg.sample  # Sample configuration
│   └── log4j.properties
├── lib/                # Library dependencies
├── logs/               # Server logs
└── data/               # Persistent data (created on first run)
```

## Basic Configuration

### Create Configuration File

```bash
# Copy sample config
cp conf/zoo.cfg.sample conf/zoo.cfg
```

### Minimal Configuration (zoo.cfg)

```properties
# Tick interval (milliseconds)
tickTime=2000

# Directory for snapshot and transaction logs
dataDir=./data

# Port for client connections
clientPort=2181

# For ensemble (cluster) setup
server.1=localhost:2888:3888
server.2=localhost:2889:3889
server.3=localhost:2890:3890
```

#### Configuration Parameters Explained

| Parameter | Purpose | Example |
|-----------|---------|---------|
| **tickTime** | Base unit of time in ms | 2000 |
| **dataDir** | Store snapshots/logs | ./data |
| **clientPort** | Client connection port | 2181 |
| **server.X** | Ensemble servers | server.1=host:port1:port2 |
| **initLimit** | Followers wait for leader | 10 |
| **syncLimit** | Followers sync timeout | 5 |

### Full Production Configuration

```properties
# Server Properties
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181

# Cluster Properties
initLimit=10
syncLimit=5

# Servers
server.1=zk1.example.com:2888:3888
server.2=zk2.example.com:2888:3888
server.3=zk3.example.com:2888:3888

# Performance
snapCount=100000
autopurge.snapRetainCount=3
autopurge.purgeInterval=1

# Security
serverCnxnSocket=org.apache.zookeeper.server.NettyServerCnxnSocket
secureClientPort=2281
serverCnxnSocket=org.apache.zookeeper.server.NettyServerCnxnSocket
```

## Starting a Single Server

### Development Mode

```bash
# Start server
bin/zkServer.sh start

# Verify it's running (should show "RUNNING")
bin/zkServer.sh status
```

### Expected Output

```
ZooKeeper JMX enabled by default
Using config: /path/to/zookeeper/bin/../conf/zoo.cfg
Starting zookeeper ... STARTED
```

### Connect with CLI Client

```bash
# Start client
bin/zkCli.sh

# You'll see:
# Connecting to localhost:2181
# Welcome to ZooKeeper!
# [zk: localhost:2181(CONNECTED) 0]
```

## Setting Up a 3-Node Cluster

### Step 1: Create Data Directories

```bash
# For each server instance
mkdir -p ~/zk1/data ~/zk2/data ~/zk3/data

# Create myid files (server identity)
echo "1" > ~/zk1/data/myid
echo "2" > ~/zk2/data/myid
echo "3" > ~/zk3/data/myid
```

### Step 2: Create Configuration Files

**conf/zoo1.cfg**
```properties
tickTime=2000
dataDir=~/zk1/data
clientPort=2181
initLimit=10
syncLimit=5
server.1=127.0.0.1:2888:3888
server.2=127.0.0.1:2889:3889
server.3=127.0.0.1:2890:3890
```

**conf/zoo2.cfg** (change ports and dataDir)
```properties
tickTime=2000
dataDir=~/zk2/data
clientPort=2182
initLimit=10
syncLimit=5
server.1=127.0.0.1:2888:3888
server.2=127.0.0.1:2889:3889
server.3=127.0.0.1:2890:3890
```

**conf/zoo3.cfg** (similar, clientPort=2183)

### Step 3: Start Each Server

```bash
# Terminal 1
bin/zkServer.sh start conf/zoo1.cfg

# Terminal 2
bin/zkServer.sh start conf/zoo2.cfg

# Terminal 3
bin/zkServer.sh start conf/zoo3.cfg

# Verify status
bin/zkServer.sh status conf/zoo1.cfg
bin/zkServer.sh status conf/zoo2.cfg
bin/zkServer.sh status conf/zoo3.cfg
```

### Step 4: Test Cluster

```bash
# Connect to each node
bin/zkCli.sh -server 127.0.0.1:2181
bin/zkCli.sh -server 127.0.0.1:2182
bin/zkCli.sh -server 127.0.0.1:2183

# In any client, create a znode
create /test "hello"

# In another client, read it
get /test
```

## Docker Setup (Easy Alternative)

### Docker Compose

```yaml
version: '3.8'
services:
  zookeeper1:
    image: zookeeper:3.8
    ports:
      - "2181:2181"
    environment:
      ZOO_MY_ID: 1
      ZOO_SERVERS: >
        server.1=zookeeper1:2888:3888;2181
        server.2=zookeeper2:2889:3889;2181
        server.3=zookeeper3:2890:3890;2181
    networks:
      - zk-network

  zookeeper2:
    image: zookeeper:3.8
    ports:
      - "2182:2181"
    environment:
      ZOO_MY_ID: 2
      ZOO_SERVERS: >
        server.1=zookeeper1:2888:3888;2181
        server.2=zookeeper2:2889:3889;2181
        server.3=zookeeper3:2890:3890;2181
    networks:
      - zk-network

  zookeeper3:
    image: zookeeper:3.8
    ports:
      - "2183:2181"
    environment:
      ZOO_MY_ID: 3
      ZOO_SERVERS: >
        server.1=zookeeper1:2888:3888;2181
        server.2=zookeeper2:2889:3889;2181
        server.3=zookeeper3:2890:3890;2181
    networks:
      - zk-network

networks:
  zk-network:
    driver: bridge
```

### Start with Docker Compose

```bash
docker-compose up -d
docker-compose logs -f

# Test with
docker exec zookeeper1 zkCli.sh -server zookeeper1:2181
```

## Monitoring

### Check Server Status

```bash
# Detailed status
bin/zkServer.sh status

# Output shows:
# ZooKeeper version: 3.8.1
# Mode: leader/follower
# Node count: X
```

### Monitor via JMX

```bash
# Enable in zkServer.sh
export SERVER_JVMFLAGS="-Dcom.sun.management.jmxremote ..."

# Use JConsole to monitor
jconsole
```

### Log Analysis

```bash
# View server logs
tail -f logs/zookeeper.log

# Check for errors
grep ERROR logs/zookeeper.log
```

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Port already in use | Change clientPort in zoo.cfg |
| Server won't start | Check Java version, verify paths |
| Cluster not forming | Verify server.X entries, check myid |
| Connection refused | Ensure server is running on correct port |

## Verification Checklist

```
✓ Java installed (version 8+)
✓ ZooKeeper extracted and accessible
✓ zoo.cfg configured correctly
✓ Data directories created with myid files
✓ All servers can communicate
✓ Client can connect and perform operations
```

## Next Steps

1. Learn about Znodes (data model)
2. Master basic CLI operations
3. Understand sessions and timestamps
