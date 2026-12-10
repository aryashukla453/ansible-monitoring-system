# Azure Monitoring Automation with Ansible

## Overview

This project automates the auditing, deployment safeguards and verification
of monitoring components running on an Azure Linux virtual machine.

The Ansible control node runs on a local Ubuntu/WSL environment.
The Azure VM acts as the managed node.

## Technology Stack

- Ansible Core 2.20.1
- Ubuntu Linux
- Microsoft Azure VM
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Ansible Vault

## Architecture

Control Node:
- Ansible configuration
- Inventory
- Playbooks
- Roles
- SSH connectivity

Managed Node:
- Existing Prometheus container
- Existing Grafana container
- Node Exporter container
- Docker monitoring network

## Project Structure

```text
ansible-monitoring-control/
├── ansible.cfg
├── requirements.yml
├── README.md
├── ARCHITECTURE.md
├── DEPLOYMENT.md
├── VERIFICATION_REPORT.md
├── inventory/
│   ├── hosts.example.ini
│   └── group_vars/
│       └── all.yml
├── playbooks/
│   ├── site.yml
│   ├── audit.yml
│   ├── preflight.yml
│   ├── node-exporter.yml
│   └── verify.yml
└── roles/
    ├── prerequisites/
    ├── prometheus/
    ├── grafana/
    ├── node_exporter/
    └── verification/

## Prerequisites

- Ubuntu or WSL Ubuntu on the control node
- Python 3 and Ansible Core
- SSH access to the Azure VM
- Docker and Docker Compose on the managed node

## Installation

Install the required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml

```

## Configuration

Prepare the inventory using `cp inventory/hosts.example.ini inventory/hosts.ini`.
Replace the placeholders with your authorized Azure VM details.


## Running the Playbooks

- Connectivity: `ansible monitoring -m ping --ask-vault-pass`
- Preflight: `ansible-playbook playbooks/preflight.yml --ask-vault-pass`
- Node Exporter: `ansible-playbook playbooks/node-exporter.yml --ask-vault-pass`
- Audit: `ansible-playbook playbooks/audit.yml --ask-vault-pass`
- Verification: `ansible-playbook playbooks/verify.yml --ask-vault-pass`
- Complete workflow: `ansible-playbook playbooks/site.yml --ask-vault-pass`

## Ansible Roles

- prerequisites: Checks Python, Docker and Docker Compose.
- node_exporter: Creates Node Exporter only when missing.
- prometheus: Inspects configuration mounts and active targets.
- grafana: Verifies existing provisioning files.
- verification: Checks container states, health endpoints and metrics.

## Safety Measures

- Preserve existing company containers.
- Avoid unnecessary container recreation.
- Preserve existing Grafana provisioning.
- Keep cAdvisor disabled pending authorization.
- Protect credentials using Ansible Vault.

## Verification Results

The complete orchestration successfully executed:

- 39 successful tasks.
- 0 changed tasks.
- 0 unreachable hosts.
- 0 failed tasks.
- 1 skipped task.

Grafana and Prometheus returned HTTP 200.
Node Exporter metrics were reachable.

## Outstanding Issue

Prometheus currently reports zero active scrape targets.

The host configuration and container-mounted configuration have different inode numbers. The container still sees an older empty configuration.

A targeted Prometheus container recreation is required to repair this issue. It remains pending mentor approval to avoid interrupting existing workloads.

## Security

Never commit Ansible Vault files, passwords, SSH private keys, actual infrastructure inventory or environment files containing credentials.

Keep the GitHub repository private until a security review is complete.
