# Virtual Machine Infrastructure Setup

## Overview

Provisioned a multi-tier virtual infrastructure using Vagrant and Oracle VirtualBox to support the deployment of a Java-based web application.

## Technologies Used

- Vagrant
- Oracle VirtualBox
- Linux
- Git Bash
- SSH

## 1. Virtual Machine Architecture

The infrastructure consists of five virtual machines, each responsible for a specific application service.

| Server | Responsibility |
|---|---|
| web01 | Nginx web server |
| app01 | Tomcat application server |
| db01 | MariaDB database server |
| mc01 | Memcached caching server |
| rmq01 | RabbitMQ message broker |

## 2. Vagrantfile Configuration

Configured the virtual machines, network settings and resource allocation using the Vagrantfile.

![Vagrant Configuration](../screenshots/01-Vagrantfile-configuration.png.png)

![Additional Vagrant Configuration](../screenshots/02-Vagrantfile-configuration.png.png)

## 3. Virtual Machine Provisioning

Provisioned the virtual machines using:

```bash
vagrant up
```

Verified their operational status using:

```bash
vagrant status
```

![Virtual Machine Status](../screenshots/03-vagrant-status.png.png)

## 4. SSH Connectivity Verification

Verified SSH access to the virtual machines from the host environment.

![Virtual Machine SSH Access](../screenshots/04-virtual-machine-ssh-access.png.png)

### Web Server (web01)

![Web Server SSH](../screenshots/05-successful-ubuntu-webserver-ssh-login.jpg.png)

### Memcached Server (mc01)

![Memcached Server SSH](../screenshots/06-successful-memched-server-ssh-login.jpg.png)

### RabbitMQ Server (rmq01)

![RabbitMQ Server SSH](../screenshots/07-successful%20RabbitMQ-server-ssh-login.jpg.png)

### Application Server (app01)

![Application Server SSH](../screenshots/08-successful-Tomcat-application-server-ssh-login.jpg.png)

### Database Server (db01)

![Database Server SSH](../screenshots/09-successful-database-server-ssh-login.jpg.png)

## 5. Final Infrastructure Verification

Successfully verified that all five virtual machines were running.

![Running Virtual Machines](../screenshots/10-all-five-virtual-machine-running.jpg.png)

## Skills Demonstrated

- Infrastructure provisioning
- Virtual machine management
- Network configuration
- Linux administration
- SSH connectivity
- Infrastructure verification

**Status:** Completed successfully.

[Return to Project Overview](../README.md)
