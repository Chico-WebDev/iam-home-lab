# IAM Home Lab: Active Directory

[Version française](README.fr.md)

## Objective
Simulate identity and access management for a small company.

## Environment
- VirtualBox on a host with 16 GB of RAM
- DC01: Windows Server 2025 (evaluation)

## Progress
- [x] Created the DC01 virtual machine
- [x] Installed Windows Server
- [x] Configured a static IP address (10.0.2.10)
- [x] Installed AD DS and created the lab.local domain
- [x] Create users and groups
- [ ] Manage employee onboarding and offboarding

## Issues and solutions
- Administrator password rejected after installation: I recreated the VM and reinstalled Windows Server.

## Screenshots
![DC01](captures/01-serveur-dc01.png)
![IP-fixe](captures/02-ip-fixe.png)
![Create-Domain](captures/03-domaine-cree.png)
![ADDS-DNS](captures/04-adds-dns.png)
![OU](captures/05-Organizational-unit.png)
![USER-IT](captures/06-marie-group-it.png)
![USER-RH](captures/07-paul-group-rh.png)
![USER-Accounting](captures/08-julie-group-Accounting.png)