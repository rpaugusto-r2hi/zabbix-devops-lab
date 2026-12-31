# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Planned

- Review and migrate the existing Vagrant and Ansible provisioning code.
- Remove Kubernetes from the default provisioning path while preserving reusable extension code.
- Consolidate Docker Compose configuration for MySQL and Zabbix.
- Integrate Grafana, the Zabbix plugin and datasource provisioning.
- Configure native Zabbix Agent 2 and a shared development workspace.
- Add validation, backup and restoration utilities.
- Verify provisioning, idempotence and data persistence.

## [0.1.0-alpha.1] — 2026-12-31

### Added

- Initial documentation for the personal Zabbix DevOps Lab.
- Phase 1 target architecture, project scope and development roadmap.
- Migration baseline referencing the original project.

### Changed

- Project direction from a Kubernetes monitoring lab to a personal Zabbix and Grafana development sandbox.
- Kubernetes designated as a future optional extension.

### Notes

- This alpha establishes the documentation and migration baseline.
- Infrastructure migration and runtime validation remain pending.
