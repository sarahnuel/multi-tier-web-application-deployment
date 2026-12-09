# MariaDB Database Server Setup

## Overview

Installed, configured and secured a MariaDB database server to provide persistent data storage for the multi-tier web application.

## Server Information

| Parameter | Details |
|---|---|
| Hostname | db01 |
| IP Address | 192.168.56.15 |
| Database Engine | MariaDB 10.5.29 |
| Port | 3306/TCP |
| Database Name | accounts |

## 1. System Preparation

Updated system packages and installed the EPEL repository.

![System Update](../screenshots/17-database-server-system-update.png.png)

![EPEL Repository](../screenshots/18-database-server-epel-repository.png.png)

## 2. MariaDB Installation

Installed the MariaDB server using the DNF package manager.

![MariaDB Installation](../screenshots/20-mariadb-server-installation.png.png)

## 3. Service Management

Started and enabled MariaDB to ensure automatic startup after system reboot.

Verified that the service was active and running.

![MariaDB Service Status](../screenshots/21-mariadb-service-status.png.png)

## 4. Database Configuration

- Created the accounts database.
- Configured database user privileges.
- Verified successful local database authentication.

![Database Verification](../screenshots/23-mariadb-database-verification.png.png)

## 5. Database Schema Import

Imported the application database schema from the project backup file.

![Database Schema Import](../screenshots/24-mariadb-database-schema-import.png..png)

Verified the imported tables and records.

| Table | Record Count |
|---|---|
| role | 1 |
| user | 10 |
| user_role | 10 |

![Database Data Verification](../screenshots/25-mariadb-data-verification.png.png)

## 6. Firewall and Network Security

Configured a source-specific firewall rule allowing the application server (192.168.56.12) to access MariaDB through TCP port 3306.

![Database Firewall Configuration](../screenshots/26-mariadb-firewall-configuration.png.png)

## 7. Remote Connectivity Verification

- Verified hostname resolution between app01 and db01.
- Successfully tested TCP connectivity on port 3306.
- Installed the MariaDB client on app01.
- Successfully authenticated to the remote accounts database.
- Verified access to all three database tables.

![Remote Database Connectivity](../screenshots/27-mariadb-remote-connectivity-verification.png.png)

![Remote Database Verification](../screenshots/28-mariadb-remote-connectivity-verification.png.png)

## 8. Challenges Encountered

| Challenge | Resolution |
|---|---|
| SQL syntax errors | Corrected SQL statements. |
| Database authentication failure | Reviewed credentials and user privileges. |
| Empty database tables | Imported the application database schema. |
| Missing MariaDB client | Installed the required client on app01. |

## Skills Demonstrated

- Linux system administration
- Database installation and configuration
- SQL and database administration
- Database access management
- Firewall configuration
- Network troubleshooting
- Remote service verification

**Status:** Completed successfully.

[Return to Project Overview](../README.md)
