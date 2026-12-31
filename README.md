# Zabbix DevOps Lab

Personal Zabbix and Grafana development sandbox powered by Vagrant, Ansible and Docker Compose.

**Status:** Early development — `v0.1.0-alpha.1`

## Overview

This project provides a personal, isolated environment for monitoring development, experimentation and validation. It is independent of customer environments and commercial infrastructure.

DevOps and Infrastructure as Code practices support a reproducible, configurable and disposable lab while preserving valuable development artifacts.

## Objectives

- Develop and test Zabbix items, triggers, discovery rules and templates.
- Build Grafana dashboards and validate queries and transformations.
- Experiment with Python collectors, Zabbix API integrations and synthetic data.
- Practice automated provisioning, configuration management and containerization.
- Support backup, restoration and controlled platform upgrades.

## Target architecture — Phase 1

```text
Personal workstation
  Vagrant + VirtualBox
    Rocky Linux 9 VM
      Ansible local provisioning
      Docker Compose
        MySQL
        Zabbix Server
        Zabbix Frontend
        Grafana
      Zabbix Agent 2 (native service)
  Local workspace and backups
```

Kubernetes is outside the default provisioning scope and is reserved for a future extension.

## Proposed baseline

| Component | Target |
|---|---|
| Host | Windows or Linux |
| Hypervisor | VirtualBox |
| VM | Rocky Linux 9, 4 vCPU, 4 GB RAM |
| Provisioning | Vagrant and Ansible Local |
| Containers | Docker Engine and Compose v2 |
| Monitoring | Zabbix 7.0 LTS |
| Database | MySQL |
| Visualization | Grafana with Zabbix plugin |

Exact component versions and resource requirements will be confirmed during validation.

## Repository layout

```text
ansible/       Configuration management and roles
docker/        Container definitions and environment examples
config/        Lab configuration
workspace/     Local development artifacts
extensions/    Optional future integrations
scripts/       Validation and lifecycle utilities
backups/       Local backup destination
docs/          Technical documentation
Vagrantfile    Virtual infrastructure definition
```

This is the target layout; directories and features will be introduced incrementally.

## Getting started

Install VirtualBox and Vagrant, then download or clone the repository.

The intended lifecycle is:

```bash
vagrant up
vagrant ssh
vagrant provision
vagrant halt
```

The initial alpha is a migration baseline, not a verified one-command installation. Review the existing Vagrant and Ansible configuration before provisioning.

### Planned service endpoints

| Service | URL |
|---|---|
| Zabbix | http://192.168.56.10:8080 |
| Grafana | http://192.168.56.10:3000 |
| Zabbix API | http://192.168.56.10:8080/api_jsonrpc.php |

Endpoints are proposed and subject to validation. MySQL should remain on the internal container network.

## Data and security

Use synthetic or personal test data only. Do not commit credentials, API tokens, database dumps, customer information or private development artifacts.

Docker volumes preserve data across container recreation but not necessarily VM destruction. Export templates and dashboards and keep backups outside the VM before running `vagrant destroy`.

## Roadmap

- [ ] Review and migrate existing Vagrant and Ansible code.
- [ ] Isolate Kubernetes from default provisioning.
- [ ] Validate Docker, MySQL and Zabbix deployment.
- [ ] Integrate Grafana, its Zabbix plugin and datasource.
- [ ] Configure Agent 2 and the local workspace.
- [ ] Validate idempotence, persistence, backup and restoration.
- [ ] Publish the first validated lab release.

## Origin and license

This project evolves from [sre-kubernetes-zabbix-lab](https://github.com/rpaugusto/sre-kubernetes-zabbix-lab).

Licensed under GPL-3.0. Preserve the original LICENSE file and applicable copyright notices when migrating source code.
