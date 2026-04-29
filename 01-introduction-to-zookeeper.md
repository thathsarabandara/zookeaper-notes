# 01 - Introduction to Apache ZooKeeper

Apache ZooKeeper is a centralized service for maintaining configuration information, naming, providing distributed synchronization, and providing group services. In simple terms, it is a **distributed coordination service** for distributed applications.

## Why Do We Need ZooKeeper?

In a distributed system, multiple independent processes (nodes) work together to achieve a goal. However, coordination between these nodes is notoriously difficult due to:
- **Partial Failures**: One node might crash while others are still running.
- **Network Partitions**: Nodes might be alive but unable to communicate with each other.
- **Race Conditions**: Multiple nodes trying to perform the same action simultaneously.

Building custom coordination logic for every distributed application (like Kafka, Hadoop, or HBase) would be redundant and error-prone. ZooKeeper provides a robust, standardized way to solve these "Distributed Coordination" problems.

## Key Concepts

- **Coordination Service**: It manages the "who is doing what" in a cluster.
- **High Availability**: ZooKeeper itself is distributed (runs in a cluster called an *Ensemble*) to ensure no single point of failure.
- **Fast Reads**: Optimized for read-heavy workloads, making it ideal for configuration management and service discovery.

## Real-World Use Cases

1.  **Configuration Management**: Storing settings in a central location that all nodes in a cluster can read. When a setting changes, nodes are notified.
2.  **Naming Service (Service Discovery)**: Keeping track of which servers are active and what their IP addresses are.
3.  **Distributed Locking**: Ensuring only one node performs a specific task at a time.
4.  **Leader Election**: Automatically choosing a "Leader" node to manage a cluster (e.g., in Kafka or Solr).
5.  **Group Membership**: Knowing which nodes are currently part of the cluster.

## A Brief History

Originally developed at **Yahoo! Research**, ZooKeeper was created to manage the complexity of their internal distributed systems. It was later contributed to the Apache Software Foundation, where it became a top-level project and a foundation for many other Big Data technologies.

---
**Next Step**: Learn about how ZooKeeper works under the hood in [02 - Architecture and Internals](./02-architecture-and-internals.md).
