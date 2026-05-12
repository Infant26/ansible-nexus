# ansible-nexus

Ansible playbook structure for installing Nexus Repository Manager on Linux servers.

## Repository structure

- `main.yml` - Parent playbook that imports child playbooks.
- `playbooks/nexus_db.yml` - Database configuration tasks.
- `playbooks/nexus_install.yml` - Nexus installation tasks.
- `playbooks/nexus_config.yml` - Nexus configuration and service tasks.
- `group_vars/all.yml` - Shared variables for install directory, DB settings, and Nexus version.
- `inventory/hosts.ini` - Example inventory for Nexus servers.
- `templates/` - Systemd service and Nexus properties templates.
- `ansible.cfg` - Ansible configuration file.

## Usage

1. Update `inventory/hosts.ini` with your Nexus server host(s).
2. Update `group_vars/all.yml` with your Nexus installation path, database details, and download checksum.
3. Run the playbook:

```bash
ansible-playbook main.yml
```

## Notes

- The playbooks currently include a placeholder for DB connection setup.
- Update `nexus_download_checksum` with the actual SHA256 checksum for the Nexus archive.
- The systemd service template installs Nexus as a service named `nexus`.
