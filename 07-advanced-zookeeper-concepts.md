# 07 - Advanced ZooKeeper Concepts

To become a ZooKeeper expert, you need to understand security, transactions, and the nuances of its consistency model.

## ACLs (Access Control Lists)

ZooKeeper uses ACLs to control who can perform operations on a ZNode. Unlike Unix permissions, ZooKeeper ACLs are not recursive (applying to children).

### ACL Structure: `scheme:id:permissions`
- **Schemes**:
    - `world`: Anyone.
    - `auth`: Any authenticated user.
    - `digest`: Username/password.
    - `ip`: Based on client IP address.
- **Permissions**:
    - `CREATE` (c): Can create children.
    - `DELETE` (d): Can delete children.
    - `READ` (r): Can get data and list children.
    - `WRITE` (w): Can set data.
    - `ADMIN` (a): Can set permissions.

Example: `digest:user:base64password:crwda`

## Multi-op (Transactions)

ZooKeeper supports "multi-ops," which allow you to group multiple commands into a single atomic unit. Either all commands succeed, or none do.

```bash
# Example pseudo-code for a multi-op
multi
create /node1 "data1"
set /node2 "data2"
delete /node3
commit
```

## Consistency and the "Read" Problem

As we learned, reads can be served by followers. However, because updates are propagated asynchronously, a follower might be slightly behind the leader.

### Sequential Consistency
ZooKeeper guarantees that updates from a single client are applied in order. However, different clients might see different values at the exact same moment if they are connected to different followers.

### The `sync` Operation
If you absolutely need the most recent data (Linearizable Read), you can call `sync` before a `read`. `sync` forces the follower to catch up with the leader before serving the next request.

## Four-Letter Words (Monitoring)

ZooKeeper responds to specific 4-letter commands over TCP for monitoring purposes:
- `conf`: Print details about serving configuration.
- `cons`: List all connections.
- `mntr`: Print a detailed list of variables (useful for Prometheus/Grafana).
- `ruok`: Are you okay? (Responds with `imok`).
- `stat`: Brief statistics.

Example: `echo stat | nc localhost 2181`

---
**Next Step**: Learn how to build distributed systems in [08 - Distributed Coordination Patterns](./08-distributed-coordination-patterns.md).
