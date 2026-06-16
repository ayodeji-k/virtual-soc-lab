# Virtual SOC Lab Architecture

This document describes the high-level architecture, components, and design decisions for the Splunk virtual SOC lab.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Component Descriptions](#component-descriptions)
3. [Data Flow](#data-flow)
4. [Deployment Models](#deployment-models)
5. [High Availability & Disaster Recovery](#high-availability--disaster-recovery)
6. [Security Architecture](#security-architecture)
7. [Scalability Considerations](#scalability-considerations)

---

## Architecture Overview

### High-Level Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SECURITY TEAM (Users)                              │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Web Browser / Splunk UI                          │   │
│  └────────────────────────┬────────────────────────────────────────────┘   │
└─────────────────────────┬─────────────────────────────────────────────────┘
                          │
                    (HTTPS:8000)
                          │
        ┌─────────────────▼────────────────────┐
        │     SEARCH HEAD CLUSTER               │
        │                                       │
        │  ┌────────────────────────────────┐  │
        │  │  SH1 (Primary)                 │  │
        │  │  - Dashboards                  │  │
        │  │  - Searches                    │  │
        │  │  - Alerts                      │  │
        │  │  - Reports                     │  │
        │  └────────────────────────────────┘  │
        │                                       │
        │  ┌────────────────────────────────┐  │
        │  │  SH2 (Replica)                 │  │
        │  └────────────────────────────────┘  │
        │                                       │
        │  ┌────────────────────────────────┐  │
        │  │  SH3 (Replica)                 │  │
        │  └────────────────────────────────┘  │
        │                                       │
        └────────────────┬─────────────────────┘
                         │
            (Splunk TCP:8089 / Replication)
                         │
        ┌────────────────┴────────────────┐
        │                                 │
    ┌───▼──────────────┐      ┌──────────▼───┐
    │ INDEXER CLUSTER  │      │ CLUSTER MGR  │
    │                  │      │              │
    │ ┌──────────────┐ │      │ Manages:     │
    │ │ Indexer 1    │ │      │ - Replication│
    │ │ (Peer)       │ │      │ - Failover   │
    │ │              │ │      │ - Balancing  │
    │ │ Data Bucket: │ │      └──────────────┘
    │ │ ~500 GB/day  │ │
    │ └──────────────┘ │
    │                  │
    │ ┌──────────────┐ │
    │ │ Indexer 2    │ │
    │ │ (Peer)       │ │
    │ │              │ │
    │ │ Data Bucket: │ │
    │ │ ~500 GB/day  │ │
    │ └──────────────┘ │
    │                  │
    │ ┌──────────────┐ │
    │ │ Indexer 3    │ │
    │ │ (Peer)       │ │
    │ │              │ │
    │ │ Data Bucket: │ │
    │ │ ~500 GB/day  │ │
    │ └──────────────┘ │
    │                  │
    └──────┬───────────┘
           │
    (Input:9998, TCP/UDP:514)
           │
        ┌──┴──────────────────────────────┐
        │                                 │
    ┌───▼─────────┐         ┌────────────▼──┐
    │ DEPLOYMENT  │         │  UNIVERSAL    │
    │ SERVER      │         │  FORWARDERS   │
    │             │         │               │
    │ Pushes:     │         │ ┌──────────┐  │
    │ - Configs   │         │ │ UF-Host1 │  │
    │ - Inputs    │         │ │ Windows  │  │
    │ - Apps      │         │ │ Events   │  │
    │             │         │ └──────────┘  │
    │             │         │               │
    │             │         │ ┌──────────┐  │
    │             │         │ │ UF-Host2 │  │
    │             │         │ │ Linux    │  │
    │             │         │ │ Syslog   │  │
    │             │         │ └──────────┘  │
    │             │         │               │
    │             │         │ ┌──────────┐  │
    │             │         │ │ UF-FW    │  │
    │             │         │ │ Firewall │  │
    │             │         │ │ Logs     │  │
    │             │         │ └──────────┘  │
    │             │         │               │
    │             │         │ ┌──────────┐  │
    │             │         │ │ UF-IDS   │  │
    │             │         │ │ IDS/IPS  │  │
    │             │         │ │ Alerts   │  │
    │             │         │ └──────────┘  │
    │             │         │               │
    │             │         │ ... (N more)  │
    │             │         │               │
    └─────────────┘         └───────────────┘
                                   │
                  (Data Sources: Endpoints, Network, Cloud)
```

### Key Architectural Principles

1. **Distributed Processing** — Data collection, parsing, and indexing separated
2. **High Availability** — No single point of failure
3. **Scalability** — Add indexers/forwarders as needed
4. **Security** — Isolated lab network, encrypted communications
5. **Observability** — All components monitored and logged
6. **Reproducibility** — Infrastructure as Code, version controlled

---

## Component Descriptions

### 1. Search Head Cluster (SHC)

**Purpose:** User-facing interface, performs searches, manages dashboards and alerts

**Characteristics:**
- Runs Splunk search-only instance
- Hosts dashboards, visualizations, and reports
- Manages knowledge objects (saved searches, lookups, macros)
- Handles user authentication and RBAC
- Connects to indexers to retrieve data

**Cluster Configuration:**
```
- 3 Search Heads in clustering mode (high availability)
- Search Head Cluster Manager to coordinate
- Load balancer (optional) to distribute UI traffic
- KV Store for shared lookups and configuration
```

**Resource Requirements:**
```
Per Search Head:
- vCPU: 4-8 cores
- RAM: 8-16 GB
- Storage: 100 GB (for knowledge objects, KV Store)
- Network: 1 Gbps minimum
```

**Monitoring Metrics:**
- Search execution time
- Number of concurrent searches
- KV Store replication lag
- Cluster replication status

### 2. Indexer Cluster

**Purpose:** Stores and manages indexed data, handles data ingestion and parsing

**Characteristics:**
- Receives data from forwarders
- Parses, indexes, and stores data
- Returns search results to search heads
- Replicates data across peers for redundancy
- Bucket management (hot → warm → cold → frozen)

**Data Pipeline:**
```
Raw Event → Parsing (props/transforms) → Indexing → Bucketing → Storage
```

**Cluster Configuration:**
```
- 3+ Indexer peers (redundancy factor = 3)
- Index Cluster Manager to coordinate replication
- Distributed bucket storage (RAID 6 recommended)
- Data tiering (hot/warm on fast SSD, cold on slower storage)
```

**Resource Requirements Per Indexer:**
```
- vCPU: 8-16 cores
- RAM: 16-32 GB
- Storage: 500 GB - 2 TB (depends on data volume)
- Network: 10 Gbps recommended (1 Gbps minimum)
- I/O: High-performance storage (SSD preferred)
```

**Bucket Lifecycle:**
```
Raw Data → Hot Bucket (writable)
          ↓ (max_size_MB reached or max_hot_buckets)
       Warm Bucket (read-only, indexed, searchable)
          ↓ (after retention period)
       Cold Bucket (archived, searchable)
          ↓ (after retention period)
       Frozen Bucket (permanent storage)
```

### 3. Universal Forwarders (UF)

**Purpose:** Lightweight agents that collect and forward logs to indexers

**Characteristics:**
- Minimal resource footprint (~50-100 MB RAM)
- Configured via inputs.conf
- Supports TCP, UDP, file inputs
- Can forward to single or multiple indexers
- No parsing on forwarder (done by indexer)

**Deployment:**
```
- One per endpoint (Windows, Linux, network devices)
- Installed on servers, workstations, VMs
- Configured to collect specific log types
- Receives configuration from Deployment Server
```

**Resource Requirements:**
```
Per Forwarder:
- vCPU: 0.5-1 core (minimal)
- RAM: 256-512 MB (minimal)
- Storage: 10-50 GB (for buffering and local logs)
- Network: Variable (depends on log volume)
```

### 4. Deployment Server

**Purpose:** Centralized configuration management for forwarders

**Characteristics:**
- Manages inputs.conf across all forwarders
- Distributes apps and configuration updates
- Serverclass.conf defines which configs go to which forwarders
- Reduces manual configuration effort

**Configuration Example:**
```ini
# serverclass.conf
[global]
whitelist.0 = *
blacklist.0 = _.*

[serverClass:WindowsServers]
whitelist.0 = win-*
restartSplunkWeb = false
stateOnClient = enabled

[serverClass:WindowsServers:app:TA-windows]
# Windows add-on config
```

**Resource Requirements:**
```
- vCPU: 2 cores
- RAM: 4 GB
- Storage: 50 GB (for apps and configurations)
```

### 5. Cluster Manager

**Purpose:** Manages indexer cluster replication and failover

**Characteristics:**
- Coordinates data replication across indexer peers
- Manages bucket replication
- Handles peer recovery and failover
- Does not store indexed data
- Critical for cluster health

**Configuration:**
```ini
# server.conf on Cluster Manager
[clustering]
mode = manager
pass4SymmKey = your_cluster_secret
replication_factor = 3
search_factor = 3
```

**Resource Requirements:**
```
- vCPU: 4 cores
- RAM: 8 GB
- Storage: 50-100 GB (for cluster metadata)
```

---

## Data Flow

### End-to-End Event Flow

```
1. EVENT GENERATION
   ├── Windows Event Log (Security, System, Application)
   ├── Syslog from Linux endpoints
   ├── Firewall logs (Syslog or API)
   ├── IDS/IPS alerts
   ├── Cloud logs (AWS CloudTrail, Azure Activity Logs)
   └── Application logs (Apache, nginx, databases)

2. COLLECTION
   └── Universal Forwarder reads from local logs/network
       ├── Monitors files (/var/log/auth.log, etc.)
       ├── Listens on network ports (514 UDP/TCP for Syslog)
       └── Polls APIs or pulls data

3. PARSING (Onboard Parsing at Indexer)
   ├── props.conf: Field extraction rules
   ├─��� transforms.conf: Field aliasing and transformations
   ├── Line breaking: How to split raw data into events
   ├── Timestamp recognition: Identify event time
   └── Source type: Determine data format rules

4. INDEXING (Indexer)
   ├── Index tokenization: Split data into terms
   ├── Build inverted index for fast searching
   ├── Store raw events in bucket files
   ├── Write metadata (tsidx) for quick searches
   └── Replicate buckets to peer indexers

5. STORAGE
   ├── Hot Bucket: Active writes, not yet indexed
   ├── Warm Bucket: Indexed, readable, no writes
   ├── Cold Bucket: Older data, slower storage
   ├── Frozen Bucket: Archive storage
   └── Bucketing: max_size_MB = 768 MB (default)

6. SEARCHING (Search Head)
   ├── User submits search query (SPL)
   ├── Splunk distributes to indexers
   ├── Indexers search their buckets
   ├── Results combined at search head
   ├── Post-processing and formatting
   └── Display in UI or dashboard

7. ALERTING
   ├── Alert rule evaluated on schedule or in real-time
   ├── If condition met: Action triggered
   ├── Actions: Email, Slack, PagerDuty, webhook
   ├── Alert metadata stored
   └── Investigation initiated by SOC team
```

### Data Retention & Lifecycle

```
Day 0        Hot Bucket (writing)
             ↓ (rollover after ~30 min or 768 MB)
Day 0        Warm Bucket (searchable, compressed)
             ↓ (after 7-30 days, depends on retention)
Day 7-30     Cold Bucket (searchable, archived)
             ↓ (after 90-365 days, depends on policy)
Day 365+     Frozen Bucket (permanent archive or deletion)
             ↓ (optional: move to Glacier, delete)
Day 365+     Deleted (based on retention policy)
```

---

## Deployment Models

### Model 1: Standalone (All-in-One)

**Use Case:** Learning, very small labs

```
┌──────────────────────────┐
│  Splunk All-in-One       │
│                          │
│  ├─ Search Head          │
│  ├─ Indexer              │
│  ├─ Forwarders (local)   │
│  └─ UI (localhost:8000)  │
│                          │
└──────────────────────────┘
```

**Pros:** Simple, quick to set up, low resource overhead
**Cons:** Not scalable, single point of failure, not realistic

---

### Model 2: Distributed (Recommended)

**Use Case:** Production-like SOC lab

```
┌────────────────────────────────────────────────────┐
│                Search Head Cluster                 │
│  (SH1, SH2, SH3 + SHC Manager)                     │
└────────────────────────────────────────────────────┘
         ↓
┌────────────────────────────────────────────────────┐
│              Indexer Cluster                       │
│  (IDX1, IDX2, IDX3 + Cluster Manager)             │
└────────────────────────────────────────────────────┘
         ↓
┌────────────────────────────────────────────────────┐
│         Universal Forwarders (10+)                │
│  ├─ Windows Endpoints                             │
│  ├─ Linux Servers                                 │
│  ├─ Network Devices (Firewalls, IDS)             │
│  ├─ Cloud APIs                                    │
│  └─ Applications                                  │
└────────────────────────────────────────────────────┘
```

**Pros:** Scalable, high availability, realistic
**Cons:** More complex, higher resource overhead, more management

---

### Model 3: Multi-Tenancy (Advanced)

**Use Case:** Multiple teams or departments

```
┌─────────────────────────────────────┐
│   Search Head (Shared UI)           │
│   RBAC: Role-based access control   │
└─────────────────────────────────────┘
         ↓
┌─────────────────────────────────────┐
│   Indexers (Shared)                 │
│   └─ Separate indexes per tenant    │
│       ├─ index=team_a               │
│       ├─ index=team_b               │
│       └─ index=team_c               │
└─────────────────────────────────────┘
```

---

## High Availability & Disaster Recovery

### High Availability Components

#### Search Head Clustering
```
Benefit: If SH1 goes down, SH2/SH3 continue operating
Replication Factor: 3
Recovery: Automatic peer recovery

Failure Scenario:
  - SH1 fails
  - SH2 elected captain
  - SH3 continues operating
  - Search Head Cluster Manager detects failure
  - After recovery: SH1 rejoins, data resyncs
```

#### Indexer Clustering
```
Benefit: If IDX1 fails, data still replicated on IDX2/IDX3
Replication Factor: 3
Search Factor: 2
Recovery: Automatic bucket rebalancing

Failure Scenario:
  - IDX1 fails (disk full or crash)
  - Cluster Manager detects offline peer
  - Rebalances buckets to other peers
  - After recovery: IDX1 rebuilds from scratch
```

### Disaster Recovery Strategy

#### Backup Plan
```
1. Splunk Configuration Backup
   - Located: $SPLUNK_HOME/etc/
   - Frequency: Daily via Ansible
   - Location: S3 (AWS) or Blob Storage (Azure)
   - Retention: 30 days

2. Indexes Backup
   - Bucket replication (primary strategy)
   - Optional: Tar/gzip cold buckets quarterly
   - Archive to Glacier for long-term retention

3. KV Store Backup
   - Automatic replication across SH cluster
   - Manual backup: $SPLUNK_HOME/bin/splunk backup kvstore
   - Frequency: Weekly
```

#### Recovery Procedures
```
Scenario 1: Indexer Failure
  - Time to Recover: 5-10 min (automatic)
  - Action: Replace failed indexer with new instance
  - Data Loss: None (replicated)

Scenario 2: Search Head Failure
  - Time to Recover: 2-5 min (failover automatic)
  - Action: Replace failed search head with new instance
  - Data Loss: None (replicated via KV Store)

Scenario 3: Cluster Manager Failure
  - Time to Recover: Immediate
  - Action: Promote standby Cluster Manager
  - Impact: Indexer cluster continues (no new recovery possible)
  - Data Loss: None

Scenario 4: Complete Cluster Failure
  - Recovery: Restore from S3 backups
  - Time to Recover: 1-2 hours
  - Data Loss: Up to 24 hours (if backups are daily)
```

---

## Security Architecture

### Network Segmentation

```
Internet
   ↓
┌─────────────────────────┐
│   Firewall              │
│   - Restrict to SSH/VPN │
└──────────┬──────────────┘
           ↓
┌─────────────────────────┐
│  DMZ (optional)         │
│  - Bastion Host         │
└──────────┬──────────────┘
           ↓
┌─────────────────────────────────────────────────┐
│        Lab Network (Isolated VPC/VNet)          │
│                                                  │
│  ┌─────────────────────────────────────────┐  │
│  │  Search Head (port 8000 - HTTPS only)   │  │
│  └─────────────────────────────────────────┘  │
│                                                  │
│  ┌─────────────────────────────────────────┐  │
│  │  Indexers (port 8089 - Encrypted)       │  │
│  └─────────────────────────────────────────┘  │
│                                                  │
│  ┌─────────────────────────────────────────┐  │
│  │  Forwarders (port 9998 - Encrypted)     │  │
│  └─────────────────────────────────────────┘  │
│                                                  │
│  ⛔ No internet outbound (except HTTP/HTTPS)   │
│  ⛔ No access from production network          │
│                                                  │
└─────────────────────────────────────────────────┘
```

### Encryption & Credentials

```
In Transit:
├─ Splunk UI (HTTPS): TLS 1.2+
├─ Splunk-to-Splunk: TLS 1.2+ with certificates
├─ API calls: HTTPS only
└─ Forwarder-to-Indexer: SSL/TLS with token auth

At Rest:
├─ Indexes: No encryption (data not sensitive)
├─ Configuration: File-level permissions (600 on inputs.conf)
├─ Credentials: Splunk Secret Storage (encrypted)
└─ Backups: Encrypted with S3 server-side encryption

Access Control:
├─ Authentication: LDAP/AD (optional), built-in users
├─ RBAC: Roles tied to responsibilities (Analyst, SOC Lead, Admin)
├─ MFA: Optional, via OAuth if using AD
└─ API Tokens: Short-lived, rotated regularly
```

---

## Scalability Considerations

### Scaling for Data Volume

```
Low Volume Lab (< 5 GB/day):
├─ 1 Search Head
├─ 1 Indexer
├─ 5-10 Forwarders
└─ Total vCPU: ~8, RAM: ~20 GB

Medium Volume (5-50 GB/day):
├─ 2 Search Heads (cluster)
├─ 3 Indexers (cluster)
├─ 15-30 Forwarders
└─ Total vCPU: ~40, RAM: ~100 GB

Large Volume (50-500 GB/day):
├─ 3+ Search Heads (cluster)
├─ 5+ Indexers (cluster)
├─ 50+ Forwarders
└─ Total vCPU: ~100+, RAM: ~250+ GB
```

### Horizontal Scaling Strategy

```
Add more indexers when:
├─ Indexing rate > 50% of capacity
├─ Search latency increases > 10 sec
├─ Indexer CPU > 70% sustained
└─ Indexer disk I/O bottlenecked

Add more search heads when:
├─ Concurrent searches > 20
├─ Search head CPU > 60% sustained
├─ UI response time > 5 seconds
└─ KV Store replication lag increases

Add more forwarders when:
├─ Existing forwarder CPU > 80%
├─ New data sources added
├─ Network saturation on existing forwarders
└─ Need to distribute collection load
```

### Vertical Scaling Limits

```
Search Head:
├─ CPU: Diminishing returns above 16 cores (license limits apply)
├─ Memory: 32 GB typically sufficient
└─ Storage: SSD recommended for KV Store performance

Indexer:
├─ CPU: Up to 24-32 cores beneficial (parallelizes indexing)
├─ Memory: 64 GB for very high volume labs
├─ Storage: Add NVMe SSDs, not just increase one disk
└─ Network: Upgrade from 1 Gbps to 10 Gbps if bottlenecked

Forwarder:
├─ CPU: Rarely scales beyond 4 cores (lightweight)
├─ Memory: 512 MB-1 GB typically sufficient
└─ Deploy additional forwarders on different hosts instead
```

---

## Reference Architectures

### Small Lab (AWS EC2)
```
Environment: AWS (m5.2xlarge instances)
├─ 1× m5.2xlarge (Search Head) — 8 vCPU, 32 GB RAM, 500 GB SSD
├─ 1× m5.2xlarge (Indexer) — 8 vCPU, 32 GB RAM, 1 TB SSD
├─ 1× t3.medium (Deployment Server) — 2 vCPU, 4 GB RAM, 100 GB
└─ 1× t3.medium (Test Endpoint) — 2 vCPU, 4 GB RAM, 50 GB

Monthly Cost (24/7): ~$500
Monthly Cost (8 hrs/day): ~$150
```

### Medium Lab (AWS EC2)
```
Environment: AWS (distributed cluster)
├─ 3× m5.2xlarge (Search Head Cluster) — 8 vCPU, 32 GB RAM each
├─ 3× m5.4xlarge (Indexer Cluster) — 16 vCPU, 64 GB RAM, 2 TB SSD each
├─ 1× t3.large (Cluster Managers) — 2 vCPU, 8 GB RAM
├─ 1× t3.large (Deployment Server) — 2 vCPU, 8 GB RAM
└─ 5× t3.medium (Test Endpoints) — 2 vCPU, 4 GB RAM each

Monthly Cost (24/7): ~$2,500
Monthly Cost (8 hrs/day): ~$750
```

### Large Lab (AWS Multi-AZ)
```
Environment: AWS (multi-AZ high availability)
├─ 3× m5.4xlarge (Search Head Cluster) — 16 vCPU, 64 GB RAM each
├─ 5× m5.4xlarge (Indexer Cluster) — 16 vCPU, 64 GB RAM, 3 TB SSD each
├─ 1× t3.large (Cluster Managers) — 2 vCPU, 8 GB RAM
├─ 1× t3.large (Deployment Server) — 2 vCPU, 8 GB RAM
├─ 1× Network Load Balancer (NLB) for search heads
└─ 20× t3.medium (Test Endpoints) — 2 vCPU, 4 GB RAM each

Monthly Cost (24/7): ~$8,000
Monthly Cost (8 hrs/day): ~$2,400
```

---

## Architecture Decision Matrix

| Decision | Rationale |
|---|---|
| **Distributed Architecture** | Mirrors production SOC, allows scaling, high availability |
| **3-node Clusters** | Minimum for redundancy; 5+ for larger deployments |
| **Indexer Replication Factor 3** | Tolerates 1 indexer failure without data loss |
| **Search Factor 2** | Allows 1 failed indexer without search impact |
| **Cloud Deployment** | Easier scaling, no hardware capex, flexible scheduling |
| **Docker for Forwarders** | Rapid deployment, resource efficiency |
| **Terraform IaC** | Version control, reproducibility, CI/CD integration |
| **Separate Lab VPC** | Complete isolation from production |
| **Multi-AZ (Optional)** | High availability across availability zones |

---

## Diagram: Complete Lab Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                        USERS (SOC Team)                         │
└────────────────────────────────────┬────────────────────────────┘
                                     │
                             (HTTPS:8000 + VPN)
                                     │
        ┌────────────────────────────▼────────────────────────────┐
        │           Search Head Cluster (High Availability)       │
        │                                                          │
        │  SH Cluster Manager  SH1 (Primary)  SH2  SH3 (Replicas)│
        │        │                                                │
        │        └─ KV Store Replication ─────────────────┐      │
        │                                                 │      ���
        └────────────────────────┬──────────────────────┬┘───────┘
                                 │                      │
                     ┌───────────▼──────────────────────▼────────┐
                     │    Indexer Cluster (Distributed)         │
                     │                                           │
                     │ Cluster Mgr  IDX1  IDX2  IDX3 (Peers)    │
                     │    │          │      │      │            │
                     │    └─ Bucket Replication (3x) ──────┐    │
                     │                                    │    │
                     └────────────────┬───────────────────┼────┘
                                      │                   │
                     ┌────────────────▼──────────────────▼────┐
                     │  Deployment Server (Config Mgmt)      │
                     │  - serverclass.conf                    │
                     │  - Deploys apps & configs to UFs       │
                     └────────────────┬─────────────────────┘
                                      │
        ┌─────────────────────────────▼──────────────────────────┐
        │      Universal Forwarders (Distributed Collectors)    │
        │                                                        │
        │  ┌───────┐   ┌────────┐   ┌────────┐   ┌─────────┐  │
        │  │ UF-W1 │   │ UF-L1  │   │ UF-FW  │   │ UF-IDS  │  │
        │  │Windows│   │ Linux  │   │Firewall│   │IDS/IPS  │  │
        │  └───┬───┘   └────┬───┘   └────┬───┘   └────┬────┘  │
        │      │             │            │            │       │
        │  ┌───▼───┐   ┌────▼───┐   ┌────▼───┐   ┌───▼────┐  │
        │  │ Event │   │ Syslog │   │  Logs  │   │ Alerts │  │
        │  │  Logs │   │  Logs  │   │(CEF)   │   │(JSON)  │  │
        │  └───────┘   └────────┘   └────────┘   └────────┘  │
        │                                                        │
        └────────────────────────────────────────────────────────┘
```

---

## Next Steps

1. Choose your deployment model (standalone, distributed, or multi-tenancy)
2. Size your infrastructure based on data volume
3. Review BEST_PRACTICES.md for detailed guidance
4. Use Terraform templates in infrastructure/terraform/ to deploy
5. Configure data sources using docs/data-sources.md
6. Build detection content using docs/use-cases.md

---

**Last Updated:** June 2026
