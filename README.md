# ansible-server-setup

Ansible playbooks for automated configuration management and deployment of SmartDiag on AWS EC2 (Ubuntu 22.04).

## What it does

| Role | Tasks |
|------|-------|
| `common` | System update, Docker install, AWS CLI, UFW firewall, timezone |
| `app` | Pull Docker image from GHCR, download model from S3, run container, health check |

## Usage

```bash
# Install Ansible
pip install ansible

# Test connectivity
ansible app_servers -i inventory/hosts.ini -m ping

# Dry run (check mode)
ansible-playbook site.yml -i inventory/hosts.ini --check

# Deploy
ansible-playbook site.yml -i inventory/hosts.ini
```

## Roles

### common
- Installs Docker, AWS CLI, system packages
- Configures UFW firewall (allow 22, 8000 — deny all else)
- Idempotent — safe to re-run

### app
- Pulls latest image from GitHub Container Registry
- Downloads `model.pkl` from S3 artifact bucket
- Runs container with `restart_policy: always`
- Waits for `/health` endpoint before finishing
