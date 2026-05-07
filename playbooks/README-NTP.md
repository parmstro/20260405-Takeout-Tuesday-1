# NTP Service Lifecycle Management

Enterprise-grade Ansible automation for NTP service lifecycle management.

## Overview

This collection provides comprehensive lifecycle management for NTP (Network Time Protocol) services on RHEL-based systems using the chrony implementation.

### Components

- **Role**: `ntp_service` - Enterprise lifecycle management role
- **Playbooks**: Multiple playbooks for different scenarios
- **Lifecycle Phases**: Configure, Deploy, Validate, Remove

## Quick Start

### 1. Deploy NTP to 2 hosts (default safety limit)

```bash
ansible-playbook ntp-lifecycle-management.yml
```

### 2. Deploy to specific number of hosts

```bash
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=5"
```

### 3. Deploy to all hosts (removes safety limit)

```bash
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=all"
```

### 4. Run specific lifecycle phase

```bash
# Configure only
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=configure"

# Validate only
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=validate"

# Remove (requires confirmation)
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove"
```

## Playbooks

### ntp-lifecycle-management.yml

**Main lifecycle orchestration playbook with safety controls.**

Features:
- Default limit of 2 nodes (safety)
- Explicit override required for more nodes
- All lifecycle phases supported
- Serial execution option
- Comprehensive validation
- Execution summary reports

Usage:
```bash
# Standard deployment (2 nodes max)
ansible-playbook ntp-lifecycle-management.yml

# Deploy to 10 nodes
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=10"

# Deploy to all nodes
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=all"

# Validate existing NTP setup
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=validate"

# Remove with auto-approval (DANGEROUS)
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove" -e "auto_approve=true"
```

### ntp-simple-deploy.yml

**Simplified deployment playbook for basic use cases.**

Features:
- Minimal configuration
- No node limits
- Direct deployment

Usage:
```bash
ansible-playbook ntp-simple-deploy.yml -i inventory.yml
```

### ntp-complete-lifecycle.yml

**Demonstration of all lifecycle phases in sequence.**

Features:
- Phased execution (configure → deploy → validate)
- User confirmation between phases
- Batch processing (2 hosts at a time)
- Comprehensive reporting

Usage:
```bash
# Interactive (with pauses)
ansible-playbook ntp-complete-lifecycle.yml

# Automated (no pauses)
ansible-playbook ntp-complete-lifecycle.yml -e "auto_proceed=true"
```

## Lifecycle Phases

### 1. Configure

Prepares configuration files without installing packages or starting services.

**Use When:**
- Testing configuration changes
- Preparing for deployment
- Configuration-only updates

**Example:**
```bash
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=configure"
```

**What It Does:**
- Creates backup directory
- Backs up existing configuration
- Generates new chrony.conf from template
- Validates configuration syntax
- Does NOT install packages or start services

### 2. Deploy

Complete deployment including configuration, packages, and service startup.

**Use When:**
- Initial NTP setup
- Complete reconfiguration
- Service installation

**Example:**
```bash
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=deploy" -e "max_nodes=5"
```

**What It Does:**
- Runs configure phase
- Installs chrony package
- Manages chrony user/group
- Starts and enables service
- Configures firewall
- Runs validation checks

### 3. Validate

Comprehensive validation of NTP synchronization and service health.

**Use When:**
- Verifying NTP setup
- Troubleshooting time sync issues
- Regular health checks

**Example:**
```bash
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=validate"
```

**What It Does:**
- Checks service status
- Verifies time synchronization
- Counts available NTP sources
- Measures time offset
- Validates configuration
- Generates validation report

**Output:**
- Validation report: `/var/log/ntp-validation-report.txt`
- Validation facts set on each host

### 4. Remove

Clean removal of NTP service with optional retention.

**Use When:**
- Decommissioning NTP service
- Switching to alternative time sync
- System cleanup

**Example:**
```bash
# Remove with confirmation
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove"

# Auto-approve removal
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove" -e "auto_approve=true"

# Remove service but keep config
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove" -e "ntp_remove_config_files=false"
```

**What It Does:**
- Creates backup of configuration and logs
- Stops and disables service
- Removes firewall rules
- Optionally removes configuration files
- Optionally removes chrony package
- Generates removal report

## Configuration Variables

### Common Variables

```yaml
# Lifecycle phase
ntp_lifecycle_state: deploy  # configure, deploy, validate, remove

# NTP servers
ntp_servers:
  - server: 0.rhel.pool.ntp.org
    options: iburst
  - server: 1.rhel.pool.ntp.org
    options: iburst

# Service management
ntp_service_enabled: true
ntp_service_state: started

# Firewall
ntp_manage_firewall: true
ntp_firewall_zone: public

# Backup
ntp_backup_config: true
ntp_backup_retention_days: 30
```

### Advanced Variables

```yaml
# Allow NTP server queries from networks
ntp_allow_networks:
  - 192.168.0.0/16
  - 10.0.0.0/8

# Validation thresholds
ntp_validate_sync_threshold: 1000  # milliseconds
ntp_validate_sources_min: 1
ntp_validate_retry_count: 3

# Removal options
ntp_remove_package: true
ntp_remove_config_files: false  # Keep config on remove
```

## Inventory Setup

### Example Inventory

```yaml
all:
  children:
    ntp_clients:
      hosts:
        server1.example.com:
        server2.example.com:
        server3.example.com:
      vars:
        ntp_servers:
          - server: 0.rhel.pool.ntp.org
            options: iburst

    ntp_servers:
      hosts:
        timeserver.example.com:
      vars:
        ntp_allow_networks:
          - 192.168.0.0/16
```

## Safety Features

### Node Limits

Default playbook limits execution to **2 nodes maximum** unless explicitly overridden:

```bash
# Safe - only processes 2 hosts
ansible-playbook ntp-lifecycle-management.yml

# ERROR - will fail if inventory has > 5 hosts
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=5"

# Processes all - explicit override required
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=all"
```

### Confirmation Prompts

Destructive operations require confirmation:

```bash
# Prompts for confirmation
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove"

# Skip confirmation (DANGEROUS)
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=remove" -e "auto_approve=true"
```

### Backup Protection

All configuration changes are backed up:
- Automatic backup before changes
- Timestamped backup files
- 30-day retention (configurable)
- Backup location: `/var/backups/chrony/`

## Validation and Reporting

### Validation Report

Location: `/var/log/ntp-validation-report.txt`

Contains:
- Service status
- Synchronization state
- NTP sources
- Time offset
- Configuration validation
- Tracking details

### Execution Summary

Location: `/tmp/ntp-lifecycle-summary-<timestamp>.txt`

Contains:
- Execution scope
- Processed hosts
- Validation results
- Overall status

### Ansible Facts

The role sets facts for programmatic access:

```yaml
ntp_validation_result:
  status: success
  synchronized: true
  stratum: 2
  sources_count: 4
  time_offset_ms: 23
  validation_timestamp: "2026-05-05T12:00:00Z"
```

## Troubleshooting

### NTP Not Synchronizing

```bash
# Run validation to diagnose
ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=validate"

# Check validation report
ssh <host> cat /var/log/ntp-validation-report.txt
```

### Service Not Starting

```bash
# Check service status
ssh <host> systemctl status chronyd

# Validate configuration
ssh <host> chronyd -p -f /etc/chrony.conf
```

### Firewall Blocking

```bash
# Verify firewall rules
ssh <host> firewall-cmd --list-all

# Check NTP port
ssh <host> ss -ulnp | grep 123
```

## Examples

### Deploy to Development Environment

```bash
ansible-playbook ntp-lifecycle-management.yml \
  -i inventory.yml \
  -l development \
  -e "max_nodes=all" \
  -e "ntp_phase=deploy"
```

### Validate Production NTP

```bash
ansible-playbook ntp-lifecycle-management.yml \
  -i production-inventory.yml \
  -l ntp_servers \
  -e "ntp_phase=validate"
```

### Rolling Update (Serial)

```bash
ansible-playbook ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "max_nodes=all" \
  -e "process_serially=true" \
  -e "ntp_phase=deploy"
```

### Remove from Decommissioned Hosts

```bash
ansible-playbook ntp-lifecycle-management.yml \
  -i inventory.yml \
  -l decommissioned \
  -e "ntp_phase=remove" \
  -e "ntp_remove_package=true" \
  -e "ntp_remove_config_files=true" \
  -e "auto_approve=true"
```

## Integration with Other Systems

### Satellite/Foreman

```yaml
# In Satellite host group parameters
ntp_servers:
  - server: satellite.example.com
    options: iburst prefer
  - server: 0.rhel.pool.ntp.org
    options: iburst
```

### Ansible Tower/AAP

Create job templates for each lifecycle phase:
- **NTP - Deploy** (configure + deploy + validate)
- **NTP - Validate** (health check)
- **NTP - Configure Only** (config changes)
- **NTP - Remove** (decommission)

## Best Practices

1. **Always test in development first**
   ```bash
   ansible-playbook ntp-lifecycle-management.yml -l development -e "max_nodes=all"
   ```

2. **Use node limits for production**
   ```bash
   ansible-playbook ntp-lifecycle-management.yml -l production -e "max_nodes=5"
   ```

3. **Validate after deployment**
   ```bash
   ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=deploy" && \
   ansible-playbook ntp-lifecycle-management.yml -e "ntp_phase=validate"
   ```

4. **Keep backups**
   - Default 30-day retention
   - Review `/var/backups/chrony/` regularly
   - Archive old backups before cleanup

5. **Monitor synchronization**
   - Schedule regular validation runs
   - Alert on validation failures
   - Check time drift trends

## Support

For issues or questions:
1. Check validation reports
2. Review execution summaries
3. Examine `/var/log/chrony/` logs
4. Run validation playbook for diagnostics

## License

MIT

---

*Enterprise RHEL Automation - NTP Service Lifecycle Management*
