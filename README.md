# Azure Monitoring Automation with Ansible

## Overview

This project automates the auditing, deployment safeguards, and verification of monitoring components running on an Azure Linux virtual machine.

The Ansible control node runs locally on Ubuntu/WSL, while the Azure VM acts as the managed node.

The project focuses on safely managing monitoring infrastructure without disrupting existing company workloads.

## Technology Stack

- Ansible Core 2.20.1
- Ubuntu Linux / WSL
- Microsoft Azure VM
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Ansible Vault

## Architecture

### Control Node
- Ansible configuration
- Inventory management
- Playbooks and roles
- SSH connectivity
- Configuration and deployment automation

### Managed Node
- Prometheus container
- Grafana container
- Node Exporter container
- Docker monitoring network
- Persistent monitoring data

## Project Structure

```text
ansible-monitoring-control/
├── ansible.cfg
├── requirements.yml
├── README.md
├── inventory/
│   ├── hosts.example.ini
│   └── group_vars/
│       └── all.yml
├── playbooks/
│   ├── site.yml
│   ├── audit.yml
│   ├── preflight.yml
│   ├── node-exporter.yml
│   ├── verify.yml
│   └── test.yml
└── roles/
    ├── prerequisites/
    ├── prometheus/
    ├── grafana/
    ├── node_exporter/
    └── verification/
```

## Prerequisites

- Ubuntu or WSL Ubuntu on the control node
- Python 3
- Ansible Core
- SSH access to the Azure VM
- Docker and Docker Compose on the managed node
- Ansible Vault password

## Installation

Install the required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Configuration

Prepare the inventory:

```bash
cp inventory/hosts.example.ini inventory/hosts.ini
```

Replace the placeholders with authorized Azure VM connection details.

Store sensitive credentials using Ansible Vault.

## Running the Playbooks

### Connectivity Test

```bash
ansible monitoring -m ping --ask-vault-pass
```

### Preflight Checks

```bash
ansible-playbook playbooks/preflight.yml --ask-vault-pass
```

### Node Exporter

```bash
ansible-playbook playbooks/node-exporter.yml --ask-vault-pass
```

### Monitoring Audit

```bash
ansible-playbook playbooks/audit.yml --ask-vault-pass
```

### Monitoring Verification

```bash
ansible-playbook playbooks/verify.yml --ask-vault-pass
```

### Complete Workflow

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

## Ansible Roles

- **prerequisites:** Checks Python, Docker, and Docker Compose availability.
- **prometheus:** Inspects the existing Prometheus container, configuration mount, and active scrape targets.
- **grafana:** Verifies existing Grafana container and provisioning files.
- **node_exporter:** Ensures Node Exporter is available without unnecessarily recreating an existing container.
- **verification:** Checks container states, health endpoints, Prometheus targets, and metrics accessibility.

## Prometheus Configuration Repair

An existing Prometheus configuration mount mismatch was identified during diagnostics.

The host configuration and container-mounted configuration had different inode numbers, causing Prometheus to load an outdated configuration with zero scrape targets.

The issue was resolved by:

1. Validating the existing Prometheus configuration.
2. Recreating only the Prometheus service using Docker Compose.
3. Using `--no-deps` and `--force-recreate`.
4. Preserving the existing Prometheus image, network, configuration mount, and persistent data directory.
5. Verifying the active scrape targets.

The Grafana service remained running, and unrelated company containers were not modified.

## Verification Results

Final Ansible verification completed successfully.

| Verification | Result |
|---|---|
| Prometheus container | Running |
| Prometheus health | HTTP 200 |
| Prometheus active targets | 2 |
| Grafana container | Running |
| Grafana health | HTTP 200 |
| Node Exporter container | Running |
| Node Exporter metrics | Reachable |
| Failed tasks | 0 |
| Unreachable hosts | 0 |
| Changed tasks during verification | 0 |

### Prometheus Scrape Targets

| Job | Target | Status |
|---|---|---|
| prometheus | localhost:9090 | UP |
| node_exporter | ansible-node-exporter:9100 | UP |

Configuration validation:

```text
SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax
```

Final Ansible verification:

```text
PLAY RECAP
azure-vm : ok=10 changed=0 unreachable=0 failed=0
```

## Safety Measures

- Preserve existing company workloads.
- Avoid unnecessary container recreation.
- Restrict deployment changes to authorized monitoring components.
- Preserve existing Prometheus data.
- Preserve existing Grafana provisioning and dashboards.
- Keep cAdvisor disabled pending authorization.
- Protect credentials using Ansible Vault.
- Exclude sensitive inventory and credential files from Git.

## Security

Never commit:

- Ansible Vault files
- Passwords or access tokens
- SSH private keys
- Actual infrastructure inventory
- Environment files containing credentials

Keep the GitHub repository private until a security review is complete.
