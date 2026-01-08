# Ansible Practice – Beginner to Advanced

This repository contains my hands-on Ansible learning journey, covering
basic to advanced real-world DevOps automation.

## Topics Covered
- Ansible inventory & ad-hoc commands
- Playbooks, variables, facts & conditionals
- Handlers, templates (Jinja2) & file management
- Roles with best-practice directory structure
- Advanced concepts: loops, tags, blocks & rescue
- Ansible Vault for secrets management
- AWS EC2 Dynamic Inventory
- Python virtual environments (PEP 668 safe setup)

## Environment
- Local Ansible control node
- AWS EC2 (Ubuntu)
- Key-based SSH authentication

## How to Use
1. Configure inventory or AWS dynamic inventory
2. Install required collections:
   ```bash
   ansible-galaxy collection install amazon.aws

