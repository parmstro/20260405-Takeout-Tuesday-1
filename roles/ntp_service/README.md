# NTP Service Role

Enterprise lifecycle management role for NTP/Chrony service on RHEL systems.

## Description

This role manages the complete lifecycle of the NTP service (chrony) on RHEL-based systems using a four-phase enterprise lifecycle model:

1. **Configure** - Prepare configuration files and templates
2. **Deploy** - Install packages and apply configurations
3. **Validate** - Verify service health and time synchronization
4. **Remove** - Clean uninstall and configuration removal

## Requirements

- Ansible Core >= 2.14
- RHEL/CentOS 8.x, 9.x, or 10.x
- Root or sudo privileges

## Role Variables

### Required Variables

None - all variables have sensible defaults.

### Optional Variables

```yaml
# Lifecycle state (configure, deploy, validate, remove)
ntp_lifecycle_state: deploy

# NTP service implementation
ntp_service_name: chronyd
ntp_package_name: chrony
ntp_config_file: /etc/chrony.conf

# Time servers (RHEL default pool)
ntp_servers:
  - server: 0.rhel.pool.ntp.org
    options: iburst
  - server: 1.rhel.pool.ntp.org
    options: iburst
  - server: 2.rhel.pool.ntp.org
    options: iburst
  - server: 3.rhel.pool.ntp.org
    options: iburst

# Allow NTP client access from these networks
ntp_allow_networks:
  - 127.0.0.1/32

# Chrony drift file location
ntp_driftfile: /var/lib/chrony/drift

# Chrony log directory
ntp_logdir: /var/log/chrony

# Enable/disable service
ntp_service_enabled: true
ntp_service_state: started

# Firewall management
ntp_manage_firewall: true
ntp_firewall_zone: public

# Backup configuration before changes
ntp_backup_config: true

# Validation settings
ntp_validate_sync_threshold: 1000  # milliseconds
ntp_validate_sources_min: 1
ntp_validate_retry_count: 3
ntp_validate_retry_delay: 10
```

## Dependencies

None.

## Example Playbooks

### Deploy NTP Service

```yaml
---
- name: Deploy NTP service
  hosts: ntp_clients
  become: true
  roles:
    - role: ntp_service
      vars:
        ntp_lifecycle_state: deploy
        ntp_servers:
          - server: time.example.com
            options: iburst prefer
          - server: 0.rhel.pool.ntp.org
            options: iburst
```

### Configure Only (No Package Installation)

```yaml
---
- name: Configure NTP service
  hosts: ntp_clients
  become: true
  roles:
    - role: ntp_service
      vars:
        ntp_lifecycle_state: configure
```

### Validate NTP Synchronization

```yaml
---
- name: Validate NTP service
  hosts: ntp_clients
  become: true
  roles:
    - role: ntp_service
      vars:
        ntp_lifecycle_state: validate
```

### Remove NTP Service

```yaml
---
- name: Remove NTP service
  hosts: ntp_clients
  become: true
  roles:
    - role: ntp_service
      vars:
        ntp_lifecycle_state: remove
```

### Complete Lifecycle Example

```yaml
---
- name: NTP Service Lifecycle Management
  hosts: "{{ target_hosts | default('ntp_clients') }}"
  become: true
  vars:
    lifecycle_phase: "{{ ntp_phase | default('deploy') }}"
  
  roles:
    - role: ntp_service
      vars:
        ntp_lifecycle_state: "{{ lifecycle_phase }}"
```

Run with: `ansible-playbook ntp-lifecycle.yml -e "ntp_phase=deploy"`

## Lifecycle States

### configure
- Creates configuration files from templates
- Does NOT install packages or start services
- Validates configuration syntax
- Backs up existing configuration

### deploy
- Runs configure phase
- Installs chrony package
- Applies configuration
- Enables and starts service
- Configures firewall (if enabled)
- Runs validation checks

### validate
- Checks service status
- Verifies time synchronization
- Validates NTP sources availability
- Tests time offset within threshold
- Generates validation report

### remove
- Stops and disables service
- Removes firewall rules
- Backs up configuration
- Removes package
- Cleans up configuration files (optional)

## Tags

- `ntp-configure` - Configuration tasks only
- `ntp-deploy` - Deployment tasks
- `ntp-validate` - Validation tasks
- `ntp-remove` - Removal tasks
- `ntp-firewall` - Firewall configuration
- `ntp-backup` - Backup tasks

## Return Values

The role sets the following facts:

```yaml
ntp_validation_result:
  status: "success" | "failed"
  synchronized: true | false
  sources_count: <number>
  time_offset_ms: <milliseconds>
  validation_timestamp: <ISO8601>
```

## License

MIT

## Author Information

Created for enterprise RHEL environments.
