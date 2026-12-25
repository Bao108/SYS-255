# SYS-255: Systems Administration Tech Journal

A documented small-business style network, built from an empty virtual environment: a firewall, a Windows domain, Linux servers, a file server and a website. This repository holds the scripts I wrote for it. The [wiki](https://github.com/Bao108/SYS-255/wiki/SYS%E2%80%90255) holds the lab-by-lab documentation.

## Overview

| | |
|---|---|
| **Type** | Course labs and assessments (SYS-255) |
| **Focus** | Windows and Linux administration, identity management, automation |
| **Platforms** | Proxmox, pfSense, Windows Server, Windows client, Rocky Linux |
| **Services** | Active Directory, DNS, DHCP, Group Policy, file shares, Apache, SSH |
| **Scripting** | Bash, PowerShell, Windows batch |

## What I Built

In plain terms, this lab recreates the core IT systems an office depends on: one place to manage user accounts, automatic network setup for computers, shared storage with controlled access, and an internal website.

| System | Role | What it does |
|---|---|---|
| fw01 | pfSense firewall | Separates the internal network from the outside network |
| ad01 | Windows Server domain controller | Manages user accounts, computers, policies and name lookups (DNS) |
| dhcp01 | Rocky Linux server | Automatically assigns network addresses to computers |
| fs01 | Windows Server Core file server | Provides shared folders, mapped to users through Group Policy |
| web01 | Rocky Linux web server | Hosts a website using Apache |
| wks01 | Windows workstation | Represents an employee computer joined to the domain |

See the [network diagram](https://github.com/Bao108/SYS-255/wiki/Network-Diagram_1_SYS255-(Assessment)) for how the firewall, domain controller, DHCP server and workstation connect.

## Scripts

| Script | Language | Purpose |
|---|---|---|
| [`domain.sh`](domain.sh) | Bash | Joins a Rocky Linux machine to an Active Directory domain |
| [`useradd.sh`](useradd.sh) | Bash | Creates a Linux administrator account |
| [`netchanges/network.sh`](netchanges/network.sh) | Bash | Sets the hostname and a static IP address |
| [`CMD/grav.sh`](CMD/grav.sh) | Bash | Installs and configures a complete Grav website |
| [`DUG.ps1`](DUG.ps1) | PowerShell | Creates a domain user and group, then links them |
| [`video/datetime.cmd`](video/datetime.cmd) | Batch | Displays the current user, computer, date and time |

### How they work

**domain.sh** installs the required packages, turns on time synchronization (domain logins fail when clocks disagree), asks for the domain and an authorized username, then joins the domain and displays the result.

**useradd.sh** asks for a username and password, creates the account, adds it to the `wheel` group (administrators on Rocky Linux), and can switch to the new user when finished.

**network.sh** lists the available network cards, asks for the address, gateway, DNS and search domain, then applies them with `nmcli`. It replaces the manual steps of the `nmtui` menu.

**grav.sh** installs Apache and PHP 8.3, downloads the Grav content management system, creates starter pages and blog posts, and sets file ownership, SELinux context and firewall rules. It replaces any existing Grav pages in `/var/www/html`, so use it on a new server.

**DUG.ps1** (Domain User and Group) prompts for a name, username, password and group. The password is read as a secure string, so it is not shown on screen.

### Running a script

These scripts change system settings and are intended for a lab environment.

```bash
curl -L -O https://raw.githubusercontent.com/Bao108/SYS-255/refs/heads/main/domain.sh
chmod +x domain.sh
./domain.sh
```

Run `network.sh` and `grav.sh` as root. Run `DUG.ps1` on a system with the Active Directory PowerShell module, using an account allowed to create users.

## Wiki Guide

| Lab | Topic | Documentation |
|---|---|---|
| 1 | Firewall and Windows client | [pfSense terminal](https://github.com/Bao108/SYS-255/wiki/FW-Pfsense-Terminal), [pfSense web interface](https://github.com/Bao108/SYS-255/wiki/Pfsense-GUI-fw01), [Workstation setup](https://github.com/Bao108/SYS-255/wiki/Windows-Client-wks01-(AD)) |
| 2 | Active Directory and DNS | [Domain controller](https://github.com/Bao108/SYS-255/wiki/DNS---ADDS-Role), [Forward lookup](https://github.com/Bao108/SYS-255/wiki/Foward-Lookup-Zone), [Reverse lookup](https://github.com/Bao108/SYS-255/wiki/Reverse-Lookup-Zones), [Joining a domain](https://github.com/Bao108/SYS-255/wiki/Computer-Name-Domain-Changes) |
| 3 | Linux fundamentals | [Network setup](https://github.com/Bao108/SYS-255/wiki/Rocky-%E2%80%90-Network-configs-(nmtui)), [Users and groups](https://github.com/Bao108/SYS-255/wiki/User-&-Group-setup), [Useful commands](https://github.com/Bao108/SYS-255/wiki/Extra-Linux-commands) |
| 4 | DHCP and Linux security | [DHCP server](https://github.com/Bao108/SYS-255/wiki/DHCP-(Linux-conf)), [Firewall rules](https://github.com/Bao108/SYS-255/wiki/Firewall-&-services), [File permissions](https://github.com/Bao108/SYS-255/wiki/Linux-File-Permissions), [Securing SSH](https://github.com/Bao108/SYS-255/wiki/Securing-SSH), [DHCP packet analysis](https://github.com/Bao108/SYS-255/wiki/DORA) |
| 5 | Group Policy | [Organizational units](https://github.com/Bao108/SYS-255/wiki/OU-Config), [Policy management](https://github.com/Bao108/SYS-255/wiki/Group-Policy-Management-Config) |
| 6 | Assessment | [Full environment](https://github.com/Bao108/SYS-255/wiki/Network-Diagram_1_SYS255-(Assessment)) |
| 7 | File server | [Windows Server Core](https://github.com/Bao108/SYS-255/wiki/Windows-Core-(File-server)) |
| 8 | Web server | [Apache](https://github.com/Bao108/SYS-255/wiki/Apache-Web-Server), [Joining Linux to the domain](https://github.com/Bao108/SYS-255/wiki/Realm-(Domain-Joining)) |
| 9 | Bash scripting | [Bash lab](https://github.com/Bao108/SYS-255/wiki/Lab-09-%E2%80%90-Bash-Scripting) |
| 10 | PowerShell scripting | [PowerShell lab](https://github.com/Bao108/SYS-255/wiki/Lab-10-%7C-Powershell) |
| 11 | Linux assessment | [Scripted web server build](https://github.com/Bao108/SYS-255/wiki/Lab-11-%7C-Linux-Assessment) |

## Skills

- **Identity and access management:** domain users and groups, organizational units, Group Policy, Linux domain joins
- **System administration:** Windows Server, Server Core and Rocky Linux
- **Networking:** static addressing, DNS, DHCP and firewall configuration
- **Security:** disabling remote root login, least-access file permissions, host firewalls
- **Automation:** turning repeated setup work into reusable scripts

## Related Project

[Certificate-Authority](https://github.com/Bao108/Certificate-Authority) is the final project for this course.
