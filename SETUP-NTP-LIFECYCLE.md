# NTP Service Lifecycle Management - Setup Guide

Complete enterprise lifecycle management solution for NTP/Chrony services on RHEL systems.

## What Was Created

### Ansible Role: `ntp_service`

**Location**: `roles/ntp_service/`

Enterprise-grade role implementing four-phase lifecycle:

1. **Configure** - Prepare configuration without deployment
2. **Deploy** - Install, configure, and start service  
3. **Validate** - Comprehensive health and sync checks
4. **Remove** - Clean removal with optional retention

**Features**:
- ✅ Idempotent operations
- ✅ Configuration validation
- ✅ Automatic backups (30-day retention)
- ✅ Firewall management
- ✅ Comprehensive validation reporting
- ✅ RHEL 8/9/10 support
- ✅ Follows RHEL system roles patterns

### Playbooks

**Location**: `playbooks/`

1. **ntp-lifecycle-management.yml** - Main orchestration playbook
   - **Safety feature**: Default 2-node limit
   - All lifecycle phases
   - Confirmation prompts for destructive operations
   - Comprehensive reporting

2. **ntp-simple-deploy.yml** - Quick deployment
   - Minimal configuration
   - Direct deployment
   
3. **ntp-complete-lifecycle.yml** - Full demonstration
   - All phases in sequence
   - User confirmation between phases
   - Batch processing

4. **01-critical-security-patching.yml** - Security patching playbook
5. **02-post-patch-reboot.yml** - Coordinated reboot playbook

### Documentation

- `roles/ntp_service/README.md` - Role documentation
- `playbooks/README-NTP.md` - Comprehensive usage guide
- `playbooks/inventory-ntp-example.yml` - Inventory example

### Testing

**Location**: `roles/ntp_service/molecule/`

- Molecule test configuration
- Multi-platform testing (RHEL 8/9)
- Automated verification

## Quick Setup

### 1. Install Dependencies

```bash
# Install Ansible collections (if needed)
ansible-galaxy collection install ansible.posix

# For molecule testing (optional)
pip3 install molecule molecule-podman
```

### 2. Setup Inventory

Create your inventory file:

```bash
cat > inventory.yml <<'EOF'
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
          - server: 1.rhel.pool.ntp.org
            options: iburst
EOF
```

### 3. Test the Role (Optional)

```bash
# Run molecule tests
cd roles/ntp_service
molecule test

# Or just converge (deploy to test containers)
molecule converge
```

### 4. Deploy to Your Hosts

```bash
# Deploy to 2 hosts (default safety limit)
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml

# Deploy to more hosts
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "max_nodes=5"

# Deploy to all hosts
ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "max_nodes=all"
```

## Usage Examples

### Example 1: Deploy NTP to Development Environment

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -l development \
  -e "max_nodes=all" \
  -e "ntp_phase=deploy"
```

### Example 2: Validate Existing NTP Setup

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "ntp_phase=validate"
```

### Example 3: Configure Only (No Deployment)

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "ntp_phase=configure" \
  -e "max_nodes=all"
```

### Example 4: Custom NTP Server Configuration

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "max_nodes=10" \
  -e '{
    "ntp_servers": [
      {"server": "time.example.com", "options": "iburst prefer"},
      {"server": "backup.example.com", "options": "iburst"}
    ]
  }'
```

### Example 5: Rolling Deployment (One at a Time)

```bash
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "max_nodes=all" \
  -e "process_serially=true"
```

### Example 6: Complete Lifecycle Demo

```bash
# Interactive with pauses
ansible-playbook playbooks/ntp-complete-lifecycle.yml -i inventory.yml

# Automated
ansible-playbook playbooks/ntp-complete-lifecycle.yml -i inventory.yml -e "auto_proceed=true"
```

### Example 7: Remove NTP Service

```bash
# With confirmation
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "ntp_phase=remove"

# Auto-approve (DANGEROUS)
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "ntp_phase=remove" \
  -e "auto_approve=true"
```

## Understanding the 2-Node Safety Limit

### Why?

The main playbook (`ntp-lifecycle-management.yml`) defaults to processing **maximum 2 nodes** to prevent accidental mass changes to your infrastructure.

### How It Works

```bash
# ✅ Safe - processes only 2 hosts even if inventory has 100
ansible-playbook ntp-lifecycle-management.yml

# ❌ Fails if inventory has > 5 hosts
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=5"

# ✅ Explicit override required
ansible-playbook ntp-lifecycle-management.yml -e "max_nodes=all"
```

### Override Options

```bash
# Process exactly 10 nodes
-e "max_nodes=10"

# Process all nodes (removes limit)
-e "max_nodes=all"
```

### Best Practices

1. **Development**: Use `max_nodes=all`
2. **Production**: Start with `max_nodes=2`, increase gradually
3. **Critical Systems**: Use `max_nodes=1` with `process_serially=true`

## Advanced Configuration

### Custom NTP Servers

```yaml
ntp_servers:
  - server: time1.example.com
    options: iburst prefer
  - server: time2.example.com
    options: iburst
  - server: 0.rhel.pool.ntp.org
    options: iburst
```

### NTP Server Mode (Allow Client Queries)

```yaml
ntp_allow_networks:
  - 192.168.0.0/16
  - 10.0.0.0/8
  - 172.16.0.0/12
ntp_deny_all: true  # Deny by default, allow only above
```

### Validation Thresholds

```yaml
ntp_validate_sync_threshold: 1000  # milliseconds
ntp_validate_sources_min: 2
ntp_validate_retry_count: 3
ntp_validate_retry_delay: 10
```

### Firewall Configuration

```yaml
ntp_manage_firewall: true
ntp_firewall_zone: public
ntp_firewall_service: ntp
```

### Removal Options

```yaml
ntp_remove_package: true         # Remove chrony package
ntp_remove_config_files: false   # Keep configuration files
```

## Integration with Existing Playbooks

### Use as a Role

```yaml
---
- name: My Infrastructure Playbook
  hosts: all
  become: true
  
  roles:
    # ... other roles ...
    
    - role: ntp_service
      vars:
        ntp_lifecycle_state: deploy
        ntp_servers:
          - server: satellite.example.com
            options: iburst prefer
```

### Use with Tags

```yaml
- name: Configure and Deploy
  hosts: ntp_clients
  become: true
  
  roles:
    - role: ntp_service
      vars:
        ntp_lifecycle_state: deploy
      tags:
        - ntp
        - time
        - infrastructure
```

Then run:
```bash
ansible-playbook site.yml --tags ntp
```

## Validation and Reporting

### Where to Find Reports

1. **Validation Report**: `/var/log/ntp-validation-report.txt` (on each host)
2. **Execution Summary**: `/tmp/ntp-lifecycle-summary-<timestamp>.txt` (on control node)
3. **Patch Summary**: `/var/log/patch-summary-<date>.txt` (security playbooks)
4. **Post-Reboot**: `/var/log/post-reboot-validation-<date>.txt` (reboot playbooks)

### Check Validation Results

```bash
# Via Ansible
ansible ntp_clients -i inventory.yml -m shell -a "cat /var/log/ntp-validation-report.txt"

# Via facts
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -i inventory.yml \
  -e "ntp_phase=validate" \
  -v
```

### Programmatic Access

```yaml
# In your playbooks
- name: Get validation results
  ansible.builtin.debug:
    var: ntp_validation_result

# Result format:
# ntp_validation_result:
#   status: success
#   synchronized: true
#   stratum: 2
#   sources_count: 4
#   time_offset_ms: 23
```

## Troubleshooting

### Issue: Service won't start

```bash
# Check configuration syntax
ssh host "chronyd -p -f /etc/chrony.conf"

# Check service status
ssh host "systemctl status chronyd"

# Check logs
ssh host "journalctl -u chronyd -n 50"
```

### Issue: Not synchronizing

```bash
# Run validation
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l problem-host \
  -e "ntp_phase=validate"

# Check sources
ssh host "chronyc sources -v"

# Force sync
ssh host "chronyc makestep"
```

### Issue: Firewall blocking

```bash
# Check firewall
ssh host "firewall-cmd --list-all"

# Add NTP service
ssh host "firewall-cmd --add-service=ntp --permanent && firewall-cmd --reload"

# Check port
ssh host "ss -ulnp | grep 123"
```

## Security Patching Integration

The repository includes security patching playbooks that complement NTP management:

### Apply Security Patches

```bash
ansible-playbook playbooks/01-critical-security-patching.yml \
  -i inventory.yml \
  --limit ntp_clients
```

### Reboot After Patching

```bash
ansible-playbook playbooks/02-post-patch-reboot.yml \
  -i inventory.yml \
  --limit ntp_clients
```

## Directory Structure

```
.
├── playbooks/
│   ├── 01-critical-security-patching.yml
│   ├── 02-post-patch-reboot.yml
│   ├── ntp-lifecycle-management.yml      # Main playbook
│   ├── ntp-simple-deploy.yml
│   ├── ntp-complete-lifecycle.yml
│   ├── inventory-ntp-example.yml
│   └── README-NTP.md                     # Comprehensive guide
│
└── roles/
    └── ntp_service/
        ├── README.md                      # Role documentation
        ├── defaults/main.yml              # Default variables
        ├── vars/main.yml                  # Internal variables
        ├── meta/main.yml                  # Role metadata
        ├── handlers/main.yml              # Service handlers
        ├── templates/
        │   └── chrony.conf.j2            # Configuration template
        ├── tasks/
        │   ├── main.yml                   # Main orchestration
        │   ├── configure.yml              # Configure phase
        │   ├── deploy.yml                 # Deploy phase
        │   ├── validate.yml               # Validate phase
        │   └── remove.yml                 # Remove phase
        └── molecule/
            └── default/                   # Testing framework
                ├── molecule.yml
                ├── converge.yml
                └── verify.yml
```

## Next Steps

1. **Test in Development**
   ```bash
   ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -l development -e "max_nodes=all"
   ```

2. **Deploy to Production (Limited)**
   ```bash
   ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -l production -e "max_nodes=5"
   ```

3. **Validate Everything**
   ```bash
   ansible-playbook playbooks/ntp-lifecycle-management.yml -i inventory.yml -e "ntp_phase=validate"
   ```

4. **Set Up Monitoring**
   - Schedule regular validation runs
   - Monitor time drift
   - Alert on sync failures

## Support and Maintenance

### Backups

- Location: `/var/backups/chrony/`
- Retention: 30 days (configurable via `ntp_backup_retention_days`)
- Auto-cleanup enabled

### Logging

- Configuration: `/var/log/chrony/`
- Validation reports: `/var/log/ntp-validation-report.txt`
- Execution summaries: `/tmp/ntp-lifecycle-summary-*.txt`

### Updates

To update NTP configuration across fleet:

```bash
# 1. Test configuration changes
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l development \
  -e "ntp_phase=configure" \
  -e "max_nodes=all"

# 2. Deploy to limited production
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l production \
  -e "ntp_phase=deploy" \
  -e "max_nodes=2"

# 3. Validate
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l production \
  -e "ntp_phase=validate"

# 4. Expand deployment
ansible-playbook playbooks/ntp-lifecycle-management.yml \
  -l production \
  -e "ntp_phase=deploy" \
  -e "max_nodes=10"
```

## Best Practices Summary

✅ **DO**:
- Use node limits in production
- Test in development first
- Run validation after changes
- Keep backups enabled
- Use serial execution for critical systems
- Review validation reports

❌ **DON'T**:
- Use `max_nodes=all` in production without testing
- Skip validation phase
- Disable backups
- Use `auto_approve=true` for removal without confirmation
- Ignore validation failures

---

**Enterprise RHEL NTP Lifecycle Management**  
*Complete, safe, and auditable NTP service management*
