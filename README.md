HEAD
# Ansible Webserver Project

## Overview

This project uses **Ansible** to automatically configure and deploy
**Nginx** on multiple Linux nodes using a clean role-based structure.\
It includes **tasks**, **handlers**, **templates**, and **variables** to
ensure a professional, reusable automation setup.

------------------------------------------------------------------------

## Project Structure

    webserver_project/
    │
    ├── ansible.cfg
    ├── inventory.ini
    ├── playbook.yml
    ├── README.md
    └── roles/
        └── webserver/
            ├── tasks/
            │   └── main.yml
            ├── handlers/
            │   └── main.yml
            ├── templates/
            │   └── index.html.j2
            └── vars/
                └── main.yml

------------------------------------------------------------------------

## What This Project Does

### 1. Installs Nginx

The role installs the latest Nginx package on all target nodes.

### 2. Starts & Enables the Service

Nginx is started and enabled to run automatically on system boot.

### 3. Deploys a Custom Web Page

A template file (`index.html.j2`) is pushed to the Nginx document root.\
You can customize this page easily using variables.

### 4. Uses Handlers

If the web template changes, a handler automatically restarts Nginx.

### 5. Includes Dummy Debug Task

A simple debug message demonstrates how to output text during execution.

------------------------------------------------------------------------

## Key Files

### **playbook.yml**

Runs the `webserver` role on all nodes in the `webservers` inventory
group.

### **ansible.cfg**

Defines: - inventory path\
- remote user\
- SSH key path\
- host key checking\
- forks\
- timeout\
- roles path

### **inventory.ini**

Contains all nodes:

    [webservers]
    node1
    node2

### **roles/webserver/tasks/main.yml**

Main automation steps (install nginx, copy template, etc.)

### **roles/webserver/templates/index.html.j2**

Custom HTML page template deployed to nodes.

### **roles/webserver/handlers/main.yml**

Restarts Nginx when notified.

------------------------------------------------------------------------

## How to Run the Project

1.  Navigate to project directory:

    cd webserver_project

2.  Run syntax check:

```{=html}

    ansible-playbook playbook.yml --syntax-check

3.  Execute playbook:

    ansible-playbook playbook.yml

4.  Test your deployment:

    curl http://node1
    curl http://node2

Or open in browser using node IPs.

------------------------------------------------------------------------

## Requirements

-   CentOS / Rocky / RHEL nodes\
-   Ansible installed on control node\
-   SSH key-based authentication\
-   Python installed on managed nodes

------------------------------------------------------------------------

## Result

After running the playbook, each node will have: - Nginx installed\
- Nginx service running\
- Custom homepage deployed\
- Automatic restart on template changes

------------------------------------------------------------------------

## Author

Automation project created for training and DevOps practice.
=======
# ansible-webserver-project
A full Ansible automation project that deploys and configures Nginx on multiple nodes using roles, templates, handlers, and a custom inventory. Includes SSH setup and server provisioning.
a6bd127a149081796335e925de243b25aa22fb7a
