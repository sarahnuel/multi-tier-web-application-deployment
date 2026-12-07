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

## Database Server Setup (MariaDB)

### Database Configuration and Verification

Successfully installed and configured MariaDB on the db01 virtual machine.

The following tasks were completed:

- Installed MariaDB using the DNF package manager.
- Started and enabled the MariaDB service.
- Created the accounts database.
- Configured local and remote user privileges.
- Resolved SQL syntax and authentication errors.
- Successfully authenticated as the database user.
- Verified database creation using the SHOW DATABASES command.

### Verification Screenshot

![MariaDB Database Verification](screenshots/23-mariadb-database-verification.png)

### Skills Demonstrated

- Linux server administration
- Database administration
- SQL commands
- User authentication and access control
- Service management
- Infrastructure troubleshooting

**Status:** Database creation and local authentication successfully verified. Database schema import and remote connectivity testing are pending.

### Current Project Status 

Infrastructure setup is complete. Service configuration, application deployment and end-to-end testing are in progress.

### Project Acknowledgement 

This project is base on guided VProfile DevOps course. This repository documents my practicals implementation, troubleshooting experience and technical learning. 

Sarah Emmanuel

### Database Schema Import

Successfully imported the VProfile application database schema into the accounts database on the db01 virtual machine.

Verified the database structure using the SHOW TABLES command, which confirmed the creation of three tables:

- role
- user
- user_role

This milestone demonstrates practical experience in SQL file imports, database initialization and schema verification.

![Database Schema Import](screenshots/24-mariadb-database-schema-import.png)


### Database Data Verification

Successfully verified the imported application data using SQL COUNT queries.

The verification confirmed:

- User table: 10 records
- Role table: 1 record
- User_role table: 10 records

This demonstrates practical experience in database initialization, SQL queries and data validation without exposing sensitive user information.

![MariaDB Data Verification](screenshots/25-mariadb-data-verification.png)


### Database Firewall Configuration

Configured the firewalld service to allow MariaDB connections on TCP port 3306 specifically from the application server (app01).

Implemented a permanent source-specific firewall rule and successfully verified the configuration.

This demonstrates practical experience in network security, firewall management and restricted service access.

![MariaDB Firewall Configuration](screenshots/26-mariadb-firewall-configuration.png)


### Remote Database Connectivity Testing

Successfully established remote database connectivity between the application server (app01) and the database server (db01).

The following tasks were completed:

- Verified hostname resolution between virtual machines.
- Tested TCP connectivity on port 3306.
- Installed the MariaDB client on the application server.
- Successfully authenticated to the remote database.
- Verified access to the role, user and user_role tables.

![Remote Database Connectivity](screenshots/27-mariadb-remote-connectivity-verification.png)

**Result:** MariaDB server configuration, database initialization and remote connectivity testing successfully completed.


