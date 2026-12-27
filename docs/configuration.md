Linux Web Server Lab – Configuration Guide

1. Project Overview

This project demonstrates the configuration and management of multiple Linux server services using Ubuntu Linux in a VMware virtualised environment.

The laboratory includes Apache2, Nginx and BIND9.

2. Apache2 Web Server Configuration

Apache2 was configured to serve a custom website on port 80.

Configuration file:
"/etc/apache2/sites-available/apache2-lab.conf"

Project backup:
"configs/apache2/apache2-lab.conf"

Key activities:

- Configured a custom Apache2 virtual host.
- Created a custom website index page.
- Configured Apache2 to listen on port 80.
- Tested Apache2 service availability.

3. Nginx Web Server Configuration

Nginx was configured to serve a separate website on port 8080.

Project configuration backup:
"configs/nginx/nginx-lab"

Key activities:

- Configured a custom Nginx server block.
- Created a separate website directory.
- Configured Nginx to listen on port 8080.
- Tested the Nginx service.

4. BIND9 DNS Server Configuration

BIND9 was installed and configured as the primary DNS server for the internal domain "lab.test".

Server IP: "192.168.157.129"

Forward DNS Configuration

Configuration file: "db.lab.test"

DNS records configured:

Hostname| Record| IP / Target
ns1.lab.test| A| 192.168.157.129
web.lab.test| A| 192.168.157.129
company.lab.test| A| 192.168.157.129
portal.lab.test| CNAME| web.lab.test
mail.lab.test| A| 192.168.157.129
lab.test| MX| mail.lab.test

Reverse DNS Configuration

Configuration file: "db.192.168.157"

Configured PTR records for the server IP address, mapping it to the DNS server and hosted internal services.

DNS Security and Access

- Restricted DNS queries to localhost and the laboratory subnet.
- Restricted recursive queries to localhost and the laboratory subnet.
- Disabled zone transfers.

5. DNS Testing and Validation

The following tools were used during testing:

- "named-checkconf" – validates BIND9 configuration syntax.
- "named-checkzone" – validates DNS zone files.
- "dig" – tests DNS queries.
- "host" – performs DNS lookups.

Forward and reverse DNS resolution were tested within the laboratory.

6. Service Management

Linux systemd was used to manage the server services.

Examples:

sudo systemctl status apache2
sudo systemctl status nginx
sudo systemctl status bind9

7. Conclusion

This laboratory demonstrates practical experience in Linux web server administration, virtual hosting, DNS configuration, networking, service management and infrastructure troubleshooting.
