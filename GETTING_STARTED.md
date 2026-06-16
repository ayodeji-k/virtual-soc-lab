# Getting Started with Virtual SOC Lab

This guide will help you quickly deploy and configure your Splunk virtual SOC lab. Choose the deployment method that best suits your needs.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Option 1: Docker Deployment (Local)](#option-1-docker-deployment-local)
3. [Option 2: AWS Deployment (Cloud)](#option-2-aws-deployment-cloud)
4. [Option 3: Azure Deployment](#option-3-azure-deployment)
5. [Post-Deployment Configuration](#post-deployment-configuration)
6. [Verification & Testing](#verification--testing)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### General Requirements

- **Git** — For cloning the repository
  ```bash
  git --version  # Should be 2.25+
  ```

- **Basic Linux/Command-line Knowledge** — SSH, bash scripting
- **Understanding of Splunk Basics** — SIEM concepts, log analysis
- **Network Access** — Ports 8000, 8089, 9998 (configurable)

### For Each Deployment Method

#### Docker Prerequisites
- **Docker** (20.10+)
  ```bash
  docker --version
  docker run hello-world
  ```

- **Docker Compose** (1.29+)
  ```bash
  docker-compose --version
  ```

- **System Requirements:**
  - RAM: 8-16 GB minimum (for Docker containers)
  - Disk: 50 GB free space
  - CPU: 4+ cores recommended
  - OS: Linux, macOS, or Windows (WSL2)

#### AWS Prerequisites
- **AWS Account** with billing enabled
- **AWS CLI** (2.0+)
  ```bash
  aws --version
  aws configure  # Set credentials
  ```

- **Terraform** (1.0+)
  ```bash
  terraform --version
  ```

- **IAM Permissions:** EC2, VPC, Security Groups, S3 (for state)

#### Azure Prerequisites
- **Azure Account** with active subscription
- **Azure CLI** (2.20+)
  ```bash
  az --version
  az login
  ```

- **Terraform** (1.0+)
- **Permissions:** Virtual Machines, VNets, Storage Accounts

---

## Option 1: Docker Deployment (Local)

### Step 1: Clone the Repository

```bash
git clone https://github.com/ayodeji-k/virtual-soc-lab.git
cd virtual-soc-lab
```

### Step 2: Review Docker Compose Configuration

```bash
cat infrastructure/docker/docker-compose.yml
```

**Key Components:**
- Splunk Enterprise (Search Head + Indexer in one container)
- Universal Forwarders (simulated log collection)
- Network bridge for inter-container communication

### Step 3: Configure Environment

Create a `.env` file in the `infrastructure/docker/` directory:

```bash
cat > infrastructure/docker/.env << EOF
# Splunk Configuration
SPLUNK_PASSWORD=MySecurePassword123!
SPLUNK_START_ARGS=--accept-license
SPLUNK_HOME=/opt/splunk

# Image Configuration
SPLUNK_IMAGE_TAG=9.0.0

# Port Mappings
SPLUNK_UI_PORT=8000
SPLUNK_INPUT_PORT=9998
SYSLOG_PORT=514

# Data Volume (GB)
DATA_VOLUME_SIZE=100
EOF
```

### Step 4: Start Docker Containers

```bash
cd infrastructure/docker

# Start all services in the background
docker-compose up -d

# Monitor startup progress
docker-compose logs -f splunk

# Check status
docker-compose ps
```

Expected output:
```
NAME                COMMAND             STATUS                PORTS
splunk              "start"             Up 2 minutes          0.0.0.0:8000->8000/tcp, 0.0.0.0:9998->9998/tcp
splunk-forwarder1   "start"             Up 2 minutes          
splunk-forwarder2   "start"             Up 2 minutes          
```

### Step 5: Access Splunk UI

1. Open browser: `https://localhost:8000`
2. Accept SSL warning (self-signed cert)
3. Login with credentials:
   - **Username:** admin
   - **Password:** MySecurePassword123! (from .env)

### Step 6: Generate Test Data

```bash
# Connect to Splunk container
docker-compose exec splunk bash

# Generate sample Windows event logs
cd /opt/splunk/etc/apps/SplunkUniversalForwarder/samples/

# Create test events
cat > /tmp/test_events.log << 'EOF'
{
  "EventID": 4625,
  "ComputerName": "WORKSTATION01",
  "TimeCreated": "2026-06-16T10:30:00Z",
  "User": "DOMAIN\\attacker",
  "LogonType": 3,
  "FailureReason": "Invalid password"
}
{
  "EventID": 4688,
  "ComputerName": "WORKSTATION01",
  "TimeCreated": "2026-06-16T10:31:00Z",
  "Image": "C:\\Windows\\System32\\cmd.exe",
  "ParentImage": "C:\\Users\\user\\suspicious.exe"
}
EOF

# Forward test data to Splunk
cat /tmp/test_events.log | nc localhost 9998
```

### Step 7: Verify Data Ingestion

In Splunk UI:
1. Click **Search & Reporting**
2. Run search:
   ```spl
   index=main
   | stats count by sourcetype
   ```

Expected results showing ingested events.

---

## Option 2: AWS Deployment (Cloud)

### Step 1: Install Prerequisites

```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Install Terraform
wget https://releases.hashicorp.com/terraform/1.4.0/terraform_1.4.0_linux_amd64.zip
unzip terraform_1.4.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify installations
aws --version
terraform --version
```

### Step 2: Configure AWS Credentials

```bash
# Option A: Using AWS credentials file
mkdir -p ~/.aws
cat > ~/.aws/credentials << EOF
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
EOF

cat > ~/.aws/config << EOF
[default]
region = us-east-1
output = json
EOF

# Option B: Using environment variables
export AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=YOUR_SECRET_KEY
export AWS_DEFAULT_REGION=us-east-1

# Verify connection
aws sts get-caller-identity
```

### Step 3: Review Terraform Configuration

```bash
cd infrastructure/terraform/aws

# View main configuration
cat main.tf

# View variables
cat variables.tf

# View outputs
cat outputs.tf
```

### Step 4: Customize Terraform Variables

Create `terraform.tfvars`:

```hcl
# terraform.tfvars

# Environment
environment = "lab"
region      = "us-east-1"
project_name = "virtual-soc-lab"

# Instance Configuration
search_head_instance_type = "m5.2xlarge"  # 8 vCPU, 32 GB RAM
indexer_instance_type     = "m5.2xlarge"  # 8 vCPU, 32 GB RAM
forwarder_instance_type   = "t3.medium"   # 2 vCPU, 4 GB RAM
forwarder_count           = 3

# Storage
indexer_volume_size = 500  # GB

# Networking
vpc_cidr = "10.0.0.0/16"
allow_ssh_from = "0.0.0.0/0"  # Restrict in production!

# Splunk Configuration
splunk_password = "MySecurePassword123!"
splunk_version  = "9.0.0"

# Tagging
tags = {
  Environment = "lab"
  Project     = "soc-training"
  ManagedBy   = "terraform"
  CostCenter  = "engineering"
}
```

### Step 5: Initialize Terraform

```bash
cd infrastructure/terraform/aws

# Initialize Terraform working directory
terraform init

# Output:
# - Downloading required providers
# - Creating terraform.tfstate (stores state)
# - Creating .terraform/ directory
```

### Step 6: Plan Deployment

```bash
# Review what will be created
terraform plan -out=tfplan

# Output shows:
# - VPC creation
# - Security groups
# - EC2 instances
# - EBS volumes
# - Estimated cost
```

### Step 7: Apply Terraform Configuration

```bash
# Deploy infrastructure (requires approval)
terraform apply tfplan

# Output shows:
# - Resources being created
# - Public IPs assigned
# - Outputs (URLs, connection strings)

# Save outputs
terraform output > deployment_info.txt
```

**Example Output:**
```
search_head_public_ip = "52.123.45.67"
indexer_public_ip     = "52.123.45.68"
forwarder_ips         = ["52.123.45.69", "52.123.45.70", "52.123.45.71"]
splunk_url            = "https://52.123.45.67:8000"
```

### Step 8: Connect to Instances

```bash
# Get SSH key (saved during deployment)
eval $(ssh-agent -s)
ssh-add ~/.ssh/virtual-soc-lab.pem

# SSH into search head
ssh -i ~/.ssh/virtual-soc-lab.pem ec2-user@52.123.45.67

# Once connected, monitor Splunk startup
tail -f /opt/splunk/var/log/splunk/splunkd.log

# Wait for "Splunk is ready to accept requests" message
```

### Step 9: Access Splunk UI

1. Browser: `https://52.123.45.67:8000`
2. Accept SSL warning
3. Login (admin / MySecurePassword123!)

### Step 10: Configure Indexer Clustering (Optional)

```bash
# SSH into search head
ssh -i ~/.ssh/virtual-soc-lab.pem ec2-user@52.123.45.67

# Edit inputs.conf to connect to indexers
$SPLUNK_HOME/bin/splunk edit cluster-master \
  -auth admin:MySecurePassword123! \
  -mode manager

# Add indexers to search head
$SPLUNK_HOME/bin/splunk add forward-server 52.123.45.68:9998 \
  -auth admin:MySecurePassword123!
```

---

## Option 3: Azure Deployment

### Step 1: Install Prerequisites

```bash
# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Install Terraform
wget https://releases.hashicorp.com/terraform/1.4.0/terraform_1.4.0_linux_amd64.zip
unzip terraform_1.4.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify
az --version
terraform --version
```

### Step 2: Authenticate with Azure

```bash
# Login to Azure
az login

# List subscriptions
az account list --output table

# Set default subscription
az account set --subscription "YOUR_SUBSCRIPTION_ID"
```

### Step 3: Create Terraform Configuration for Azure

```bash
cd infrastructure/terraform/azure

# Review Azure provider config
cat main.tf

# Create variables file
cat > terraform.tfvars << EOF
location            = "eastus"
resource_group_name = "rg-virtual-soc-lab"
environment         = "lab"

# VM Configuration
search_head_vm_size = "Standard_D4s_v3"  # 4 vCPU, 16 GB RAM
indexer_vm_size     = "Standard_D8s_v3"  # 8 vCPU, 32 GB RAM
forwarder_vm_size   = "Standard_B2s"     # 2 vCPU, 4 GB RAM

splunk_password = "MySecurePassword123!"

tags = {
  Environment = "lab"
  Project     = "soc-training"
}
EOF
```

### Step 4: Deploy to Azure

```bash
cd infrastructure/terraform/azure

# Initialize
terraform init

# Plan
terraform plan -out=tfplan

# Apply
terraform apply tfplan

# Get connection info
terraform output
```

### Step 5: Connect to Azure VMs

```bash
# Get public IP
SEARCH_HEAD_IP=$(terraform output -raw search_head_public_ip)

# SSH into VM (using your SSH key)
ssh azureuser@$SEARCH_HEAD_IP

# Monitor Splunk
tail -f /opt/splunk/var/log/splunk/splunkd.log
```

---

## Post-Deployment Configuration

### Step 1: Initial Splunk Setup (First Login)

1. **Change Admin Password**
   - Settings → User Administration → admin
   - Change password to something secure
   - Save

2. **Set License**
   - Settings → Licenses
   - Upload Splunk license file (if not using trial)

3. **Configure Hostname**
   - Settings → Server Settings → General
   - Set host name appropriately

### Step 2: Configure Data Inputs

**Add Windows Event Logs Input:**
```bash
# Login to Splunk container/instance
ssh ec2-user@SEARCH_HEAD_IP

# Edit inputs.conf
cat > $SPLUNK_HOME/etc/apps/SplunkUniversalForwarder/local/inputs.conf << 'EOF'
[splunktcp-server://9998]
disabled = false

[WinEventLog://Security]
disabled = false
index = windows
sourcetype = WinEventLog:Security

[WinEventLog://System]
disabled = false
index = windows
sourcetype = WinEventLog:System
EOF

# Restart Splunk
$SPLUNK_HOME/bin/splunk restart
```

**Add Syslog Input:**
```bash
cat > $SPLUNK_HOME/etc/apps/SplunkUniversalForwarder/local/inputs.conf << 'EOF'
[splunktcp://0.0.0.0:9998]
connection_host = ip
sourcetype = syslog
index = main

[udp://0.0.0.0:514]
connection_host = ip
sourcetype = syslog
index = main
EOF

$SPLUNK_HOME/bin/splunk restart
```

### Step 3: Create Indexes

```bash
# Via Splunk CLI
$SPLUNK_HOME/bin/splunk add index windows -auth admin:password

# Or via UI:
# Settings → Indexes → New Index
# Name: windows, Max Mem MB: 20, Replication Factor: 3
```

### Step 4: Configure Forwarders to Indexers

**On Forwarder:**
```bash
cat > inputs.conf << 'EOF'
[default]
host = forwarder-host-01
source = /var/log/auth.log

[splunktcp-server://9998]
EOF

cat > outputs.conf << 'EOF'
[tcpout]
defaultGroup = my_indexers
forwardedindex.filter.disable = true

[tcpout:my_indexers]
server = INDEXER_IP:9998
```
```

---

## Verification & Testing

### Verify Splunk Processes

```bash
# Check Splunk is running
ps aux | grep splunk

# Check listening ports
netstat -tlnp | grep splunk

# Expected ports:
# :8000 - Web UI
# :8089 - Splunk-to-Splunk (SSL)
# :9998 - Data input
# :514  - Syslog
```

### Test Data Ingestion

```bash
# Generate test event
echo "Test log entry from $(hostname) at $(date)" | nc localhost 9998

# Or via Splunk UI:
# Apps → Search & Reporting → Search
# Query: index=main
# Click Search
```

### Verify Cluster Status

**In Splunk UI:**
1. Settings → Clustering → Indexer Clustering
2. Verify all peers show "Connected"
3. Check replication status

**Via CLI:**
```bash
$SPLUNK_HOME/bin/splunk show cluster-master-info -auth admin:password
$SPLUNK_HOME/bin/splunk show peer-info -auth admin:password
```

### Run First Detection Query

```spl
index=main 
| stats count by sourcetype
| sort - count
```

Expected output showing log types ingested.

---

## Troubleshooting

### Docker Issues

**Problem:** Docker container won't start
```bash
# Check logs
docker-compose logs splunk

# Common causes:
# 1. Port already in use
netstat -tlnp | grep 8000

# 2. Insufficient disk space
docker system df

# 3. Memory limit exceeded
docker stats
```

**Solution:**
```bash
# Stop and remove containers
docker-compose down

# Remove volumes (WARNING: deletes data)
docker volume prune

# Restart
docker-compose up -d
```

### AWS Deployment Issues

**Problem:** Terraform apply fails
```bash
# Check AWS credentials
aws sts get-caller-identity

# Check region
export AWS_DEFAULT_REGION=us-east-1

# Verify IAM permissions
# Ensure user has: ec2:*, vpc:*, s3:* permissions
```

**Problem:** Can't SSH to instance
```bash
# Verify security group allows SSH
aws ec2 describe-security-groups \
  --group-ids sg-xxxxxxxx \
  --region us-east-1

# Add SSH rule if missing
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxxxxx \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0 \
  --region us-east-1
```

### Splunk Connection Issues

**Problem:** Can't reach Splunk UI
```bash
# Check if Splunk process is running
curl -k https://localhost:8000

# Check ports
sudo netstat -tlnp | grep 8000

# Restart Splunk
$SPLUNK_HOME/bin/splunk restart
```

**Problem:** Forwarders not connecting
```bash
# Check forwarder logs
tail -f $SPLUNK_HOME/var/log/splunk/metrics.log

# Verify indexer connection
$SPLUNK_HOME/bin/splunk list forward-server -auth admin:password

# Test connectivity
telnet INDEXER_IP 9998
```

### Data Ingestion Issues

**Problem:** No data in indexes
```bash
# Check input status
$SPLUNK_HOME/bin/splunk show input -auth admin:password

# Check index exists
$SPLUNK_HOME/bin/splunk list index -auth admin:password

# Generate test data
echo "Test" | nc localhost 9998

# Search for recent data
index=main earliest=-5m
```

### Performance Issues

**Problem:** Slow searches
```bash
# Check Splunk health
$SPLUNK_HOME/bin/splunk diag -auth admin:password

# Monitor resource usage
htop
iotop

# Check disk I/O
iostat -x 1

# Increase allocated resources (if using cloud):
# AWS: Stop instance → Change instance type → Start
# Azure: Stop VM → Resize → Start
```

---

## Next Steps

1. **Complete ARCHITECTURE.md** — Understand the design
2. **Review BEST_PRACTICES.md** — Learn recommended patterns
3. **Configure data sources** — See docs/data-sources.md
4. **Build detection rules** — See docs/use-cases.md
5. **Run training exercises** — See training-materials/
6. **Monitor lab health** — Set up KPIs per docs/metrics-monitoring.md

---

## Cleanup & Cost Control

### Stop Lab (Keep Data)
```bash
# Docker
docker-compose stop

# AWS
terraform plan -destroy
terraform destroy  # Confirm to destroy

# Azure
terraform destroy
```

### Schedule Automatic Shutdown (AWS)

```bash
# Create Lambda function to stop instances at 6 PM
# CloudWatch rule to trigger at 6 PM daily
# Reduce cost by ~70% if only using 8 hours/day
```

### Monitor Costs

```bash
# AWS
aws ce get-cost-and-usage \
  --time-period Start=2026-06-01,End=2026-06-30 \
  --granularity DAILY \
  --metrics "UnblendedCost"

# Azure
az costmanagement query create \
  --type "Usage" \
  --timeframe "MonthToDate"
```

---

## Support & Questions

- 📖 See [ARCHITECTURE.md](ARCHITECTURE.md) for design details
- 🛠️ Check [BEST_PRACTICES.md](BEST_PRACTICES.md) for configuration guidance
- 💬 Open an issue on GitHub for bugs/questions
- 📚 Visit [Splunk Docs](https://docs.splunk.com/) for official documentation

---

**Happy lab building! 🚀**

Last Updated: June 2026
