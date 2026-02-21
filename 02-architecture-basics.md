# ZooKeeper: Architecture Basics

## High-Level Architecture

```
┌─────────────────────────────────────────────────┐
│         ZooKeeper Client Applications            │
│    (Kafka, HBase, Storm, your app, etc)         │
└────────┬────────────────────────────────┬────────┘
         │                                │
    Client Library                   Client Library
         │                                │
┌────────▼──────────────────────────────▼────────┐
│                                                 │
│      ZooKeeper Cluster (Ensemble)               │
│                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌────────┐ │
│  │  Server 1   │  │  Server 2   │  │ Server │ │
│  │  (Leader)   │  │ (Follower)  │  │   3    │ │
│  └──────┬──────┘  └──────┬──────┘  └───┬────┘ │
│         │                │              │      │
│         └────────────────┴──────────────┘      │
│                  Replicated State              │
│                                                 │
└────────────────────────────────────────────────┘
```

## Components

### 1. **ZooKeeper Server**
- Maintains replica of state machine
- Serves client read requests
- Participates in consensus protocol
- Writes to disk before updates

### 2. **Client**
- Connects to one server in ensemble
- Sends read/write requests
- Receives notifications through watches
- Maintains session with server

### 3. **Ensemble (Cluster)**
- Typically 3, 5, or 7 servers
- Uses leader-based consensus (Zab protocol)
- Even number of servers not recommended

```
Recommended Ensemble Sizes:
─────────────────────────
Servers  Fault Tolerance  Use Case
─────────────────────────
  1      None             Development/Testing
  3      1 failure        Small clusters
  5      2 failures       Medium clusters
  7      3 failures       Large clusters
```

## Request Processing Flow

### Write Request Sequence

```
1. Client sends write request to any server
                ↓
2. Server forwards to Leader (if needed)
                ↓
3. Leader proposes request to all followers
                ↓
4. Followers acknowledge (form quorum)
                ↓
5. Leader commits when quorum reached
                ↓
6. All servers apply update
                ↓
7. Response sent to client
```

### Read Request Sequence

```
1. Client sends read request to connected server
                ↓
2. Server reads from local replica
                ↓
3. Immediate response (very fast!)
```

## Leader Election

### How Leader is Chosen

```
Server Startup → Election Round → Voting
                        ↓
                   Highest ID Wins
                        ↓
                   Leader Announced
                        ↓
                  Followers Accept
```

### Zab Protocol (Zookeeper Atomic Broadcasting)

The protocol that ensures:
- **Atomicity**: All servers apply same updates
- **Total Ordering**: Updates happen in same order everywhere
- **Reliability**: Updates persist

#### Three Phases:
1. **Discovery**: New leader finds latest state from followers
2. **Synchronization**: Followers sync with leader
3. **Broadcast**: Leader broadcasts updates to all

## Data Model: Hierarchical Tree

```
/
├── /brokers                 (Kafka)
│   ├── /brokers/ids
│   └── /brokers/topics
├── /config
│   ├── /config/database
│   └── /config/server
├── /election               (Leader Election)
│   └── /election/master
└── /locks                  (Distributed Locks)
    ├── /locks/resource1
    └── /locks/resource2
```

**Key Points:**
- Tree structure like filesystem
- Each node is a **Znode**
- Path is absolute and unique
- Data stored at each node

## Client-Server Architecture

### Connection Establishment

```
Client                              Server
   │                                  │
   ├─── TCP Connection ──────────────>│
   │                                  │
   ├──── CONNECT Request ────────────>│
   │                    <── CONNECT Response ────┤
   │                   (sessionId, timeout)      │
   │                                  │
   │  Session Established             │
   │  Heartbeat every 1/3 timeout     │
   │                                  │
   ├──── Periodic Ping ───────────────>│
   │                    <─── Ping Response ─────┤
   │                                  │
```

## State Management

### Server States

```
┌─────────────┐
│   LOOKING   │  (Electing leader)
└──────┬──────┘
       │
       ▼
┌─────────────┐     
│ FOLLOWING   │  (Server is follower)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  LEADING    │  (Server is leader)
└─────────────┘
```

### Client States

```
CONNECTING → CONNECTED → CLOSED
   (initial)  (normal)   (session expired)
```

## Quorum Concept

### Definition
Minimum number of servers required to commit a change.

```
Ensemble Size → Quorum Size → Fault Tolerance
─────────────────────────────────────────────
      3       →      2      →    1 server
      5       →      3      →    2 servers
      7       →      4      →    3 servers

Formula: Quorum = Ensemble_Size / 2 + 1
```

### Why Quorum Matters

```
Example: 5-server ensemble, quorum = 3

Scenario 1: 2 servers down
            3 servers alive (≥ quorum)
            ✓ Cluster operational

Scenario 2: 3 servers down
            2 servers alive (< quorum)
            ✗ Cluster unavailable
```

## Communication Patterns

### Synchronous Replication

All servers must receive update before acknowledgment:
- **Pro**: Strong consistency
- **Con**: Higher latency

### Reliable Ordered Broadcast

Updates delivered in order via Zab protocol:
- No message loss
- No message duplication
- Order preserved

## Summary

| Aspect | Description |
|--------|-------------|
| **Ensemble** | 3-7 servers for HA |
| **Leader** | ONE server handles writes |
| **Quorum** | Majority consensus |
| **Zab Protocol** | Ensures consistency |
| **Tree Structure** | Hierarchical Znodes |
| **Fast Reads** | Local server, no consensus |
| **Slow Writes** | Need quorum agreement |

## Next Steps

- Understand Znodes in detail
- Learn basic operations (create, read, update, delete)
- Master session management
