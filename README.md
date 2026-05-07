# Takeout Tuesday #1 - Enterprise NTP Lifecycle Management

**Date**: May 6, 2026  
**Topic**: Enterprise lifecycle management for NTP services on RHEL with Ansible

## Overview

This repository contains a complete enterprise-grade solution for managing NTP (Network Time Protocol) services across RHEL infrastructure using Ansible. It implements a four-phase lifecycle model: Configure, Deploy, Validate, and Remove.

## What's Included

### 🎯 Enterprise NTP Service Role

**Location**: `roles/ntp_service/`

Complete Ansible role implementing:
- **Configure Phase** - Prepare configuration without deployment
- **Deploy Phase** - Install packages, configure, and start service
- **Validate Phase** - Comprehensive health checks and synchronization verification
- **Remove Phase** - Clean removal with optional configuration retention

**Key Features**:
- ✅ Four-phase lifecycle management
- ✅ RHEL 8/9/10 support
- ✅ Follows RHEL System Roles patterns
- ✅ Comprehensive validation and reporting
- ✅ Automatic configuration backups (30-day retention)
- ✅ Firewall management
- ✅ Molecule testing framework included
- ✅ Idempotent operations

### 🔒 Safety-First Orchestration Playbook

**Location**: `playbooks/ntp-lifecycle-management.yml`

Main orchestration playbook with built-in safety features:
- **Default 2-node limit** (prevents accidental mass changes)
- Explicit override required to process more hosts
- Confirmation prompts for destructive operations
- Serial or parallel execution modes
- Comprehensive execution reporting

### 🛡️ Security Patching Playbooks

**From real RHEL inventory vulnerability analysis**:

1. **Critical Security Patching** (`playbooks/01-critical-security-patching.yml`)
   - Addresses critical CVEs (CVE-2026-4631, CVE-2025-15467, etc.)
   - Service-aware patching
   - Pre-patch backups
   - Red Hat Insights integration

2. **Post-Patch Reboot Management** (`playbooks/02-post-patch-reboot.yml`)
   - Coordinated reboot orchestration
   - Kernel validation
   - Service health checks
   - Batch processing support

### 📚 Additional Playbooks

- **ntp-simple-deploy.yml** - Quick deployment for basic use cases
- **ntp-complete-lifecycle.yml** - Full lifecycle demonstration
- **inventory-ntp-example.yml** - Example inventory configuration

## Quick Start

### Prerequisites

- Ansible Core >= 2.14
- RHEL/CentOS 8.x, 9.x, or 10.x target systems
- Root or sudo privileges on target systems

### Installation

```bash
# Clone this repository
git clone https://github.com/parmstro/20260405-Takeout-Tuesday-1.git
cd 20260405-Takeout-Tuesday-1

# Optional: Install ansible.posix collection
ansible-galaxy collection install ansible.posix
```

### Basic Usage

#### Deploy NTP to 2 hosts (safe default)

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml
```

#### Deploy to 10 hosts (explicit override)

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "max_nodes=10"
```

#### Deploy to all hosts (removes safety limit)

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "max_nodes=all"
```

#### Validate NTP synchronization

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "ntp_phase=validate"
```

#### Configure without deploying

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "ntp_phase=configure"
```

## Documentation

### Complete Guides

- **[SETUP-NTP-LIFECYCLE.md](SETUP-NTP-LIFECYCLE.md)** - Complete setup and usage guide
- **[DELIVERY-SUMMARY.md](DELIVERY-SUMMARY.md)** - What's included and why
- **[playbooks/README-NTP.md](playbooks/README-NTP.md)** - Comprehensive playbook documentation
- **[roles/ntp_service/README.md](roles/ntp_service/README.md)** - Role variable reference

### Quick Reference

#### Lifecycle Phases

| Phase | Description | Use Case |
|-------|-------------|----------|
| `configure` | Prepare config files only | Testing configuration changes |
| `deploy` | Full deployment | Initial setup or updates |
| `validate` | Health and sync checks | Verification and troubleshooting |
| `remove` | Clean removal | Decommissioning |

#### Key Variables

```yaml
# Lifecycle phase selection
ntp_lifecycle_state: deploy  # configure, deploy, validate, remove

# NTP servers
ntp_servers:
  - server: 0.rhel.pool.ntp.org
    options: iburst

# Safety features
ntp_backup_config: true
ntp_backup_retention_days: 30

# Firewall management
ntp_manage_firewall: true
ntp_firewall_zone: public
```

## Repository Structure

```
.
├── README.md                          # This file
├── SETUP-NTP-LIFECYCLE.md            # Complete setup guide
├── DELIVERY-SUMMARY.md               # Detailed delivery summary
│
├── playbooks/
│   ├── 01-critical-security-patching.yml    # Security patching
│   ├── 02-post-patch-reboot.yml             # Reboot orchestration
│   ├── ntp-lifecycle-management.yml         # Main NTP playbook ⭐
│   ├── ntp-simple-deploy.yml                # Simple deployment
│   ├── ntp-complete-lifecycle.yml           # Full lifecycle demo
│   ├── inventory-ntp-example.yml            # Example inventory
│   └── README-NTP.md                        # Playbook documentation
│
└── roles/
    └── ntp_service/                          # Enterprise NTP role ⭐
        ├── README.md                         # Role documentation
        ├── defaults/main.yml                 # User variables
        ├── vars/main.yml                     # Internal variables
        ├── meta/main.yml                     # Galaxy metadata
        ├── handlers/main.yml                 # Service handlers
        ├── templates/
        │   └── chrony.conf.j2               # Configuration template
        ├── tasks/
        │   ├── main.yml                     # Orchestration
        │   ├── configure.yml                # Configure phase
        │   ├── deploy.yml                   # Deploy phase
        │   ├── validate.yml                 # Validate phase
        │   └── remove.yml                   # Remove phase
        └── molecule/
            └── default/                     # Testing framework
                ├── molecule.yml
                ├── converge.yml
                └── verify.yml
```

## Testing

### Test the NTP Role

```bash
cd roles/ntp_service

# Full test cycle
molecule test

# Just deploy to test containers
molecule converge

# Just run validation
molecule verify
```

### Test in Your Environment

```bash
# Complete lifecycle demonstration
ansible-playbook playbooks/ntp-complete-lifecycle.yml -i inventory.yml

# With auto-proceed (no pauses)
ansible-playbook playbooks/ntp-complete-lifecycle.yml -i inventory.yml -e "auto_proceed=true"
```

## Examples

### Example 1: Deploy to Development Environment

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -l development \
  -e "max_nodes=all"
```

### Example 2: Rolling Production Deployment

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -l production \
  -e "max_nodes=all" \
  -e "process_serially=true"
```

### Example 3: Security Patching Workflow

```bash
# 1. Apply critical patches
ansible-playbook playbooks/01-critical-security-patching.yml -i inventory.yml

# 2. Reboot affected systems (1 at a time)
ansible-playbook playbooks/02-post-patch-reboot.yml \
  -i inventory.yml \
  -e "reboot_batch_size=1"

# 3. Validate NTP after reboot
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "ntp_phase=validate"
```

## Features

### Enterprise-Grade

- ✅ **Four-phase lifecycle model** (Configure → Deploy → Validate → Remove)
- ✅ **RHEL System Roles patterns** (proper namespacing, idempotency)
- ✅ **Comprehensive validation** (service health, time sync, NTP sources)
- ✅ **Automatic backups** with configurable retention
- ✅ **Firewall integration** (firewalld support)
- ✅ **Detailed reporting** (validation reports, execution summaries)

### Safety Features

- ✅ **2-node default limit** (prevents accidental mass changes)
- ✅ **Explicit overrides required** for larger deployments
- ✅ **Confirmation prompts** for destructive operations
- ✅ **Pre-flight validation** (OS compatibility, dependencies)
- ✅ **Configuration syntax validation** before deployment

### Production-Ready

- ✅ **Idempotent operations** (safe to run multiple times)
- ✅ **Error handling** (comprehensive assertions and checks)
- ✅ **Ansible best practices** (tags, facts, proper task naming)
- ✅ **Testing framework** (Molecule tests included)
- ✅ **Complete documentation** (setup, usage, troubleshooting)

## Use Cases

### Initial NTP Deployment

Deploy NTP service to new systems with validation:

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -l new_systems \
  -e "max_nodes=all"
```

### NTP Configuration Updates

Update NTP configuration across fleet:

```bash
# 1. Test in development
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l development \
  -e "ntp_phase=deploy" \
  -e "max_nodes=all"

# 2. Limited production deployment
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l production \
  -e "ntp_phase=deploy" \
  -e "max_nodes=5"

# 3. Validate
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l production \
  -e "ntp_phase=validate"
```

### Health Checks and Troubleshooting

Run validation to check NTP health:

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -e "ntp_phase=validate"

# Check validation reports
ansible all -i inventory.yml -m shell -a "cat /var/log/ntp-validation-report.txt"
```

### Decommissioning

Remove NTP service from systems:

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l decommissioned \
  -e "ntp_phase=remove" \
  -e "ntp_remove_package=true"
```

## Contributing

This was created as part of "Takeout Tuesday" - a series exploring enterprise Ansible patterns and RHEL automation.

### Testing Changes

```bash
# Syntax check
ansible-playbook playbooks/ntp-lifecycle-management.yml --syntax-check

# Lint the playbook
ansible-lint playbooks/ntp-lifecycle-management.yml

# Run molecule tests
cd roles/ntp_service && molecule test
```

## License

MIT License - See repository LICENSE file

## Support

For documentation, see:
- **[SETUP-NTP-LIFECYCLE.md](SETUP-NTP-LIFECYCLE.md)** - Complete setup guide
- **[playbooks/README-NTP.md](playbooks/README-NTP.md)** - Playbook reference
- **[roles/ntp_service/README.md](roles/ntp_service/README.md)** - Role documentation

## Author

Created as part of the "Takeout Tuesday" series - exploring enterprise automation patterns for RHEL environments.

---

**Takeout Tuesday #1**  
*Enterprise NTP Lifecycle Management for RHEL*  
*Safe, Auditable, Production-Ready*
