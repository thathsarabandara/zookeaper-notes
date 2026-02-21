# ZooKeeper: Production Deployment Guide

## Pre-Deployment Checklist

### Infrastructure

```
✓ Hardware:
  ├─ 3+ servers (5 recommended)
  ├─ 4GB+ RAM per server
  ├─ 20GB+ SSD storage
  ├─ Network latency <10ms
  └─ Dedicated network interface

✓ Software:
  ├─ Java 8+ (11+ for latest)
  ├─ Linux (CentOS, Ubuntu, Debian)
  ├─ NTP for clock sync
  └─ SSH access configured

✓ Monitoring:
  ├─ Prometheus/Grafana
  ├─ Log aggregation (ELK, Splunk)
  ├─ Alerting configured
  └─ Backup strategy
```

## Installation for Production

### Step 1: Operating System Setup

```bash
# Create dedicated zookeeper user
useradd -m -s /bin/bash zookeeper

# Create directories
mkdir -p /var/lib/zookeeper
mkdir -p /var/log/zookeeper
mkdir -p /var/lib/zookeeper/data
chown -R zookeeper:zookeeper /var/lib/zookeeper
chown -R zookeeper:zookeeper /var/log/zookeeper

# Set permissions
chmod 755 /var/lib/zookeeper
chmod 755 /var/log/zookeeper
```

### Step 2: Install ZooKeeper

```bash
# Download specific version (not SNAPSHOT)
wget https://archive.apache.org/dist/zookeeper/zookeeper-3.8.1/apache-zookeeper-3.8.1-bin.tar.gz

# Extract
tar -xzf apache-zookeeper-3.8.1-bin.tar.gz

# Move to /opt
mv apache-zookeeper-3.8.1-bin /opt/zookeeper
chown -R zookeeper:zookeeper /opt/zookeeper
```

### Step 3: Configure zoo.cfg

```properties
# /opt/zookeeper/conf/zoo.cfg
# Production configuration

# Server timing
tickTime=2000
initLimit=10
syncLimit=5

# Storage
dataDir=/var/lib/zookeeper/data

# Client port
clientPort=2181
secureClientPort=2281

# Server list (5 servers, 3 data centers)
server.1=zk1.prod.internal:2888:3888
server.2=zk2.prod.internal:2888:3888
server.3=zk3.prod.internal:2888:3888
server.4=zk4.prod.internal:2888:3888
server.5=zk5.prod.internal:2888:3888

# Performance tuning
globalOutstandingLimit=2000
snapCount=100000
autopurge.snapRetainCount=5
autopurge.purgeInterval=1

# Security
serverCnxnSocket=org.apache.zookeeper.server.NettyServerCnxnSocket
ssl.keyStore.location=/opt/zookeeper/keystore.jks
ssl.keyStore.password=changeit
ssl.trustStore.location=/opt/zookeeper/truststore.jks
ssl.trustStore.password=changeit

# Logging
4lw.commands.whitelist=stat,ruok,conf,isro,mntr
```

### Step 4: Create Server Identity

```bash
# On each server, set unique ID
# zk1:
echo "1" > /var/lib/zookeeper/data/myid

# zk2:
echo "2" > /var/lib/zookeeper/data/myid

# etc...
```

### Step 5: SystemD Service

**Create /etc/systemd/system/zookeeper.service:**

```ini
[Unit]
Description=ZooKeeper
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=zookeeper
Group=zookeeper
EnvironmentFile=-/opt/zookeeper/conf/zk_env.sh
ExecStart=/opt/zookeeper/bin/zkServer.sh start-foreground /opt/zookeeper/conf/zoo.cfg
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=10
SuccessExitStatus=130 143

[Install]
WantedBy=multi-user.target
```

**Create /opt/zookeeper/conf/zk_env.sh:**

```bash
#!/bin/bash
export SERVER_JVMFLAGS="
  -Xms4G
  -Xmx4G
  -XX:+UseG1GC
  -XX:MaxGCPauseMillis=50
  -XX:+ParallelRefProcEnabled
  -XX:+UnlockDiagnosticVMOptions
  -XX:G1SummarizeRSetStatsPeriod=1
  -XX:+PrintGCDetails
  -XX:+PrintGCDateStamps
  -Xloggc:/var/log/zookeeper/gc.log
  -Djava.net.preferIPv4Stack=true"
```

### Step 6: Start Service

```bash
# Enable and start
systemctl daemon-reload
systemctl enable zookeeper
systemctl start zookeeper

# Verify running
systemctl status zookeeper

# Check logs
journalctl -u zookeeper -f
```

## Configuration for Production

### Security Configuration

```properties
# zoo.cfg - Secure client port
secureClientPort=2281
ssl.keyStore.location=/opt/zookeeper/keystore.jks
ssl.keyStore.password=${JKS_PASSWORD}
ssl.trustStore.location=/opt/zookeeper/truststore.jks
ssl.trustStore.password=${JKS_PASSWORD}

# Client-Server encryption
serverCnxnSocket=org.apache.zookeeper.server.NettyServerCnxnSocket
portUnification=false

# Limit dangerous commands
4lw.commands.whitelist=stat,ruok,conf,isro,mntr
```

### Firewall Rules

```bash
# 2181: Client port (allow application servers)
iptables -A INPUT -s 10.0.0.0/8 -p tcp --dport 2181 -j ACCEPT

# 2888: Server-to-server (allow other ZK servers)
iptables -A INPUT -s 10.0.1.0/24 -p tcp --dport 2888 -j ACCEPT

# 3888: Leader election (allow other ZK servers)
iptables -A INPUT -s 10.0.1.0/24 -p tcp --dport 3888 -j ACCEPT

# 2281: Secure client port
iptables -A INPUT -s 10.0.0.0/8 -p tcp --dport 2281 -j ACCEPT

# SSH for management
iptables -A INPUT -s ADMIN_IP -p tcp --dport 22 -j ACCEPT
```

## Backup & Recovery

### Backup Strategy

```bash
#!/bin/bash
# Daily backup script

BACKUP_DIR="/backup/zookeeper"
ZDATA_DIR="/var/lib/zookeeper/data"

# Create snapshot
mkdir -p "$BACKUP_DIR/$(date +%Y%m%d)"

# Backup data and snapshots
cp -r $ZDATA_DIR/version-2 "$BACKUP_DIR/$(date +%Y%m%d)/"
cp /opt/zookeeper/conf/zoo.cfg "$BACKUP_DIR/$(date +%Y%m%d)/"

# Compress
tar -czf "$BACKUP_DIR/$(date +%Y%m%d).tar.gz" "$BACKUP_DIR/$(date +%Y%m%d)"
rm -rf "$BACKUP_DIR/$(date +%Y%m%d)"

# Upload to S3
aws s3 cp "$BACKUP_DIR/$(date +%Y%m%d).tar.gz" s3://backup-bucket/zookeeper/

# Keep 30 days locally, 90 days on S3
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +30 -delete
```

### Disaster Recovery

```bash
#!/bin/bash
# Restore from backup

BACKUP_FILE="/backup/zookeeper/20240220.tar.gz"
ZDATA_DIR="/var/lib/zookeeper/data"

# Stop ZooKeeper
systemctl stop zookeeper

# Extract backup
cd /
tar -xzf "$BACKUP_FILE"

# Restore permissions
chown -R zookeeper:zookeeper "$ZDATA_DIR"

# Clear transaction logs (let it rebuild)
rm -f "$ZDATA_DIR/version-2/log.*"

# Start ZooKeeper
systemctl start zookeeper

# Verify
systemctl status zookeeper
```

## Monitoring & Alerts

### Prometheus Metrics

**Add to /opt/zookeeper/conf/zoo.cfg:**

```properties
metricsProvider.className=org.apache.zookeeper.metrics.prometheus.PrometheusMetricsProvider
metricsProvider.httpPort=7070
```

### Prometheus Scrape Config

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'zookeeper'
    static_configs:
      - targets: 
          - 'zk1.prod.internal:7070'
          - 'zk2.prod.internal:7070'
          - 'zk3.prod.internal:7070'
          - 'zk4.prod.internal:7070'
          - 'zk5.prod.internal:7070'
        labels:
          role: 'zookeeper'
```

### Critical Alerts

```yaml
# alerts.yml
groups:
  - name: zookeeper
    rules:
      - alert: ZKServerDown
        expr: up{job="zookeeper"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "ZooKeeper server {{ $labels.instance }} is down"

      - alert: ZKNoQuorum
        expr: zk_server_quorum_size < (count(up{job="zookeeper"}) / 2 + 1)
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "ZooKeeper quorum lost"

      - alert: ZKHighLatency
        expr: zk_server_latency_p99_ms > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "ZooKeeper latency high"

      - alert: ZKDiskSpace
        expr: node_filesystem_avail_bytes{mountpoint="/var/lib/zookeeper"} / 
              node_filesystem_size_bytes{mountpoint="/var/lib/zookeeper"} < 0.1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "ZooKeeper disk space < 10%"
```

## Troubleshooting

### Check Cluster Status

```bash
# Health check script
for server in zk1 zk2 zk3 zk4 zk5; do
    echo "=== $server ==="
    echo "ruok" | nc $server 2181
    echo "stat" | nc $server 2181 | head -5
done
```

### Common Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| **No quorum** | All write failures | Check network, restart servers |
| **Slow writes** | Latency >100ms | Check disk I/O, GC logs |
| **Memory leak** | Heap keeps growing | Enable metrics, profile |
| **Stale reads** | Old data returned | Add sync() before read |
| **High CPU** | CPU usage 100% | Check watch count, reduce |
| **Disk full** | No space errors | Clean old logs/snapshots |

## Maintenance

### Regular Tasks

```
Daily:
├─ Check alerts (all green?)
├─ Monitor disk usage
└─ Verify backups

Weekly:
├─ Review logs for errors
├─ Check memory/GC trends
└─ Validate cluster health

Monthly:
├─ Test disaster recovery
├─ Update OS patches
└─ Clean old snapshots
```

### Routine Updates

```bash
# Rolling update procedure

for server in zk2 zk3 zk4 zk5; do
    # 1. Stop server
    ssh $server "systemctl stop zookeeper"
    
    # 2. Wait for cluster to stabilize
    sleep 10
    
    # 3. Update (backup, upgrade, etc)
    ssh $server "systemctl start zookeeper"
    
    # 4. Verify rejoined
    sleep 30
done

# Finally update leader
ssh zk1 "systemctl stop zookeeper"
sleep 10
ssh zk1 "systemctl start zookeeper"
sleep 30

# Verify all healthy
./check_cluster.sh
```

## High Availability Architecture

```
                    ┌─────────────────────┐
                    │   Application       │
                    │   Load Balancer     │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
     ┌──────────┐         ┌──────────┐        ┌──────────┐
     │    zk1   │         │    zk2   │        │    zk3   │
     │ (Leader) │         │ (Follower)        │(Follower)│
     └──────────┘         └──────────┘        └──────────┘
          │                    │                    │
          └────────────────────┼────────────────────┘
                    (Quorum: 2/3)
                    
          ┌────────────────────┼────────────────────┐
          │                    │                    │
     ┌──────────┐         ┌──────────┐        ┌──────────┐
     │  Backup  │         │   Logs   │        │ Snapshot │
     │ Storage  │         │ Storage  │        │ Storage  │
     └──────────┘         └──────────┘        └──────────┘
```

## Production Validation Checklist

```
Before deployment:
├─ ✓ 5-node minimum setup
├─ ✓ 3 data centers (if possible)
├─ ✓ Monitoring/alerting enabled
├─ ✓ Backup tested
├─ ✓ Failover tested
├─ ✓ Security configured
├─ ✓ Firewall rules set
├─ ✓ Load tested
├─ ✓ Documentation complete
└─ ✓ Runbooks prepared

Post-deployment (week 1):
├─ ✓ Monitor metrics continuously
├─ ✓ Verify replication latency
├─ ✓ Test failover
├─ ✓ Validate backup/recovery
├─ ✓ Check for errors in logs
└─ ✓ Adjust alerting thresholds

Post-deployment (month 1):
├─ ✓ One server failure test
├─ ✓ Network partition test
├─ ✓ Load test at peak
└─ ✓ Disaster recovery drill
```

## Summary

Key production requirements:

| Aspect | Requirement |
|--------|-------------|
| **Servers** | 5 minimum, 3+ data centers |
| **Hardware** | 4GB+ RAM, SSD storage |
| **Monitoring** | Prometheus/Grafana |
| **Backup** | Daily, 90-day retention |
| **Security** | TLS, ACLs, Firewalls |
| **Maintenance** | Rolling updates, runbooks |
| **Availability** | 99.9%+ uptime target |

## Next Steps & Resources

1. **Read ZooKeeper Admin Guide**
   - Apache documentation
   
2. **Join Community**
   - Mailing lists
   - GitHub discussions
   
3. **Real-world Training**
   - Run load tests
   - Practice failover scenarios
   - Learn from incidents

Good luck with your ZooKeeper deployment! Keep learning, monitor carefully, and plan for failures.
