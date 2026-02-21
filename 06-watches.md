# ZooKeeper: Watches & Notifications

## What is a Watch?

A **watch** is a mechanism to get notified when something changes in ZooKeeper without polling.

### Watch Flow

```
Client              Server              Znode
  │                  │                   │
  ├──── watch ───────>                   │
  │    (request)      │                   │
  │                   <─── Registers ────>│
  │                   For this znode
  │
  │             (Znode changes)
  │                   │
  │                   <─── WatchEvent ───┤
  │    <──── Notify ──┤
  │                   │
  │  (Notification)   │
  │  Handle change    │
```

## Types of Watches

### 1. **Data Watch**
Triggered when znode **data changes**.

```bash
# In Client 1: Set up watch
zkCli> get -w /config
{"version": "1.0"}

# In Client 2: Modify data
zkCli> set /config "{\"version\": \"2.0\"}"

# In Client 1: Automatic notification
WATCHER::
WatchedEvent state:SyncConnected type:NodeDataChanged path:/config
```

### 2. **Existence Watch**
Triggered when znode is **created or deleted**.

```bash
# In Client 1: Watch for creation
zkCli> exists -w /service/db

# In Client 2: Create the znode
zkCli> create /service/db "localhost:5432"

# In Client 1: Notification
WATCHER::
WatchedEvent state:SyncConnected type:NodeCreated path:/service/db
```

### 3. **Children Watch**
Triggered when **children list changes** (added or deleted).

```bash
# In Client 1: Watch for children changes
zkCli> ls -w /services
[]  # No children yet

# In Client 2: Add children
zkCli> create /services/api "api-server"
zkCli> create /services/db "db-server"

# In Client 1: Multiple notifications
WATCHER::
WatchedEvent state:SyncConnected type:NodeChildrenChanged path:/services
WATCHER::
WatchedEvent state:SyncConnected type:NodeChildrenChanged path:/services
```

## Watch Characteristics

```
IMPORTANT PROPERTIES:
├── One-time only
│   (Watch fires once, then removed)
│
├── Delivered reliably
│   (If change happens, notification guaranteed)
│
├── Ordered
│   (Notifications in order)
│
├── Client-local
│   (Stored on client, not persisted)
│
└── Lost on disconnection
    (New watch needed after reconnect)
```

### One-Time Trigger Example

```bash
# Setup watch
zkCli> get -w /counter
10

# Change 1
zkCli> set /counter 11
# → NOTIFICATION in client

# Change 2
zkCli> set /counter 12
# → NO NOTIFICATION (watch already fired)
# Need to set watch again

zkCli> get -w /counter
12
# Now watching again
```

## Programming with Watches

### Java - Data Watch

```java
import org.apache.zookeeper.*;
import org.apache.zookeeper.data.Stat;

public class ConfigWatcher implements Watcher {
    private ZooKeeper zk;
    
    public ConfigWatcher(String connectString) throws Exception {
        zk = new ZooKeeper(connectString, 3000, event -> {
            if (event.getType() == Event.EventType.NodeDataChanged) {
                handleConfigChange();
            }
        });
    }
    
    public void watchConfig() throws Exception {
        byte[] data = zk.getData("/app/config", this, null);
        System.out.println("Config: " + new String(data));
        // Watch set: will notify on next change
    }
    
    @Override
    public void process(WatchedEvent event) {
        if (event.getType() == Event.EventType.NodeDataChanged
            && event.getPath().equals("/app/config")) {
            handleConfigChange();
        }
    }
    
    private void handleConfigChange() {
        try {
            byte[] data = zk.getData("/app/config", this, null);
            System.out.println("Config updated: " + new String(data));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### Python - Children Watch

```python
from kazoo.client import KazooClient

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# Watch for service list changes
def watch_services(children, stat, event=None):
    if event:
        print(f"Services changed: {event}")
    print(f"Current services: {children}")
    
    # Reconnect watch
    zk.get_children("/services", watch=watch_services)

# Set initial watch
children = zk.get_children("/services", watch=watch_services)
print(f"Initial services: {children}")

# Keep running
import time
while True:
    time.sleep(1)
```

### Kazoo (Python) - Reactive Patterns

```python
from kazoo.recipe.watchers import DataWatch

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# Automatically re-watches on each change
DataWatch(zk, "/app/config", func=lambda data, stat: 
    print(f"Config updated: {data}"))

# Or with children
from kazoo.recipe.watchers import ChildrenWatch

ChildrenWatch(zk, "/services", func=lambda children: 
    print(f"Services: {children}"))

# Runs forever re-watching
import time
time.sleep(10000)
```

## Common Watch Patterns

### Pattern 1: Leader Election Watcher

```java
public class LeaderElectionWatcher {
    private ZooKeeper zk;
    private String leaderPath = "/election/leader";
    
    public void watchLeader() throws Exception {
        try {
            byte[] leader = zk.getData(leaderPath, event -> {
                if (event.getType() == Event.EventType.NodeDataChanged) {
                    System.out.println("Leader changed!");
                    watchLeader();  // Re-watch
                }
            }, null);
            
            System.out.println("Current leader: " + new String(leader));
        } catch (KeeperException.NoNodeException e) {
            System.out.println("No leader yet, waiting...");
            // Watch for creation
            zk.exists(leaderPath, event -> {
                if (event.getType() == Event.EventType.NodeCreated) {
                    System.out.println("Leader elected!");
                    watchLeader();
                }
            });
        }
    }
}
```

### Pattern 2: Configuration Change Detector

```java
public class ConfigWatcher {
    private ZooKeeper zk;
    private String configPath = "/app/config";
    
    public void startup() throws Exception {
        watchAndApplyConfig();
    }
    
    private void watchAndApplyConfig() throws Exception {
        Stat stat = new Stat();
        byte[] configData = zk.getData(configPath, watchedEvent -> {
            System.out.println("Config changed, reloading...");
            try {
                watchAndApplyConfig();  // Re-watch and reload
            } catch (Exception e) {
                e.printStackTrace();
            }
        }, stat);
        
        applyConfig(new String(configData));
    }
    
    private void applyConfig(String config) {
        // Parse and apply configuration
        System.out.println("Applying config: " + config);
    }
}
```

### Pattern 3: Service Discovery with Auto-Update

```python
from kazoo.recipe.watchers import ChildrenWatch

class ServiceDiscovery:
    def __init__(self, zk):
        self.zk = zk
        self.services = {}
    
    def watch_services(self, service_name):
        path = f"/services/{service_name}"
        
        def update_services(children):
            print(f"Service list changed: {children}")
            for child in children:
                full_path = f"{path}/{child}"
                data, _ = self.zk.get(full_path)
                self.services[child] = data.decode()
            
            self.notify_clients()
        
        # Auto-re-watches on changes
        ChildrenWatch(self.zk, path, func=update_services)
    
    def notify_clients(self):
        print(f"Updated services: {self.services}")
```

## Handling Watch Failures

### Watch Not Triggered?

```
Possible reasons:
1. Change happened before watch was set
   └─ Fix: Read then watch (get -w gets latest)

2. Session expired during watch
   └─ Fix: Reconnect and re-establish watch

3. Network delay
   └─ Fix: Use short timeout, retry
```

### Safe Watch Pattern

```java
public void safeWatch() {
    while (true) {
        try {
            byte[] data = zk.getData("/config", event -> {
                if (event.getType() == Event.EventType.NodeDataChanged) {
                    System.out.println("Changed, re-watching...");
                    safeWatch();
                }
            }, null);
            
            System.out.println("Config: " + new String(data));
            break;  // Watch set, exit
        } catch (KeeperException.NoNodeException e) {
            try {
                // Wait for creation
                zk.exists("/config", event -> {
                    if (event.getType() == Event.EventType.NodeCreated) {
                        safeWatch();
                    }
                });
                break;
            } catch (Exception ex) {
                ex.printStackTrace();
            }
        } catch (Exception e) {
            e.printStackTrace();
            try { Thread.sleep(1000); } catch (InterruptedException ex) {}
        }
    }
}
```

## Watch Performance Considerations

```
Watch Operations Cost:
├── Network traffic: Low
│   (Small watch events)
├── Server memory: Low
│   (Lightweight to track)
└── Update latency: Very low
    (Push-based, not polling)

vs. Polling Approach:
├── Network traffic: High
│   (Many requests)
├── Server load: High
│   (Processing repeated requests)
└── Latency: Variable
    (Depends on poll interval)

Result: Watches are 10-100x more efficient!
```

## Watch Removal/Cancellation

### In Java

```java
// Watches automatically removed after firing
// Manual removal not directly available
// Use try-catch to stop watching:

Watcher w = event -> System.out.println(event);
try {
    zk.getData("/config", w, null);
    // Watch active
    
    // To stop watching, delete the znode or session
} catch (Exception e) {
    // Watch effectively removed
}
```

### In Python (Kazoo)

```python
from kazoo.recipe.watchers import DataWatch

# Create watch
watch = DataWatch(zk, "/config", func=lambda data, stat:
    print(f"Data: {data}"))

# Stop watching
watch.unsubscribe()
```

## Summary

| Type | Trigger | Use Case |
|------|---------|----------|
| **Data** | Znode data changes | Config changes |
| **Existence** | Znode created/deleted | Service availability |
| **Children** | Child list changes | Service list |

## Key Takeaways

```
✓ Watches are one-time triggers
✓ Must re-set after firing
✓ Enable reactive programming
✓ Much more efficient than polling
✓ Reliable and ordered delivery
✓ Push-based notifications
```

## Next Steps

1. Learn Sessions (connection management)
2. Understand ACLs (security)
3. Implement Recipes (locks, elections)
