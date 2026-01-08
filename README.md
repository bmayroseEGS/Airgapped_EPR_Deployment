# Airgapped EPR Deployment

Deployment and configuration guide for the Elastic Package Repository (EPR) in air-gapped environments.

## Overview

This repository contains the necessary scripts, configurations, and documentation for deploying and configuring the Elastic Package Repository (EPR) in air-gapped/disconnected network environments. It is designed to work in conjunction with the [elastic-egs_helm-fleet-deployment-airgapped](../elastic-egs_helm-fleet-deployment-airgapped) repository.

## Prerequisites

- Completed deployment from [elastic-egs_helm-fleet-deployment-airgapped](../elastic-egs_helm-fleet-deployment-airgapped)
  - k3s Kubernetes cluster installed and running
  - Local Docker registry deployed at `localhost:5000`
  - Elastic Stack components deployed (Elasticsearch, Kibana, Fleet Server)

## Purpose

The Elastic Package Repository (EPR) is required for:
- Elastic Agent integration packages
- Fleet-managed agent policies
- Pre-built detection rules and dashboards
- Security integrations and data collection modules

In air-gapped environments, the EPR must be deployed locally since agents cannot reach the public Elastic package registry.

## Repository Structure

```
.
├── README.md                   # This file
├── docs/                       # Documentation
├── scripts/                    # Deployment and configuration scripts
├── config/                     # EPR configuration files
└── packages/                   # Downloaded EPR packages (gitignored)
```

## Quick Start

### Phase 1: Download EPR Packages (Internet-connected machine)

```bash
# Download required EPR packages
./scripts/download-epr-packages.sh

# Transfer to air-gapped machine
scp -r Airgapped_EPR_Deployment/ user@airgapped:/path/to/
```

### Phase 2: Deploy EPR (Air-gapped machine)

```bash
# Deploy EPR to Kubernetes
./scripts/deploy-epr.sh

# Configure Fleet to use local EPR
./scripts/configure-fleet-epr.sh
```

## Workflow Integration

This repository fits into the overall air-gapped Elastic deployment workflow:

1. **Infrastructure Setup** (prerequisite repo) - Deploy k3s and local registry
2. **Elastic Stack Deployment** (prerequisite repo) - Deploy Elasticsearch, Kibana, Fleet Server
3. **EPR Deployment** (this repo) - Deploy and configure Elastic Package Repository
4. **Agent Enrollment** - Enroll Elastic Agents using local EPR

## Documentation

- [Deployment Guide](docs/DEPLOYMENT.md) - Detailed deployment instructions
- [Configuration Guide](docs/CONFIGURATION.md) - EPR configuration options
- [Troubleshooting](docs/TROUBLESHOOTING.md) - Common issues and solutions
- [Package Management](docs/PACKAGE-MANAGEMENT.md) - Managing EPR packages

## Related Repositories

- [elastic-egs_helm-fleet-deployment-airgapped](../elastic-egs_helm-fleet-deployment-airgapped) - Air-gapped Elastic Stack deployment

## Support

For issues or questions related to this deployment, please contact the EGS team.

## License

[Specify License]
