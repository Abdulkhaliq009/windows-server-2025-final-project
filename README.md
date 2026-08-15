# Windows Server 2025 Final Project

**DCI (Digital Career Institute)**

A complete enterprise IT infrastructure built for a fictional company ("TechWork") using Windows Server 2025 and Windows 11 — covering Active Directory, networking, storage, security, virtualization, and high availability.

## Infrastructure

| Role | Machine |
|---|---|
| Domain Controller | TW-DC01 |
| Client | TW-CLIENT01 (Windows 11) |
| Cluster Nodes | TW-CL1, TW-CL2 |
| Storage Server | TW-STOR1 |

- **Domain:** techwork.local
- **IP Range:** 192.168.100.0/24
- **Server Static IP:** 192.168.100.10

## Contents

- [`Server Final Project.txt`](./Server%20Final%20Project.txt) — full project write-up (AD, GPO, storage, security, RDS, print server, backups, failover clustering, Hyper-V live migration)
- [`AD structure & users.txt`](./AD%20structure%20%26%20users.txt) — OUs, user accounts, security groups
- [`GPO desktop wallpaper.txt`](./GPO%20desktop%20wallpaper.txt)
- [`NTFS & share permissions.txt`](./NTFS%20%26%20share%20permissions.txt)
- [`Disk quotas with FSRM.txt`](./Disk%20quotas%20with%20FSRM.txt)
- [`Data deduplication.txt`](./Data%20deduplication.txt)
- [`BitLocker & EFS encryption.txt`](./BitLocker%20%26%20EFS%20encryption.txt)
- [`Backup with Windows Server Backup.txt`](./Backup%20with%20Windows%20Server%20Backup.txt)
- [`Failover Cluster .txt`](./Failover%20Cluster%20.txt)
- [`Intranet website with IIS.txt`](./Intranet%20website%20with%20IIS.txt)
- [`Remote Desktop Services.txt`](./Remote%20Desktop%20Services.txt)
- [`Add a printer.txt`](./Add%20a%20printer.txt)
- [`Windows Admin Center.txt`](./Windows%20Admin%20Center.txt)
- `screenshots/` — setup screenshots

## Summary

The project demonstrates a full enterprise-level IT infrastructure: identity management, networking services, storage and security, virtualization, high availability, and backup/disaster recovery on Windows Server 2025.
