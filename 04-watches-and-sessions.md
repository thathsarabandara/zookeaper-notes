# 04 - Watches and Sessions

ZooKeeper is not just a passive data store; it allows clients to "subscribe" to changes. This is achieved through **Watches**.

## Watches: The Event-Driven Model

A Watch is a **one-time trigger** that is sent to the client when the data for which the watch was set changes.

### How Watches Work:
1.  A client sets a watch on a ZNode (e.g., during a `getData` or `exists` call).
2.  When the ZNode changes (updated or deleted), ZooKeeper sends a notification to the client.
3.  **Crucial Point**: The watch is "consumed" after it fires. If the client wants further notifications, it must set a new watch.

### Why One-Time Triggers?
This design prevents "event storms." If a ZNode is updated 1,000 times a second, the client only gets one notification and then can choose when to read the latest data and set a new watch.

## Sessions

When a client connects to a ZooKeeper server, a **Session** is established.

- **Session ID**: Every session has a unique 64-bit ID.
- **Timeouts**: The client sends heartbeats to keep the session alive. If the server doesn't receive a heartbeat within the negotiated `sessionTimeout` period, the session is expired.
- **Ephemeral Cleanup**: When a session expires, all ephemeral nodes created by that client are automatically deleted.

### Session States
- **Connecting**: The client is trying to establish a connection.
- **Connected**: The client is successfully connected to a server in the ensemble.
- **Closed**: The session has been explicitly closed by the client.
- **Expired**: The session has timed out.

## Reliability and Ordering

- Watches are ordered. A client will never see a change for which it has a watch set without first seeing the watch event.
- Watch events for a particular ZNode are delivered in the same order that the updates were applied to that ZNode.

---
**Next Step**: Learn how to set up your own environment in [05 - Installation and Configuration](./05-installation-and-configuration.md).
