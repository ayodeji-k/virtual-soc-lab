# Virtual SOC Lab with Splunk

A comprehensive guide and implementation framework for building a production-grade Virtual Security Operations Center (SOC) lab using Splunk. This project combines best practices, architectural guidance, and reusable infrastructure-as-code templates.

## 📋 Project Overview

This repository provides everything needed to design, deploy, and maintain a virtual SOC lab environment for:
- **Security Training & Education** — Hands-on incident detection and response
- **Detection Engineering** — Build, test, and tune detection rules
- **Threat Hunting** — Investigate and analyze security events
- **Incident Response Simulations** — Practice blue team workflows
- **Security Research** — Test new tools and techniques

---

## 🏗️ Repository Structure

```
virtual-soc-lab/
├── README.md                          # Project overview (this file)
├── ARCHITECTURE.md                    # SOC lab architecture & design
├── BEST_PRACTICES.md                  # Best practices & guidelines
├── GETTING_STARTED.md                 # Quick start guide
├── docs/
│   ├── infrastructure-planning.md      # Infrastructure & platform selection
│   ├── deployment-architecture.md      # Splunk distributed deployment
│   ├── data-sources.md                 # Log sources & integration
│   ├── use-cases.md                    # Detection scenarios & MITRE ATT&CK mapping
│   ├── automation.md                   # IaC & scripted deployments
│   ├── cost-optimization.md            # Resource optimization strategies
│   ├── security-isolation.md           # Lab security & isolation practices
│   ├── training-workflows.md           # Blue team exercises
│   ├── metrics-monitoring.md           # Lab metrics & KPIs
│   └── compliance-legal.md             # Compliance & legal considerations
├── infrastructure/
│   ├── terraform/                      # Terraform IaC templates
│   │   ├── aws/                        # AWS deployment configs
│   │   ├── azure/                      # Azure deployment configs
│   │   └── gcp/                        # GCP deployment configs
│   ├── docker/                         # Docker & Docker Compose configs
│   │   ├── Dockerfile.splunk           # Splunk container image
│   │   └── docker-compose.yml          # Local lab setup
│   └── ansible/                        # Ansible playbooks for configuration
├── splunk-config/
│   ├── inputs.conf                     # Log ingestion configuration
│   ├── transforms.conf                 # Data parsing & transformation
│   ├── props.conf                      # Field extraction & parsing
│   ├── savedsearches.conf              # Saved searches & alerts
│   └── dashboards/                     # Dashboard definitions
├── detection-content/
│   ├── spl-queries/                    # Splunk Search Processing Language queries
│   ├── correlation-rules/              # Event correlation rules
│   └── alert-definitions/              # Alert configurations
├── data-generation/
│   ├── log-generators/                 # Scripts for generating test data
│   ├── attack-scenarios/               # Simulated attack datasets
│   └── sample-datasets/                # Example logs & events
├── scripts/
│   ├── deploy-lab.sh                   # Lab deployment script
│   ├── reset-lab.sh                    # Lab reset & cleanup
│   ├── backup-lab.sh                   # Backup configurations
│   └── generate-report.sh              # Generate lab metrics
├── training-materials/
│   ├── exercises/                      # Hands-on lab exercises
│   ├── incident-scenarios/             # CTF-style incident challenges
│   └── detection-examples/             # Example detections & queries
└── CONTRIBUTING.md                    # Contribution guidelines

```

---

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose (or cloud account: AWS, Azure, GCP)
- Git
- Basic Linux/Command-line knowledge
- 8+ GB RAM (for local lab), or cloud resources

### Option 1: Local Lab (Docker)
```bash
git clone https://github.com/ayodeji-k/virtual-soc-lab.git
cd virtual-soc-lab
docker-compose -f infrastructure/docker/docker-compose.yml up -d
```

Access Splunk at: `http://localhost:8000` (default credentials: `admin / changeme`)

### Option 2: Cloud Deployment (AWS)
```bash
cd infrastructure/terraform/aws
terraform init
terraform plan
terraform apply
```

See **[GETTING_STARTED.md](GETTING_STARTED.md)** for detailed instructions.

---

## 📚 Documentation

| Document | Purpose |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | High-level SOC lab design & components |
| [BEST_PRACTICES.md](BEST_PRACTICES.md) | Consolidated best practices guide |
| [Infrastructure Planning](docs/infrastructure-planning.md) | Platform selection & sizing |
| [Deployment Architecture](docs/deployment-architecture.md) | Splunk distributed setup |
| [Data Sources](docs/data-sources.md) | Log collection & integration |
| [Use Cases](docs/use-cases.md) | Detection scenarios & MITRE ATT&CK mapping |
| [Automation](docs/automation.md) | IaC & deployment automation |
| [Security & Isolation](docs/security-isolation.md) | Lab security practices |
| [Training Workflows](docs/training-workflows.md) | Incident response exercises |
| [Metrics & Monitoring](docs/metrics-monitoring.md) | Lab KPIs & effectiveness |

---

## 🎯 Key Features

✅ **Production-Grade Architecture** — Distributed Splunk deployment with search heads, indexers, and forwarders

✅ **Infrastructure as Code** — Terraform templates for AWS, Azure, and GCP

✅ **Containerized Deployment** — Docker & Docker Compose for quick local setups

✅ **Detection Content** — SPL queries, correlation rules, and detection scenarios

✅ **Training Materials** — Hands-on exercises and incident response scenarios

✅ **Cost Optimization** — Strategies for resource efficiency and cloud cost reduction

✅ **Security Isolation** — Best practices for lab-to-production separation

✅ **MITRE ATT&CK Mapped** — Use cases aligned with real-world attack frameworks

✅ **Automation** — Deployment, reset, and backup scripts

✅ **Compliance-Ready** — Guidelines for legal and compliance considerations

---

## 🔍 Use Cases & Scenarios

### Included Detection Scenarios:
- **Lateral Movement** — Detect credential dumping, pass-the-hash attacks
- **Privilege Escalation** — Monitor suspicious privilege changes
- **Data Exfiltration** — Identify abnormal data transfer patterns
- **Ransomware** — Detect file encryption activities
- **Insider Threats** — Anomalous user behavior analysis
- **Web Exploitation** — SQL injection, XSS, and web attack detection
- **Malware & Command & Control** — C2 communication detection

All scenarios are mapped to **MITRE ATT&CK Framework** for consistency with industry standards.

---

## 🛠️ Technologies & Tools

- **Splunk Enterprise** — SIEM platform
- **Splunk SOAR** — Incident response automation (optional)
- **Terraform** — Infrastructure as Code
- **Ansible** — Configuration management
- **Docker** — Containerization
- **AWS/Azure/GCP** — Cloud platforms
- **Attack Range** — Attack simulation
- **DetectionLab** — Blue team lab reference
- **BOTS** — Real-world datasets

---

## 📖 How to Use This Repository

1. **Read the Architecture** — Start with [ARCHITECTURE.md](ARCHITECTURE.md) to understand the design
2. **Choose Your Platform** — Select from local (Docker), AWS, Azure, or GCP
3. **Deploy Your Lab** — Follow [GETTING_STARTED.md](GETTING_STARTED.md)
4. **Configure Data Sources** — Set up log ingestion (see [docs/data-sources.md](docs/data-sources.md))
5. **Build Detections** — Create SPL queries and detection rules
6. **Run Training Exercises** — Practice incident response with included scenarios
7. **Measure Success** — Track metrics using [docs/metrics-monitoring.md](docs/metrics-monitoring.md)

---

## 💡 Best Practices at a Glance

| Category | Key Points |
|---|---|
| **Infrastructure** | Use modular, distributed architecture; cloud-first for scalability |
| **Automation** | IaC for reproducibility; automate deployment, resets, and backups |
| **Data** | Integrate multiple log sources; use realistic attack scenarios |
| **Security** | Isolate lab from production; use anonymized data; regular resets |
| **Content** | Map to MITRE ATT&CK; prioritize high-fidelity detections |
| **Training** | Hands-on exercises; measure detection coverage & response time |
| **Cost** | Use spot instances, snapshots, auto-shutdowns; containerize |

For detailed best practices, see **[BEST_PRACTICES.md](BEST_PRACTICES.md)**.

---

## 📊 Lab Metrics & Monitoring

Track these KPIs to measure lab effectiveness:
- **Detection Coverage** — % of TTPs detected
- **Alert Quality** — True positive / false positive ratio
- **Mean Time to Detect (MTTD)** — Time from event to alert
- **Mean Time to Respond (MTTR)** — Time from alert to containment
- **Training Outcomes** — Team skills assessment & progression

See **[docs/metrics-monitoring.md](docs/metrics-monitoring.md)** for setup instructions.

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Adding new detection scenarios
- Improving documentation
- Sharing infrastructure templates
- Reporting issues

---

## 📚 References & Resources

- [Splunk Attack Range](https://github.com/splunk/attack_range) — Attack simulation IaC
- [DetectionLab](https://github.com/clong/DetectionLab) — Pre-built blue team lab
- [BOTS Datasets](https://github.com/splunk/botsv3) — Real-world data challenges
- [Splunk Security Research](https://research.splunk.com/) — Detection content
- [MITRE ATT&CK Framework](https://attack.mitre.org/) — Adversary tactics & techniques
- [Splunk Phantom SOAR](https://www.splunk.com/en_us/software/splunk-security-orchestration-and-automation.html) — Incident automation

---

## 📄 License

This project is licensed under the MIT License. See LICENSE for details.

---

## 👤 Author & Maintainer

**Ayodeji K** (@ayodeji-k)

---

## 📞 Support & Feedback

- 💬 Open an issue for bugs or feature requests
- 📧 Reach out with questions or suggestions
- 🌟 Star this repo if it's helpful!

---

**Last Updated:** June 2026

Happy building! 🚀
