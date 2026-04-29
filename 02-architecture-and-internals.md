# 02 - ZooKeeper Architecture and Internals

To provide high availability and consistency, ZooKeeper runs across multiple servers. This group of servers is known as an **Ensemble**.

## The Ensemble Model

A ZooKeeper ensemble typically consists of an **odd number of nodes** (e.g., 3, 5, or 7). 
- **Leader**: One node is elected as the leader. All "write" requests are routed through the leader.
- **Followers**: The rest of the nodes are followers. They handle "read" requests and participate in the voting process for writes and leader election.

### Why an Odd Number?
ZooKeeper uses a **Quorum** system. To perform any write operation or elect a leader, a majority of nodes must agree.
- In a 3-node ensemble, a quorum is 2. It can tolerate 1 failure.
- In a 4-node ensemble, a quorum is 3. It can also only tolerate 1 failure.
Therefore, adding a 4th node doesn't increase fault tolerance; it just adds overhead.

## Request Flow

1.  **Read Requests**: Can be handled by any server (Leader or Follower). This makes reads extremely fast.
2.  **Write Requests**: If a client sends a write to a follower, the follower forwards it to the leader. The leader then broadcasts the change to all followers.

## ZAB Protocol (ZooKeeper Atomic Broadcast)

ZooKeeper uses a custom protocol called **ZAB** to ensure consistency across the ensemble. It has two main phases:

1.  **Leader Election**: When the ensemble starts or the current leader fails, nodes vote to elect a new leader.
2.  **Atomic Broadcast**: Once a leader is established, it ensures that all write operations are broadcast to the followers in the exact same order and applied atomically.

## Guarantees

ZooKeeper provides several key guarantees that are vital for distributed systems:

- **Sequential Consistency**: Updates from a client will be applied in the order they were sent.
- **Atomicity**: Updates either succeed or fail. No partial results.
- **Single System Image**: A client will see the same view of the service regardless of the server it connects to.
- **Reliability**: Once an update has been applied, it will persist from that time forward until it is overwritten.
- **Timeliness**: The clients' view of the system is guaranteed to be up-to-date within a certain time bound (eventual consistency for reads, but "sync" can be used for stronger guarantees).

---
**Next Step**: Explore how ZooKeeper stores data in [03 - Data Model and ZNodes](./03-data-model-and-znodes.md).
