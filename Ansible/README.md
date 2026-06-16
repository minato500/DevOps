# Ansible

Ansible is a Configuration Management tool, A configuration management is a process for maintaining computer systems, servers, and software in a desired, consistent state. It is a way to make sure that a system performs as it is expected to as changes are made over time.

# Why Configuration Management

- Provisioning
- Application Deployment
- Orchestration
- Uptime and Site Reliability

## Common Configuration Management tools

- Chef
- Ansible
- Saltstack
- Puppet

## What is Ansible

Radically simple opensource It automation engine

**Ansible automation:**

- Configuration Management
- Provisioning
- Application Deployment
- Orchestration

It is simple as human readable and no special code skills needed and tasks executed in order. Powerful for App deployment, provisioning, orchestration and agentless as it uses the OpenSSH to connect securely to the managed nodes. More importantly it is efficient, opensource and flexible

## How Ansible works

![image](ansible.png)

### Ansible Terminology

- **Control node:** Any machine with ansible installed
- **Managed nodes:** The network devices (servers) we manage with the ansible
- **Inventory:** A list of managed nodes. An inventory file is also sometimes called a `hostfile`
- **Module:** The units of code Ansible executes. Each modules has a particular functionality
- **Task:** The units of action in Ansible
- **Playbook:** Ordered lists of tasks

## Setup Ansible Server

1. Setup EC2 instance
2. Setup hostname
3. Create ansadmin user
4. Add user to sudoers file
5. Generate ssh keys
6. Enable password based login
7. Install ansible

## Setup managed nodes

1. Setup EC2 instance
2. Setup hostname
3. Create ansadmin user
4. Add user to sudoers file
5. Generate ssh keys
6. Enable password based login
7. Install ansible

## Adding managed nodes to ansible

1. Add server to inventory file
2. Copy public ssh keys on the managed nodes
3. Do a ping test

## Ansible Components

- /etc/ansible/ansible.cfg
- Inventory / Hosts
- Tasks
- Playbooks
- Modules

## Ansible basics

- All ansible commands starts with `ansible`
- Ansible default configuration file exists under /etc/ansible/ansible.cfg
- Default inventory file available under /etc/ansible/hosts
- Managed nodes information should be available in inventory file

## Ansible Ad-hoc commands

An Ansible ad-hoc command is a quick, one-liner task executed using the ansible command line utility to perform immediate actions on one or more managed nodes without repeat

- ping: ansible all -m ping
- command: ansible all -m command -a "uptime"
- stat: ansible all -m stat -a "path=/home/ansible/testfile"
- yum: ansible all -m yum -a "name=git" -b
- user: ansible all -m user -a "name=minato500" -b
- setup: ansible all -m setup

## What is inventory

- Ansible works against multiple managed nodes or `hosts` in your infrastructure at the same time, using a lists known as inventory
- Inventory file is a collection of hosts(nodes) which are managed by ansible control node
- Hosts information can be defined in following ways

1. Default location: /etc/ansible/hosts
2. Use -i option: ansible -i my_hosts

## Configuration file

Changes can be made and used in a configuration file which will be processed in the following order:

1. ANSIBLE_CONFIG (an environment variable)
2. ansible.cfg (in the current directory)
3. .ansible.cfg (in the home directory)
4. /etc/ansible/ansible.cfg