# ZooKeeper: Access Control Lists (ACLs)

## What is an ACL?

An **Access Control List** defines who can do what with znodes.

```
Each Znode has:
├─ Creator (who made it)
├─ Permissions (read, write, admin, create, delete)
└─ Principals (who gets which permissions)
```

## ACL Components

### 1. Scheme (Authentication Method)

```
Available Schemes:

├─ OPEN
│  └─ No authentication
│     (Anyone can do anything)
│
├─ WORLD
│  └─ Anonymous world
│     (Equivalent to OPEN)
│
├─ DIGEST
│  └─ Username:Password
│     (Format: username:password)
│
├─ IP
│  └─ IP address based
│     (Format: IP or IP/subnet)
│
└─ SASL
   └─ Kerberos, LDAP
      (Enterprise authentication)
```

### 2. ID (Authentication Credential)

```
Scheme:ID pairs:

WORLD:anyone           (no credentials)
DIGEST:user:pass_hash  (hashed password)
IP:192.168.1.100       (IP address)
IP:192.168.1.0/24      (IP range)
SASL:user@REALM        (Kerberos principal)
```

### 3. Permissions

```
Permission Bits:

CREATE  (1) ├─ Create child znodes
READ    (2) ├─ Read data
WRITE   (4) ├─ Modify data
DELETE  (8) ├─ Delete znode
ADMIN  (16) └─ Change permissions

Combined: Add binary values
├─ Read + Write = 2 + 4 = 6
├─ All = 1+2+4+8+16 = 31
└─ Read only = 2
```

## ACL Examples

### Example 1: Open ACL (Permissive)

```bash
# Anyone can do anything
create /public-data "info"
# Default ACL (if not specified)

# Anyone can read
get /public-data

# Anyone can modify
set /public-data "new-info"

# Anyone can delete
delete /public-data
```

**In Code (Java):**
```java
import org.apache.zookeeper.ZooDefs;

List<ACL> acl = ZooDefs.Ids.OPEN_ACL_UNSAFE;
// Means: world:anyone with all permissions
// UNSAFE for production!

zk.create("/public", data, acl, CreateMode.PERSISTENT);
```

### Example 2: Read-Only for Others

```bash
# Creator has full access
# Others can only read

zkCli> addauth digest user:password
zkCli> create /config "database_config"
zkCli> setAcl /config "digest:user:8Qv0...=:rw,world:anyone:r"

# Now:
# Creator/user → can read, write
# Others → can only read
```

**In Code (Java):**
```java
import org.apache.zookeeper.data.ACL;
import org.apache.zookeeper.data.Id;
import org.apache.zookeeper.ZooDefs.Perms;

List<ACL> acl = new ArrayList<>();

// Owner: full permissions
acl.add(new ACL(
    Perms.ALL,  // All = CREATE|READ|WRITE|DELETE|ADMIN
    new Id("digest", "user:digest_password")
));

// World: read only
acl.add(new ACL(
    Perms.READ,
    new Id("world", "anyone")
));

zk.create("/config", data, acl, CreateMode.PERSISTENT);
```

### Example 3: IP-Based Access

```bash
# Only servers on 192.168.1.0/24 can access
zk.setAcl("/internal-config", 
    [new ACL(Perms.ALL, new Id("ip", "192.168.1.0/24"))]);

# From 192.168.1.100: ✓ Access granted
zk.getData("/internal-config", null, null);

# From 10.0.0.50: ✗ Access denied
# KeeperException.NoAuthException
```

## Working with ACLs in CLI

### Authenticate

```bash
zkCli> addauth digest username:password
# Now authenticated as 'username'

# Can also use digest command with hashed password
zkCli> addauth digest user:ZOo3yDPvEqqubd9...==
```

### Create with Specific ACL

```bash
# Create with digest authentication
zkCli> create /secure "secret-data" "digest:user:hash:createdByUser:rwa"
```

### Get ACL

```bash
zkCli> getAcl /secure
'digest,'user:hash':'cdrwa
'world,'anyone':'
```

### Set ACL

```bash
# Add authentication first
zkCli> addauth digest user:password

# Change ACL
zkCli> setAcl /secure "digest:user:hash:cdrwa"
# Now only that user can access
```

## Authentication Flow

### Digest Authentication Example

```
Client A (username: user1, password: pass1)
                 │
                 ├─→ addauth digest user1:pass1
                 │   (calculate hash of password)
                 │
                 ├─→ Send: (user1, hash)
                 │
Server validates:
                 ├─→ Is ACL matched?
                 │   (Does ACL contain digest:user1:hash?)
                 │
                 ├─→ YES: Allow operation → can read/write
                 │
                 ├─→ NO: Deny operation → KeeperException

Client B (no auth)
                 │
                 ├─→ Try to create /secure "data"
                 │   (no addauth called)
                 │
Server checks:
                 ├─→ Can WORLD access?
                 │   (Does ACL contain world:anyone?)
                 │
                 ├─→ YES: Allowed if WORLD has permission
                 ├─→ NO: KeeperException.NoAuthException
```

## ACL Inheritance

### Does ACL inherit to children?

```
NO! ACLs are NOT inherited!

Parent /secure (ACL: digest:user:rwa)
  │
  ├─ Child /secure/db (ACL: different or not set!)
  │
  └─ Child /secure/app (ACL: different or not set!)

Each znode has INDEPENDENT ACL
Must set ACL on children explicitly
```

### Example: Secure Parent, Open Child

```
Parent /secret (ACL: digest:user:all)
  │
  ├─ Child /secret/public (ACL: world:anyone:read)
     │
     └─ Anyone can read /secret/public
     └─ But can't read /secret (parent is secure!)
```

## Advanced: ACL Parsing

### Permission Notation

```bash
# Character format
c = CREATE
r = READ
w = WRITE
d = DELETE
a = ADMIN (_all_ implies all permissions)

# Short: rwa = READ, WRITE, ADMIN
# Full: crwda = all permissions
```

### Real Examples

```bash
# Read-only access
setAcl /data "digest:user:hash:r"

# Read and Write
setAcl /data "digest:user:hash:rw"

# All permissions
setAcl /data "digest:user:hash:a"
# OR shorter: "digest:user:hash:crwda"

# Multiple ACL entries (multiple users)
setAcl /data 
  "digest:user1:hash1:rwa,digest:user2:hash2:r,world:anyone:r"
```

## Common ACL Patterns

### Pattern 1: Private (Owner Only)

```java
List<ACL> acl = new ArrayList<>();
acl.add(new ACL(Perms.ALL,
    new Id("digest", "owner:password_hash")));

zk.create("/private", data, acl, CreateMode.PERSISTENT);
// Only owner can do anything
```

### Pattern 2: Read-Only Public

```java
List<ACL> acl = new ArrayList<>();
// Owner can do anything
acl.add(new ACL(Perms.ALL,
    new Id("digest", "owner:password_hash")));
// World can only read
acl.add(new ACL(Perms.READ,
    new Id("world", "anyone")));

zk.create("/config", data, acl, CreateMode.PERSISTENT);
```

### Pattern 3: Team Access

```java
List<ACL> acl = new ArrayList<>();
// Team members have full access
acl.add(new ACL(Perms.ALL,
    new Id("digest", "team:team_hash")));
// Admin has all permissions
acl.add(new ACL(Perms.ADMIN,
    new Id("digest", "admin:admin_hash")));
// Others can read
acl.add(new ACL(Perms.READ,
    new Id("world", "anyone")));

zk.create("/team-config", data, acl, CreateMode.PERSISTENT);
```

### Pattern 4: Network Restricted

```java
// Only internal network access
List<ACL> acl = new ArrayList<>();
acl.add(new ACL(Perms.ALL,
    new Id("ip", "192.168.1.0/24")));
acl.add(new ACL(Perms.READ,
    new Id("ip", "10.0.0.0/8")));

zk.create("/internal", data, acl, CreateMode.PERSISTENT);
```

## ACL Errors & Troubleshooting

### Common Errors

```
Error: KeeperException.AuthFailedException
Cause: Authentication failed
Fix: Check username/password, re-authenticate

Error: KeeperException.NoAuthException
Cause: No matching ACL for operation
Fix: Authenticate or ask owner to grant permission

Error: KeeperException.InvalidACLException
Cause: Invalid ACL format
Fix: Check ACL syntax
```

### Debug ACL Issues

```bash
# Check current auth status
zkCli> stat /

# Check znode ACL
zkCli> getAcl /my-znode

# Authenticate and retry
zkCli> addauth digest user:password
zkCli> get /my-znode
```

## ACL Best Practices

```
DO:
✓ Use DIGEST for production
✓ Set ACLs when creating sensitive data
✓ Use meaningful user/group names
✓ Audit ACL changes
✓ Test ACL rules before deployment
✓ Use IP ACLs for internal services

DON'T:
✗ Leave sensitive data as OPEN_ACL_UNSAFE
✗ Share credentials widely
✗ Assume ACL inheritance
✗ Use world:anyone for sensitive data
✗ Forget to authenticate in code
✗ Mix admin and non-admin permissions carelessly
```

## Summary

| Scheme | Format | Use Case |
|--------|--------|----------|
| **WORLD** | `world:anyone` | Testing |
| **IP** | `ip:192.168.1.100` | Internal services |
| **DIGEST** | `digest:user:hash` | Production auth |
| **SASL** | `sasl:user@REALM` | Enterprise |

## Next Steps

1. Learn Recipes (distributed locks, elections)
2. Understand consistency guarantees
3. Explore production deployment
