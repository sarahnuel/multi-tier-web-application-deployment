# Multi-Tier Web Application Deployment

## Project Overview

This hands-on DevOps project focuses on deploying a multi-tier web application in a local virtualized enviroment.

## Project Objectives
- Provision virtual machines.
- Configure Linux servers.
- Deploy application and database service.
- Develop practical infrastructure troubleshooting skills.

## Tools and Technologies
- Vagrant
- VirtualBox
- Linux
- MySQL
- RabbitMQ
- Memcached
- Apache Tomcat
- Nginx
- Git and GitHub

## Project Status

in progress

## Author

Sarah Emmanuel

## Milestone 1: Infrastructure Setup and Verification

**Status** Completed 

Successfully launched and verified five Linux virtual machine using vagrant and VirtualBox

### Infrastructure Component

| Virtual Machine | Intended Service | VM Status |
|---|---|---|
| db01 | MySQL Database | Running |
| mc01 | Memcached | Running |
| rmq01 | RabbitMQ | Running |
| app01 | Apache Tomcat | Running |
| web01 | Ngnix | Running |

### Implementation Achievements

- successfully downloaded and installed the required operating system images.
- launched five virtual machines in a local virtualized environment.
- Established SSH connections to Linux servers.
- Obtained administrative privileges using sudo.
- Verified all five virtual machines using the vagrant status command.

### Challenges and Troubleshooting

During infrastructure setup, i encountered SSL/TLS connection failures and Vagrant box downloads.

I used curl to diagnose HTTPS connectivity and downloaded the required CentOS Stream 9 box separately using:

```bash
curl -I https://www.google.com
vagrant box add generic/centos9s --provider virtualbox
vagrant up
vagrant status
```

After resuming the interrupted downloads, i successfully launched all five machines.

### Skills Demonstrated 

- Linux Administration
- Virtualization
- Vagrant and VirtuaBox
- SSH Connectivity
- Network Troubleshooting
- Infrastructure Management

### Current Project Status 

Infrastructure setup is complete. Service configuration, application deployment and end-to-end testing are in progress.

### Project Acknowledgement 

This project is base on guided VProfile DevOps course. This repository documents my practicals implementation, troubleshooting experience and technical learning. 
|  
Sarah Emmanuel
