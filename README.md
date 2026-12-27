Linux Web Server & DNS Administration Lab

"Linux" (https://img.shields.io/badge/Linux-Ubuntu-orange?logo=ubuntu)
"Apache" (https://img.shields.io/badge/Web_Server-Apache-red?logo=apache)
"Nginx" (https://img.shields.io/badge/Web_Server-Nginx-green?logo=nginx)
"DNS" (https://img.shields.io/badge/DNS-BIND9-blue)
"Version Control" (https://img.shields.io/badge/Version_Control-Git%2FGitHub-black?logo=github)

Project Overview

This project demonstrates hands-on Linux system administration and infrastructure management in an Ubuntu virtual machine running on VMware.

The laboratory focuses on deploying and managing two web servers, configuring an internal DNS server, troubleshooting networking services, and managing project configurations through Git and GitHub.

Technologies and Tools

- Ubuntu Linux
- VMware
- Apache2
- Nginx
- BIND9
- DNS utilities (dig, host, nslookup)
- Git and GitHub
- Linux systemd
- Bash and Linux command-line tools

Infrastructure Configuration

1. Apache2 Web Server

- Configured Apache2 to serve a custom website.
- Configured HTTP traffic on port 80.
- Created a custom virtual host configuration.
- Verified service availability.

2. Nginx Web Server

- Configured Nginx to host a separate website.
- Configured Nginx to listen on port 8080.
- Created a separate website directory.
- Tested simultaneous operation with Apache2.

3. BIND9 DNS Administration

Configured an internal DNS server for the domain "lab.test".

DNS Server IP: "192.168.157.129"

Implemented:

- Forward DNS lookup.
- Reverse DNS lookup.
- A records.
- CNAME records.
- MX records.
- PTR records.
- DNS query access restrictions.
- Disabled DNS zone transfers.

4. Linux Storage Management

Practical exercises included:

- Filesystem identification.
- ext4 filesystem management.
- Mount point configuration.
- Persistent mounting using "/etc/fstab".
- Storage verification.

5. Version Control

Used Git and GitHub to:

- Track configuration changes.
- Organise project files.
- Create commits.
- Maintain a remote repository.
- Document project development.

Project Structure

Linux-Web-Server-Lab/
│
├── README.md
│
├── configs/
│   ├── apache2/
│   ├── nginx/
│   └── bind9/
│
├── docs/
│   ├── installation.md
│   ├── configuration.md
│   └── troubleshooting.md
│
└── screenshots/

Configuration Validation

The following commands were used during the laboratory exercises:

sudo apache2ctl configtest
sudo nginx -t
sudo named-checkconf
sudo named-checkzone lab.test /etc/bind/db.lab.test
dig web.lab.test
dig -x 192.168.157.129

Skills Demonstrated

- Linux system administration
- Web server deployment and configuration
- DNS administration
- Networking fundamentals
- IP addressing and name resolution
- Linux storage management
- Service monitoring and troubleshooting
- Git and GitHub version control

Learning Objectives

The purpose of this project is to develop practical Linux administration skills and build a foundation for further learning in Linux engineering, cloud infrastructure and DevOps.

Author

Johnson

Aspiring Linux System Administrator | Cloud Computing Learner

GitHub: "View my repositories" (https://github.com/kukoyijohnson29-art)

---

This is an ongoing hands-on laboratory project. Configurations and documentation are maintained as practical skills develop.
