# Lab IAM : Active Directory

[English version](README.md)

## Objectif
Simuler la gestion des identités et des accès d'une petite entreprise.

## Environnement
- VirtualBox sur un ordinateur avec 16 Go de RAM
- DC01 : Windows Server 2025 (évaluation)

## Avancement
- [x] Créer la VM DC01
- [x] Installer Windows Server
- [x] Configurer une adresse IP fixe (10.0.2.10)
- [x] Installer AD DS et créer le domaine lab.local
- [x] Créer les utilisateurs et les groupes
- [ ] Gérer l'arrivée et le départ d'un employé

## Problèmes rencontrés et solutions
- Mot de passe Administrator refusé après l'installation : j'ai recréé la VM et réinstallé Windows Server.

## Captures
## Captures
![DC01](captures/01-serveur-dc01.png)
![IP-fixe](captures/02-ip-fixe.png)
![Create-Domain](captures/03-domaine-cree.png)
![ADDS-DNS](captures/04-adds-dns.png)
![OU](captures/05-Organizational-unit.png)
![USER-IT](captures/06-marie-group-it.png)
![USER-RH](captures/07-paul-group-rh.png)
![USER-Accounting](captures/08-julie-group-Accounting.png)