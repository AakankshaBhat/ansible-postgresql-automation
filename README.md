# Ansible PostgreSQL Automation

## Project Overview

This project automates PostgreSQL installation, configuration, and basic provisioning on an Ubuntu Server using Ansible.

I built it to practise role-based automation, manage PostgreSQL configuration through variables, secure credentials with Ansible Vault, and perform basic database health checks.

## Architecture

- **Control Node:** macOS
- **Managed Node:** Ubuntu Server VM
- **Database:** PostgreSQL
- **Automation:** Ansible
- **Connection:** SSH

## Features

- Installs PostgreSQL and required packages.
- Configures `max_connections` and `shared_buffers`.
- Creates an application database (`app_db`) and user (`app_user`).
- Grants database-level privileges to the application user.
- Stores credentials securely using Ansible Vault.
- Checks cluster status and connection readiness.
- Runs SQL connectivity and configuration checks.
- Uses reusable Ansible roles and handlers.

## Project Structure

```text
ansible-postgres-automation/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   ├── hosts.ini.example
│   └── group_vars/
│       └── postgres_servers/
│           ├── vars.yml
│           └── vault.yml
├── playbooks/
│   ├── site.yml
│   ├── install_postgres.yml
│   ├── configure_postgres.yml
│   ├── provision_db.yml
│   └── healthcheck.yml
└── roles/
    ├── postgres_install/
    ├── postgres_config/
    ├── postgres_provision/
    └── postgres_healthcheck/
```

## Prerequisites

- Ansible installed on the control node.
- Ubuntu Server with SSH access.
- `community.postgresql` collection.

Install the collection:

```bash
ansible-galaxy collection install community.postgresql
```

## Configuration

Update `inventory/hosts.ini` with your Ubuntu server details.

PostgreSQL settings and application details are maintained in:

`inventory/group_vars/postgres_servers/vars.yml`

Database credentials are stored in the encrypted `vault.yml` file. The Vault password file is kept locally and excluded from Git.

## Running the Playbooks

Run the complete deployment:

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass -K
```

Run health checks independently:

```bash
ansible-playbook playbooks/healthcheck.yml -K
```

## Validation

The deployment was tested by verifying:

- PostgreSQL cluster status.
- Connection readiness using `pg_isready`.
- SQL connectivity using `SELECT 1`.
- Configured PostgreSQL parameters.
- Application database and user creation.

The complete playbook was also executed multiple times to verify idempotency. A subsequent run completed with:

```text
ok=20
changed=0
unreachable=0
failed=0
```

## What I Learned

- Managing inventory with Ansible
- Writing YAML-based configuration
- Building playbooks and reusable roles
- Using group variables
- Protecting credentials with Ansible Vault
- Variable-driven PostgreSQL provisioning
- Privilege escalation
- Managing PostgreSQL configuration
- Provisioning PostgreSQL databases and roles
- Using Ansible handlers
- Automating PostgreSQL health checks
- Validating results with SQL
- Writing idempotent automation
- Working with Git branches and pull requests


## Future Improvements

- Application-specific database health checks.
- Backup and recovery automation.
- PostgreSQL high availability.
- Prometheus and Grafana monitoring.
- PostgreSQL deployment on Kubernetes.

## Project Status

**Completed:** Single-node PostgreSQL installation, configuration, provisioning, credential management, and basic instance-level health checks using Ansible.
