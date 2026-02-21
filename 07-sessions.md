# ZooKeeper: Sessions & Timeouts

## What is a Session?

A **session** is a relationship between a ZooKeeper client and a server.

```
┌─────────────┐                          ┌─────────────┐
│   Client    │ ←── TCP Connection ──→   │   Server    │
│ (Session)   │  ← Session ID, Timeout → │ (Tracking)  │
└─────────────┘                          └─────────────┘
```

## Session Lifecycle

### Session States

```
CONNECTING  ---→  CONNECTED  ---→  CLOSED
   (initial)     (normal)        (ended)
     ↓              ↑ ↓
     └── RECONNECTING ─┘
       (temp disconnect)
```

### Detailed State Flow

```
1. CONNECTING
   - Client connects to server
   - Sends CONNECT request
   - Waits for response

2. CONNECTED
   - Session established
   - Can perform operations
   - Receives watch notifications
   - Heartbeat sent periodically

3. RECONNECTING (automatic)
   - Network gap detected
   - Client reconnects transparently
   - Operations buffered (limited)
   - Session NOT lost if within timeout

4. CLOSED
   - Session expired (no contact > timeout)
   - Or explicitly closed by client
   - Ephemeral znodes deleted
   - Can't perform operations
```

## Session Timeline Example

```
Time →

Client creates ZooKeeper connection
                    │
                    ▼
           ┌─ CONNECTING ─┐
           │ (500ms)      │
           └───────────────┘
                    │
                    ▼
           ┌─ CONNECTED ──────────────────┐
           │ Heartbeat every: 1/3 timeout │
           │ Can do operations            │
           └──────────────────────────────┘
                    │
           Network failure (client offline)
                    │
                    ▼
           ┌─ RECONNECTING ────────────────┐
           │ Grace period: 2/3 timeout     │
           │ Operations: buffered          │
           └───────────────────────────────┘
                    │
            ┌───────┴───────┐
            │               │
      Reconnected     Timeout elapsed
      within timeout  (no reconnect)
            │               │
            ▼               ▼
        CONNECTED       CLOSED
   (Session intact)   (Session lost)
```

## Session Timeout

### What Happens During Network Failure?

```
────────────────────────────────────────────────────────
   0        timeout/3      2*timeout/3      timeout
   │           │               │              │
Connect      Normal       RECONNECTING      Session
 OK         operation      phase starts      EXPIRES
            Heartbeat
            still being
            sent

Grace Period: From "loss of contact" to "session expires"
────────────────────────────────────────────────────────
Safe to reconnect anywhere in this period
```

### Default Timeout: 30 seconds

```
Typical Scenario:
├─ 0-10s: CONNECTED (normal operations)
├─ 10s: Network failure → enters RECONNECTING
├─ 10-20s: Grace period (session NOT lost)
│          Client tries to reconnect
├─ 20s: Reconnect successful → back to CONNECTED ✓
├─ 25s: Another network issue → RECONNECTING again
├─ 35s: OH NO! 30s timeout exceeded → CLOSED ✗
│ Now session is LOST
│ Ephemeral znodes deleted
│ Can't perform operations
```

### Configurable Timeout

```java
// Set session timeout in ZooKeeper constructor
ZooKeeper zk = new ZooKeeper(
    "localhost:2181",
    30000,  // 30 second timeout
    event -> System.out.println(event)
);
```

### Timeout Selection Guidelines

```
Use Case → Recommended Timeout

High-latency network    → 60-120 seconds
(Cloud, WAN)

Local network           → 10-30 seconds
(Data center)

Development/Testing     → 5-10 seconds
(Faster failure detection)

Stability > Latency     → 45-90 seconds
(Finance, critical systems)

Low latency required    → 5-15 seconds
(Real-time apps)
```

## Session ID

### What is Session ID?

```
└─ Unique 64-bit identifier
   └─ Server assigns during CONNECT
   └─ Tracks client across reconnects
   └─ Session persists with same ID (if within timeout)
   └─ Can view: zkCli> stat /
     sessionid = 0x17a6d5c2f030001
```

### Session ID Format

```
Bits 0-31:  Random number
Bits 32-47: Server ID (which server assigned)
Bits 48-63: Session sequence counter
```

### Why Session ID Matters?

```
Example: Service Health Check

Server registers itself:
create -e /services/api "http://localhost:3000"
  (Session: 0x17a6d5c2f030001)

Network drops → Server still rebooting
  BUT: Session timeout NOT elapsed
  Server reconnects with same session ID
  Ephemeral znode STILL EXISTS ✓

Another scenario:
Network drops → Server slow to reconnect
  > 30 seconds pass
  Session expires → NEW session ID
  Old ephemeral znode DELETED
  Other services detect failure ✓
```

## Ephemeral Znode Lifetime

### Ephemeral Znode Deletion Trigger

```
Ephemeral Znode exists when:
├─ Session CONNECTED
├─ Session RECONNECTING (within timeout)
└─ Session still valid

Ephemeral Znode DELETED when:
└─ Session CLOSED (expired or explicit close)
```

### Real Example: Service Discovery

```bash
# Terminal 1: Server A registers
zkCli -server zk1:2181 > create -e /services/api "api-server"
Created /services/api

# Terminal 2: Service discovery app
zkCli -server zk1:2181 > ls -w /services
[api]

# Server A crashes
# Within 30 seconds:
#   Service discovery sees no change (session reconnecting)

# After 30 seconds:
#   Session expires
#   /services/api auto-deleted
#   Service discovery gets CHANGE event
#   (NodeChildrenChanged on /services)

# Service discovery updates list
[api]  → []

# Can retry with another service or fail over
```

## Session Event Handling

### Connection Events

```java
public class SessionHandler implements Watcher {
    @Override
    public void process(WatchedEvent event) {
        // Session state changed
        switch (event.getState()) {
            case SyncConnected:
                System.out.println("Connected to ZooKeeper");
                // Safe to perform operations
                break;
                
            case Disconnected:
                System.out.println("Disconnected (might reconnect)");
                // Stop accepting new requests
                // But don't mark as failed yet
                break;
                
            case Expired:
                System.out.println("Session expired!");
                // Must close and create new ZooKeeper instance
                // Ephemeral znodes are gone
                break;
                
            case AuthFailed:
                System.out.println("Authentication failed");
                break;
        }
    }
}
```

### Python Session Handler

```python
from kazoo.client import KazooClient

def state_listener(state):
    if state == KazooClient.LOST:
        print("Session lost - reconnecting...")
    elif state == KazooClient.CONNECTED:
        print("Connected")
    # Auto-reconnects unless explicitly stopped

zk = KazooClient(hosts='127.0.0.1:2181')
zk.add_listener(state_listener)
zk.start()
```

## Heartbeat Mechanism

### How Heartbeat Works

```
Client                              Server
  │                                  │
  ├───────── (operating) ──────────>│
  │                                  │
  │ (1/3 timeout elapsed)            │
  │                                  │
  ├───────── PING ──────────────────>│
  │          <────── PING_RESPONSE ──┤
  │                                  │
  │ Heartbeat confirmed              │
  │ Session continues                │
  │                                  │
  │ (1/3 timeout elapsed again)      │
  │                                  │
  ├───────── PING ──────────────────>│
  │          <────── PING_RESPONSE ──┤
  │                                  │
```

### Example with 30s Timeout

```
Heartbeat sent every: 30s / 3 = 10 seconds

Timeline:
────────────────────────────────────────────
0s      10s     20s     30s     40s     50s
│       │       │       │       │       │
PING ──> PING ──> PING ──>
│       │       │
Ack     Ack     Ack

If no Ack after 20s timeout (2/3 of timeout), 
client switches to RECONNECTING mode
```

## Handling Session Expiration

### Graceful Recovery

```java
public class ResilientZooKeeperClient {
    private ZooKeeper zk;
    
    public void handleSessionExpired() {
        System.out.println("Session expired, recreating...");
        try {
            zk.close();  // Clean up old session
        } catch (Exception e) {}
        
        // Create new session
        try {
            zk = new ZooKeeper("localhost:2181", 30000, 
                event -> handleSessionExpiration());
            System.out.println("New session created");
            
            // Re-establish watches, re-register services, etc.
            setup();
        } catch (IOException e) {
            System.err.println("Failed to recreate session");
            // Retry logic or failover
        }
    }
}
```

### With Kazoo (Auto-reconnect)

```python
from kazoo.client import KazooClient

zk = KazooClient(hosts='127.0.0.1:2181')

# Kazoo handles reconnects automatically
# But watches need manual re-establishment

def watch_path(path):
    try:
        data = zk.get(path)
        print(f"Data: {data}")
    except Exception as e:
        print(f"Error: {e}")
    
    # Kazoo recipe handles re-watching automatically
    from kazoo.recipe.watchers import DataWatch
    DataWatch(zk, path, func=lambda data, stat:
        print(f"Updated: {data}"))

zk.start()
watch_path("/app/config")
```

## Session Best Practices

```
DO:
✓ Handle Expired event specifically
✓ Use reasonable timeout (30-60s typical)
✓ Re-establish watches after reconnect
✓ Re-register ephemeral znodes after reconnect
✓ Use connection state listener

DON'T:
✗ Ignore Expired state
✗ Reuse ZooKeeper instance after Expired
✗ Set timeout too low (<5s)
✗ Set timeout too high (>2min)
✗ Assume automatic re-watch
```

## Performance Tip: Batch Operations Within Session

```java
// Create session
ZooKeeper zk = new ZooKeeper("localhost:2181", 30000, null);

// Batch multiple operations within one session
for (int i = 0; i < 1000; i++) {
    zk.create("/queue/item" + i, data, ids, mode);
    // Reuses same session, much faster
}

// vs. creating new connection for each:
for (int i = 0; i < 1000; i++) {
    // DON'T: Each iteration creates new session
    // Very slow!
}
```

## Summary

| Concept | Details |
|---------|---------|
| **Session** | Client-server connection |
| **Timeout** | Grace period before expiration |
| **Heartbeat** | Sent every timeout/3 |
| **Ephemeral** | Deleted on session close |
| **Session ID** | Unique identifier |
| **Expires** | After timeout elapsed |

## Next Steps

1. Learn ACLs (Access Control)
2. Master Recipes (locks, elections)
3. Advanced consistency concepts
