# 08 - Distributed Coordination Patterns

The real power of ZooKeeper lies in its ability to implement complex distributed patterns using simple primitives (ZNodes, Watches, and Sessions).

## 1. Leader Election

When multiple nodes want to perform a task but only one should be the "Leader":
1.  Each node creates an **Ephemeral Sequential** ZNode under `/election` (e.g., `/election/node-001`, `/election/node-002`).
2.  The node with the **smallest sequence number** becomes the Leader.
3.  Other nodes watch the node with the sequence number just smaller than theirs.
4.  If the Leader crashes, its ephemeral node disappears, and the next node in line becomes the Leader.

## 2. Distributed Locks

To ensure mutual exclusion across a cluster:
1.  Clients create an **Ephemeral Sequential** ZNode under `/lock`.
2.  A client holds the lock if its ZNode has the smallest sequence number.
3.  If not, the client sets a watch on the ZNode with the next smallest sequence number.
4.  When the watch fires, the client checks if it now holds the smallest number.
5.  To release the lock, the client simply deletes its ZNode.

## 3. Group Membership / Service Discovery

To keep track of which services are active:
1.  A "parent" node is created (e.g., `/services/order-service`).
2.  When a service instance starts, it creates an **Ephemeral** node under the parent (e.g., `/services/order-service/192.168.1.50:8080`).
3.  Clients watch the `/services/order-service` parent.
4.  When an instance crashes, its ephemeral node is deleted, and all clients are notified via the watch.

## 4. Distributed Barriers

To coordinate multiple nodes starting a task at the same time:
1.  All nodes create a ZNode under `/barrier/node-X`.
2.  All nodes watch a specific "start" node (e.g., `/barrier/ready`).
3.  When the coordinator creates `/barrier/ready`, all nodes start their work simultaneously.

## 5. Distributed Configuration

1.  Configuration is stored in a ZNode (e.g., `/config/app-settings`).
2.  All application instances set a watch on that ZNode.
3.  When an administrator updates the configuration, all instances receive a notification and reload the settings immediately.

---
**Next Step**: Learn how to keep your ZooKeeper healthy in [09 - Best Practices and Troubleshooting](./09-best-practices-and-troubleshooting.md).
