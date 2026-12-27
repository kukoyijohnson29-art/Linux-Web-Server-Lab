Linux Web Server Lab – Troubleshooting Guide

1. Introduction

This document records troubleshooting activities carried out during the configuration of Apache2, Nginx and BIND9 on Ubuntu Linux.

2. Apache2 and Nginx Port Conflict

Problem:
Both web servers initially attempted to use the same HTTP port.

Solution:

- Configured Apache2 to listen on port 80.
- Configured Nginx to listen on port 8080.
- Restarted the affected services.
- Verified that both services could run simultaneously.

3. DNS Forward Lookup

Problem:
Internal hostnames needed to resolve to their corresponding IP addresses.

Solution:

- Configured the BIND9 forward lookup zone.
- Added A, CNAME and MX records.
- Validated the zone using named-checkzone.
- Tested hostname resolution using dig and host.

4. DNS Reverse Lookup

Problem:
The laboratory required reverse DNS resolution.

Solution:

- Configured the reverse lookup zone.
- Added PTR records for the laboratory server IP.
- Validated the reverse zone.
- Tested reverse resolution.

5. BIND9 Configuration Validation

Problem:
DNS configuration files needed to be checked before applying changes.

Solution:

Used:

sudo named-checkconf
sudo named-checkzone lab.test /etc/bind/db.lab.test
sudo named-checkzone 157.168.192.in-addr.arpa /etc/bind/db.192.168.157

All three checks were used to validate configuration and zone files.

6. Linux Storage Management

Problem:
Additional storage needed to be mounted and made available within the Linux environment.

Solution:

- Practised filesystem identification.
- Worked with ext4 filesystems.
- Configured mount points.
- Tested persistent mounting through /etc/fstab.
- Verified mounted filesystems.

7. Git and GitHub Version Control

Problem:
The local project needed to be connected to its remote GitHub repository.

Solution:

- Initialised and managed the Git repository.
- Added project files.
- Created commits.
- Configured the remote repository.
- Pushed changes to the main branch.

8. Lessons Learned

This project strengthened practical knowledge of:

- Linux service management.
- Web server configuration.
- DNS administration.
- Network troubleshooting.
- Linux storage management.
- Configuration validation.
- Git and GitHub version control.

9. Conclusion

Troubleshooting these issues provided practical experience in identifying configuration problems, applying solutions and validating Linux infrastructure services.
