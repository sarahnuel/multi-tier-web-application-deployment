# Memcached Server Setup

## Overview

Installed and configured Memcached to provide an in-memory caching layer, reduce database workload and improve application performance.

## Server Information

| Parameter | Details |
|---|---|
| Hostname | mc01 |
| IP Address | 192.168.56.14 |
| Port | 11211/TCP |
| Cache Size | 64 MB |
| Maximum Connections | 1024 |

## 1. Installation and Service Management

- Updated system packages.
- Installed the EPEL repository.
- Installed Memcached using DNF.
- Configured the service to start automatically.

## 2. Service Startup Troubleshooting

Memcached initially failed to start with the following error:

`bind(): Cannot assign requested address`

![Memcached Startup Error](../screenshots/29-memcached-service-startup-error.png.png)

Investigated the issue using service logs, network interface information and the Memcached configuration file.

The original configuration included an IPv6 loopback address that appeared unavailable on the server.

Backed up the configuration file and updated the listening addresses:

```bash
OPTIONS="-l 127.0.0.1,192.168.56.14 -U 0"
```

Successfully restarted the service and verified its running status.

![Memcached Service Running](../screenshots/30-memcached-service-startup-resolved.png.png)

## 3. Firewall and Network Security

- Disabled UDP communication.
- Verified TCP listening addresses.
- Configured a source-specific firewall rule.
- Restricted remote access to app01 (192.168.56.12) through port 11211.

![Memcached Firewall Configuration](../screenshots/31-memcached-firewall-configuration.png.png)

## 4. Remote Connectivity and Functionality Testing

Verified hostname resolution and TCP connectivity from the application server.

Installed Netcat on app01 to test cache storage and retrieval.

Successfully stored and retrieved a test value from the remote Memcached server.

![Memcached Functionality Test](../screenshots/32-memcached-remote-functionality-test.png.png)

## 5. Challenges Encountered

| Challenge | Resolution |
|---|---|
| Memcached startup failure | Corrected listening addresses and restarted the service. |
| Missing Netcat utility | Installed nmap-ncat on app01. |

## Skills Demonstrated

- Linux service management
- Service log analysis
- Configuration file management
- Infrastructure troubleshooting
- Firewall security
- Network connectivity testing
- Remote cache functionality verification

**Status:** Completed successfully.

[Return to Project Overview](../README.md)
