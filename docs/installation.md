# Linux Web Server Lab – Installation Guide

## 1. Project Overview

This project demonstrates practical Linux system administration skills through the installation and configuration of web servers and DNS services in a virtualised Linux environment.

## 2. Laboratory Environment

- Virtualisation Platform: VMware
- Operating System: Ubuntu Linux
- Web Servers: Apache2 and Nginx
- DNS Server: BIND9
- DNS Testing Tools: dig, host, nslookup
- Version Control: Git and GitHub

## 3. Software Installation

Update the Linux package repository:

```bash
sudo apt update

How To Installion 
install Apache2
sudo apt-get install apache2 -y

install Nginx
sudo apt-get install nginx -y

install BIND9 and DNS utilities
sudo apt-get install bind9 bind9-utils dnsutils -y

install git 
sudo apt-get install git

4. verify installion
check Apache2
sudo systemctl status apache2

check nginx
sudo systemctl status nginx

check
sudo systemctl status bind9

check 
sudo systemctl status git

### Step 2: Save the document

In Nano:

1. Press `CTRL + O`.
2. Press `Enter`.
3. Press `CTRL + X`.


