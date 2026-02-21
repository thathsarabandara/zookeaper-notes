# ZooKeeper: Internals & Zab Protocol

## Zab Protocol (Zookeeper Atomic Broadcasting)

### What is Zab?

**Zab** is the consensus protocol that makes ZooKeeper work.

```
Problems Zab solves:
├─ Order: All servers apply updates in same order
├─ Atomicity: Either all accept or none do
├─ Reliability: Updates don't get lost
└─ Timeliness: Updates propagate quickly
```

## Zab Phases

### Phase 1: Discovery

**When new leader or server joins**

```
New Server                    Potential Leader
     │                              │
     ├─── Votes for leader ────────>│
     │                              │
     │<─── Leader confirmation ────┤
     │                              │
     ├─ Sends highest Zxid ──────>│
     │   (what it last saw)         │
     │                              │
     │<─ Leader's Zxid ────────────┤
     │   (info about state)         │
     │                              │
Synchronization ready (Phase 2 next)
```

Leader determines:
```
├─ Highest Zxid seen by quorum
├─ Which transactions new server needs
└─ Starting point for sync
```

### Phase 2: Synchronization

**Bring new servers up to latest state**

```
Leader                    Follower
  │                          │
  ├─ DIFF messages ─────────>│
  │  (updates since last sync)
  │                          │
  │<─ ACK ─────────────────┤
  │                          │
  │─ COMMIT ──────────────>│
  │  (new epoch ready)       │
  │                          │

Follower now has:
├─ All committed transactions
├─ Same state as leader
└─ Ready to process client requests
```

### Phase 3: Broadcast (Normal Operation)

**Process client requests**

```
Client              Leader              Followers
  │                   │                  │    │
  ├── SET request ───>│                  │    │
  │                   │                  │    │
  │                   ├─ PROPOSE ───────────────>
  │                   │  (broadcast update)    │
  │                   │                  │    │
  │                   │<─ ACK ────────────────┤
  │                   │  (server 1)      │    │
  │                   │<─ ACK ────────────────┤
  │                   │  (server 2)      │    │
  │                   │                  │    │
  │                   ├── Wait for quorum...
  │                   │   (majority -> consensus)
  │                   │                  │    │
  │                   ├─ COMMIT ───────────────>
  │                   │  (all servers   │    │
  │                   │   apply update)  │    │
  │                   │                  │    │
  │<─ ACK ────────────┤                  │    │
  │  (write confirmed)│                  │    │
```

## Zxid Deep Dive

### Understanding Zxid

```
Zxid = 64-bit transaction ID

┌──────────────────┬──────────────────┐
│ Epoch (32 bits)  │  Counter (32 bits)│
│ Leader election  │  Transaction num   │
└──────────────────┴──────────────────┘

Example: 0x500000042
         │ └─────────────┘
         │   Counter = 0x42 = 66
         Epoch = 5 (5th leader)
```

### Zxid Ordering

```
Zxid 0x100000001  (Server 1 as leader, first transaction)
Zxid 0x100000002  (Server 1 as leader, second transaction)
...
Zxid 0x100000100  (Server 1, 256th transaction)

Election: Server 2 becomes leader
Zxid 0x200000001  (Server 2, starts from 1 again)
Zxid 0x200000002
Zxid 0x200000003

Guarantee: 0x100000100 < 0x200000001
          (Always increasing)
          (Can order all events)
```

## State Machine Replication

```
ZooKeeper implements state machine replication (SMR):

Assumption: If all servers start in same state
            and apply same operations in same order
            they'll end up in same state (determinism)

Implementation:
   Server 1        Server 2        Server 3
   ├─ Apply A      ├─ Apply A      ├─ Apply A
   ├─ Apply B      ├─ Apply B      ├─ Apply B
   ├─ Apply C      ├─ Apply C      ├─ Apply C
   └─ State: Z     └─ State: Z     └─ State: Z

ZooKeeper's Zab ensures:
├─ All servers see A, B, C in that order
├─ Even if messages arrive out of order on network
└─ Consistency guaranteed (all end up in Z state)
```

## Failure Recovery

### Scenario: Server Crashes During Write

```
Leader                    Follower          Client
  │                          │               │
  ├─ PROPOSE write ─────────>│               │
  │                          │               │
  │<─ ACK ────────────────┤               │
  │                          │               │
  │─ CRASH! ✗              │               │
  │       (died)            │               │
  │                          │               │
  │                     Quorum lost         │
  │                     (2 servers, need 3)│
  │                          │               │
  │                          │       Client waits...
  │                          │               │
  │ (Recovery via election)  │               │
  │            New leader elected           │
  │              │                          │
  │         (followers sync)                │
  │              │                          │
  │              ├─ Check: was write committed?
  │              │  └─ NO: Not in quorum, so NO
  │              │
  │              ├─ Discard uncommitted writes
  │              │
  └──────────────┴──────────────→ ✗ Write failed
                                (client retries)
```

### Scenario: Server Recovers

```
Server down for hours...
  │
  └─ Comes back online
     │
     ├─ Reads log/snapshot
     │  (recovers up to last applied)
     │
     ├─ Connects to leader
     │
     ├─ Leader identifies: You're at Zxid 0x100000050
     │  I'm at Zxid 0x100000100
     │
     ├─ Send DIFF: Zxid 0x100000051 - 0x100000100
     │  (all updates since your crash)
     │
     ├─ Follower applies them
     │
     ├─ Now in sync with leader
     │
     └─ Ready to serve requests again!
```

## Transaction Log & Snapshots

### Transaction Log

```
Location: dataDir/version-2/

Contains:
├─ log.1 (transaction log, gzipped)
├─ log.2
├─ log.3
└─ ...

Structure:
Header: [Zxid, session id, cxid, type, path, ...]
Data:   [Actual transaction data]
CRC:    [Checksum]
```

### Snapshots

```
Location: dataDir/version-2/

Contains:
├─ snapshot.0 (state at Zxid 0x0)
├─ snapshot.100 (state at Zxid 0x100)
├─ snapshot.200 (state at Zxid 0x200)
└─ ...

File format:
├─ Session info
├─ All nodes (path, data, stat, ACL)
├─ Configuration
└─ CRC32 checksum
```

### Recovery Process

```
On server startup:

1. Find latest snapshot
   └─ Load snapshot.200 (state at Zxid 0x200)

2. Find logs after snapshot
   └─ Find logs from 0x201 onwards
   
3. Replay logs
   ├─ Parse log.2, log.3, ...
   ├─ Apply each transaction
   └─ Update state to latest

4. Verify integrity
   └─ CRC matches

5. Ready to serve!
```

## Quorum Commits

### How Commit Works

```
Leader has proposal:
  "Create /app/config with value X"

Leader sends PROPOSE to all followers:

Follower 1: PROPOSE received → ACK
Follower 2: PROPOSE received → ACK
Follower 3: PROPOSE received → ACK (CRASH!)

ACK count: 3 (including leader)
Quorum: 3/5 = 3 ✓ REACHED!

Leader sends COMMIT to all:
├─ Follower 1: COMMIT
├─ Follower 2: COMMIT
└─ Follower 3: (offline, will get it on recovery)

Result:
├─ Written to disk (durable)
├─ Will survive failures
└─ Guaranteed to be replicated
```

### Commit Example Failure

```
Proposal: "Update /counter = 5"

Quorum = 3/5

ACKs received: 2 (not enough!)

Result: Waits for 3rd ACK...

If no 3rd ACK within timeout:
  └─ Transaction aborted
  └─ Client gets exception
  └─ Can retry
```

## Server Roles

### Leader

```
Responsibilities:
├─ Receive client writes  
├─ Propose transactions
├─ Send COMMIT when quorum reached
├─ Send PING heartbeat to followers
└─ Initiate election if quorum lost

Handling:
├─ Processes writes directly
├─ Reads forwarded to self
└─ Sends all traffic to followers
```

### Follower

```
Responsibilities:
├─ Receive leader updates
├─ Apply transactions in order
├─ ACK proposals
├─ Process client reads (from local cache!)
└─ Vote in leader election

Behavior:
├─ Forwards writes to leader (usually)
├─ Reads served locally (fast!)
└─ ACKs leader's proposals
```

### Observer (Optional)

```
Like Follower but cannot vote in election:

Benefits:
├─ Can handle reads
├─ Doesn't participate in quorum
└─ Useful for:
    ├─ Scaling reads (non-voting)
    └─ Multi-datacenter replicas

Configuration:
└─ server.4=zk4:2888:3888:observer
```

## Memory Management

### Heap Usage Calculation

```
Total heap = Clients + Snapshots + Trees + Buffer

Clients connections: ~1MB per 100 clients
Snapshots in memory: Size of largest snapshot
Tree size: Number of znodes × average size
Buffers: Request/response buffers

Typical: 1GB - 4GB heap
```

### Garbage Collection Impact

```
Young generation GC: ~1-5ms
Old generation GC: ~100-500ms

ZooKeeper objects:
├─ Tree snapshots (transient)
├─ Client buffers (small)
└─ Session objects (long-lived)

Tuning:
├─ Smaller heap → more GC pauses
├─ Larger heap → longer GC pauses
└─ G1GC recommended for >4GB heap
```

## Summary: Consensus Flow

```
1. Client sends write → Leader
2. Leader proposes to followers  
3. Followers ACK (quorum gathered)
4. Leader commits (applies locally)
5. Leader sends COMMIT to followers
6. Followers apply transaction
7. Client receives confirmation
8. Update durable & replicated!
```

## Key Internals Properties

| Property | Value | Impact |
|----------|-------|--------|
| **Zxid** | 64-bit number | Orders transactions |
| **Quorum** | (N/2)+1 | Consensus required |
| **Phase 1** | Discovery | Find leader state |
| **Phase 2** | Sync | Align follower state |
| **Phase 3** | Broadcast | Process requests |
| **Epochs** | Per leader | Zxid prefix |

## Next Steps

1. Learn production deployment
2. Troubleshooting techniques
3. Real-world case studies
