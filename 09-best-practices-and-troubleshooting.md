# 09 - Best Practices and Troubleshooting

Running ZooKeeper in production requires careful planning. Here are the "Golden Rules" and common pitfalls.

## Best Practices

### 1. Separate Transaction Logs from Data Snapshots
ZooKeeper writes every transaction to a log before committing. This is disk-intensive.
- Use a dedicated, fast disk (SSD) for transaction logs (`dataLogDir`).
- Keep the `dataDir` (snapshots) on a separate disk if possible.

### 2. Avoid Large Data in ZNodes
ZooKeeper is designed for coordination, not storage.
- Keep ZNode data small (ideally < 10KB).
- If you need to share large files, store the file in S3/HDFS and store only the **metadata/link** in ZooKeeper.

### 3. Handle Connection Loss and Session Expiration
In your client code, you must handle three main events:
- **Connection Loss**: The client lost connectivity but might reconnect. You should retry.
- **Session Expiration**: The session is gone. You must re-establish the session and re-create any ephemeral nodes/watches.
- **Node Exists/No Node**: Be prepared for race conditions where a node you're trying to create was just created by someone else.

### 4. Monitor the Snapshot Growth
If you have many writes, the number of snapshots will grow.
- Use `autopurge.snapRetainCount` and `autopurge.purgeInterval` in `zoo.cfg` to clean up old snapshots automatically.

## Troubleshooting

### "Too many open files"
ZooKeeper maintains a connection for every client. Ensure the system `ulimit` for the ZooKeeper user is high enough (e.g., 65535).

### High Latency / Session Timeouts
- Check if the JVM is undergoing a "Stop-the-world" Garbage Collection.
- Check disk I/O wait times. If the transaction log disk is slow, the entire ensemble will slow down.
- Ensure the network is stable. Even a few seconds of network drop can cause session timeouts.

### "Leader Election takes too long"
- Ensure you have an odd number of nodes.
- Check connectivity on port 3888 between all nodes.

### Data Inconsistency
- Ensure that `myid` files are unique across the ensemble.
- Verify that the `server.X` entries in `zoo.cfg` are identical on all nodes.

---
**Next Step**: Put your knowledge to the test with the [10 - Practice Project](./10-practice-project.md).
