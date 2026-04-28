# Fortigate Backup Automation (Ansible)

This project automates weekly backup of Fortigate router configuration using Ansible.

## Features
- Automated backup of router configuration via SCP
- Timestamped backup files
- Scheduled execution via cron
- Basic failure handling

## Requirements
- Ansible 2.9+
- SSH access to router/device

## Usage

```bash
ansible-playbook -i inventory.ini ansible-fortigate-playbook.yml
Create action in cron: /etc/cron.d/fortigate-backup-cron
0 18 * * 5 ansible-playbook /path/to/playbook.yml

## Security Note

This project does not include real credentials or production data.
All sensitive values must be provided via external configuration or vau
