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

## Setup Guides

1. [Infrastructure setup](documentation/01-infrastructure-setup.md)
2. [MariaDB database setup](documentation/02-mariadb-setup.md)
3. [Memcached server setup](documentation/03-memcached-setup.md)
4. [RabbitMQ setup](documentation/04-rabbitmq-setup.md)

## Project Status

The deployment is in progress.

- Provisioned and verified five Linux virtual machines using Vagrant and VirtualBox.
- Configured MariaDB, imported the application database schema, and verified remote database connectivity.
- Resolved a Memcached bind error on `mc01` and verified connectivity from `app01`.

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

[View MariaDB data verification screenshot](screenshots/25-mariadb-data-verification.png.png)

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

![Database Schema Import](screenshots/24-mariadb-database-schema-import.png..png)


### Database Data Verification

Successfully verified the imported application data using SQL COUNT queries.

The verification confirmed:

- User table: 10 records
- Role table: 1 record
- User_role table: 10 records

This demonstrates practical experience in database initialization, SQL queries and data validation without exposing sensitive user information.

![MariaDB Data Verification](screenshots/25-mariadb-data-verification.png.png)


### Database Firewall Configuration

Configured the firewalld service to allow MariaDB connections on TCP port 3306 specifically from the application server (app01).

Implemented a permanent source-specific firewall rule and successfully verified the configuration.

This demonstrates practical experience in network security, firewall management and restricted service access.

![MariaDB Firewall Configuration](screenshots/26-mariadb-firewall-configuration.png.png)


### Remote Database Connectivity Testing

Successfully established remote database connectivity between the application server (app01) and the database server (db01).

The following tasks were completed:

- Verified hostname resolution between virtual machines.
- Tested TCP connectivity on port 3306.
- Installed the MariaDB client on the application server.
- Successfully authenticated to the remote database.
- Verified access to the role, user and user_role tables.

![Remote Database Connectivity](screenshots/27-mariadb-remote-connectivity-verification.png.png)

**Result:** MariaDB server configuration, database initialization and remote connectivity testing successfully completed.

## Challenges Encountered and Troubleshooting

During the deployment of this multi-tier infrastructure, I encountered several technical challenges that strengthened my troubleshooting, system administration and problem-solving skills.

### 1. Vagrant SSH Connection Timeout

**Challenge:** Virtual machines experienced SSH connection timeouts during startup.

**Troubleshooting and Resolution:**
- Checked virtual machine status.
- Investigated VirtualBox boot and resource allocation issues.
- Reduced virtual CPU allocation from two CPUs to one.
- Successfully established SSH connections.

**Lesson Learned:** Understanding virtual machine resource allocation and boot behaviour is important when troubleshooting infrastructure connectivity.

### 2. Incorrect Vagrant Working Directory

**Challenge:** Vagrant could not locate the required virtual machine.

**Resolution:**
- Used `vagrant global-status` to identify the correct project directory.
- Navigated to the appropriate directory.
- Successfully established an SSH connection.

**Lesson Learned:** Understanding working directories and execution environments is essential when managing infrastructure.

### 3. Incorrect Command Execution Environment

**Challenge:** The Vagrant command returned a command-not-found error when executed inside a Linux virtual machine.

**Resolution:** Returned to the Windows Git Bash terminal and executed the command from the host environment.

**Lesson Learned:** Understanding the difference between host and guest operating systems is essential in virtualized environments.

### 4. MariaDB SQL Syntax and Authentication Errors

**Challenge:** SQL syntax errors and authentication failures occurred during database configuration.

**Resolution:**
- Reviewed and corrected SQL statements.
- Verified database credentials and user privileges.
- Successfully authenticated to the database.

**Lesson Learned:** Accurate SQL syntax and proper database access management are essential for reliable database administration.

### 5. Empty Application Database

**Challenge:** The accounts database was successfully created but contained no tables.

**Resolution:**
- Located the application database backup file.
- Imported the database schema.
- Verified the role, user and user_role tables.
- Confirmed that the imported records were available.

**Lesson Learned:** Database creation and database initialization are separate processes that require independent verification.

### 6. Database Firewall and Network Configuration

**Challenge:** The application server required controlled network access to the database server.

**Resolution:**
- Verified database listening port 3306.
- Confirmed hostname resolution.
- Configured a source-specific firewall rule for the application server.
- Successfully tested TCP connectivity.

**Lesson Learned:** Service availability, network connectivity and firewall permissions must be verified independently.

### 7. Missing MariaDB Client

**Challenge:** The MariaDB command was unavailable on the application server during remote database testing.

**Resolution:**
- Installed the MariaDB client using `dnf install mariadb -y`.
- Verified the installed client version.
- Successfully authenticated to the remote database.
- Confirmed access to the application database tables.

**Lesson Learned:** Successful network connectivity does not necessarily guarantee application-level connectivity. Required client software and authentication must also be verified.

### 8. GitHub Documentation Issues

**Challenge:** Some screenshots failed to display correctly because of incorrect image paths and duplicate file extensions.

**Resolution:**
- Verified uploaded filenames.
- Corrected Markdown image references.
- Updated and committed the documentation.

**Lesson Learned:** Accurate file naming, repository organization and technical documentation are important aspects of DevOps workflows.

## Skills Developed Through Troubleshooting

- Linux system administration
- Virtual machine management
- Infrastructure troubleshooting
- SSH connectivity troubleshooting
- Database administration
- SQL debugging
- Network connectivity testing
- Firewall configuration
- Package and dependency management
- Root cause investigation
- GitHub repository management
- Technical documentation


