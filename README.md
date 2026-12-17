# Ansible WordPress Deployment

## Project description
Automated installation and configuration of WordPress on Debian 12 using Ansible.

## Technologies
- Ubuntu Server 22.04
- Debian 12
- Ansible 2.15
- Apache2
- MariaDB
- PHP
- WordPress

## Project structure
- ansible.cfg - Ansible configuration
- inventory/ - Server inventory
- playbook.yml - Main playbook
- vars/ - Project variables
- logs/ - Execution logs

## Deployment
Run the playbook:

ansible-playbook -i inventory/hosts.yml playbook.yml

## Result
WordPress successfully installed and accessible through a web browser.
