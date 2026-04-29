# 10 - Practice Project: Distributed Service Registry

In this project, you will build a simple **Service Registry and Discovery** system. This is a core component of microservices architectures.

## The Goal
1.  **Service Instances**: Multiple processes that "register" themselves in ZooKeeper when they start.
2.  **Service Consumer**: A process that "discovers" all available instances and gets notified if an instance goes down.

## Prerequisites
- A running ZooKeeper instance (local or docker).
- Python installed.
- Install the Kazoo library: `pip install kazoo`

## Part 1: The Service Registry (Provider)

Create a file named `provider.py`. This script simulates a service instance.

```python
import time
import socket
from kazoo.client import KazooClient

# 1. Connect to ZooKeeper
zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

# 2. Define service info
service_name = "payment-service"
instance_id = socket.gethostname() + ":" + str(time.time())
path = f"/services/{service_name}/{instance_id}"

# 3. Ensure the parent path exists
zk.ensure_path(f"/services/{service_name}")

# 4. Register the service as an EPHEMERAL node
# The data stored is the address of the service
zk.create(path, b"192.168.1.100:8080", ephemeral=True)

print(f"Registered {service_name} at {path}")

try:
    while True:
        time.sleep(1) # Keep the session alive
except KeyboardInterrupt:
    zk.stop()
```

## Part 2: The Service Discovery (Consumer)

Create a file named `consumer.py`. This script watches for available instances.

```python
import time
from kazoo.client import KazooClient

zk = KazooClient(hosts='127.0.0.1:2181')
zk.start()

service_path = "/services/payment-service"

@zk.ChildrenWatch(service_path)
def watch_children(children):
    print(f"\n--- Update: Available instances for 'payment-service' ---")
    if not children:
        print("No instances available!")
    for child in children:
        # Get data for each instance
        data, stat = zk.get(f"{service_path}/{child}")
        print(f"Instance: {child} -> Address: {data.decode()}")

print("Monitoring payment-service. Press Ctrl+C to stop.")

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    zk.stop()
```

## Tasks to Practice
1.  **Run the Consumer**: Start `python consumer.py`. It should say no instances are available.
2.  **Start a Provider**: In a new terminal, run `python provider.py`. Observe the Consumer terminal.
3.  **Start another Provider**: Run another instance of `provider.py`. Observe the Consumer.
4.  **Simulate Failure**: Kill one of the Provider processes (Ctrl+C). Observe how quickly the Consumer is notified.
5.  **Challenge**: Modify `provider.py` to store a "load" value (e.g., CPU usage) in the ZNode data, and have the `consumer.py` print the instance with the lowest load.

---
Congratulations! You have completed the ZooKeeper Masterclass. You now understand the core principles, architecture, and patterns required to build and maintain distributed systems.
