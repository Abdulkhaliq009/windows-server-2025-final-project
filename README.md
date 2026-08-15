# windows-server-2025-final-project

**DCI (Digital Career Institute)**

A complete enterprise IT infrastructure for a fictional company ("TechWork"), designed, configured, and deployed on Windows Server 2025 and Windows 11. The environment simulates a real-world corporate setup: Active Directory, networking services, virtualization, storage management, security, and high availability.

## Architecture

```
                          Internet / LAN
                                │
                                ▼
                      ┌───────────────────┐
                      │      TW-DC01       │  AD DS · DNS · DHCP
                      │  192.168.100.10    │  IIS (:8080) · WAC · FSRM
                      └─────────┬──────────┘
                                │  techwork.local (192.168.100.0/24)
             ┌──────────────────┼──────────────────┐
             ▼                  ▼                   ▼
   ┌──────────────────┐  ┌────────────┐      ┌────────────┐
   │   TW-CLIENT01      │  │   TW-CL1    │      │   TW-CL2    │
   │  (Windows 11)      │  │  (Cluster)  │      │  (Cluster)  │
   └────────────────────┘  └──────┬──────┘      └──────┬──────┘
                                    └────────┬───────────┘
                                             ▼
                                   ┌───────────────────┐
                                   │    TW-CLUSTER       │  192.168.100.25
                                   │  Shared CSV (iSCSI)  │  Hyper-V + Live Migration
                                   └──────────┬───────────┘
                                              ▼
                                    ┌───────────────────┐
                                    │      TW-STOR1       │  Shared iSCSI storage
                                    └───────────────────┘
```

- **TW-DC01** — domain controller, DNS/DHCP, IIS intranet site, Windows Admin Center, FSRM.
- **TW-CLIENT01** — Windows 11 domain-joined client used to validate GPOs, share permissions, RDS and print access.
- **TW-CL1 / TW-CL2** — failover cluster nodes with shared storage (CSV) and Hyper-V live migration.
- **TW-STOR1** — dedicated storage server backing the cluster's shared storage.

## Tech stack

Windows Server 2025 · Windows 11 · Active Directory Domain Services · DNS/DHCP · Group Policy (GPO) · NTFS & share permissions · Storage Spaces (Mirror) · Data Deduplication · File Server Resource Manager (FSRM) · BitLocker · EFS · IIS · Remote Desktop Services · Print Server · Windows Admin Center · Windows Server Backup · Failover Clustering · Hyper-V Live Migration

## Environment

| | |
|---|---|
| Domain name | `techwork.local` |
| IP range | `192.168.100.0/24` |
| Domain controller | TW-DC01 — `192.168.100.10` |
| Client | TW-CLIENT01 (Windows 11) |
| Cluster nodes | TW-CL1, TW-CL2 |
| Cluster name/IP | TW-CLUSTER — `192.168.100.25` |
| Storage server | TW-STOR1 |

## Active Directory

- Installed AD DS, configured DNS and DHCP.
- Organizational units: `TW-Mitarbeiter`, `TW-Gruppen`, `TW-Computer`.
- User accounts: `m.huber` (Management), `t.berger` (IT Administration), `s.wagner` (Accounting).
- Security groups: `GG_Geschaeftsfuehrung`, `GG_IT_Admin`, `GG_Buchhaltung`, `GG_Alle_Mitarbeiter`.
- Group memberships map each user to their department group plus `GG_Alle_Mitarbeiter`.

## File sharing & permissions

Shared folders under `D:\Freigaben\` (Geschaeftsfuehrung, IT, Buchhaltung, Alle), with NTFS permissions layered on top of share permissions: Management and IT get Full Control, Accounting gets Modify, and general users get Read & Execute. Access control was verified by logging in as each domain user from the client.

## Group Policy

A GPO (`GPO-TW-Desktop`) linked to the `TW-Computer` OU enforces a standard desktop wallpaper via a network path — confirmed applied on the Windows 11 client.

## Storage

- **Storage Spaces**: `Pool-TW-Daten` storage pool with a mirrored virtual disk (`VDisk-Mirror`) for high-availability, redundant data storage.
- **Data Deduplication**: enabled on the `E:` volume (File Server usage type); tested by copying duplicate files and running an optimization job via PowerShell.
- **FSRM quotas**: hard quota template `TW-Buchhaltung-Quota` (0.5 MB limit) applied to the Buchhaltung folder, with an 85% warning threshold; enforcement verified.

## Security

- **BitLocker**: enabled on the `F:` drive with password authentication; recovery key saved.
- **EFS**: file-level encryption enabled on `D:\efs-vertraulich.txt`, confirmed via the green encrypted-file indicator in Explorer.

## IIS web server

IIS installed on TW-DC01 with a custom intranet site bound to port 8080 (`http://TW-DC01:8080`), alongside the untouched Default Web Site on port 80. A matching inbound firewall rule (`IIS Port 8080`) opens the port. Verified from both the server and the domain-joined client.

## Remote Desktop Services

RDS deployed via the wizard; `m.huber` and `t.berger` added to the **Remote Desktop Users** group and confirmed able to log in remotely via `mstsc`.

## Print server

Print Server role installed, a TCP/IP printer (`TW-Drucker-01`) added and shared, and successfully accessed/printed to from the client machine.

## Windows Admin Center

Installed on TW-DC01 and used to manage both TW-DC01 and TW-CLIENT01 — monitoring CPU, RAM, storage, and event logs from a single web console.

## Backup & disaster recovery

Windows Server Backup configured for `D:\Freigaben`, backing up to `E:\Backup`, with a daily scheduled backup at 23:00. Backup status verified successfully in the console.

## Failover cluster & Hyper-V live migration

`TW-CLUSTER` (`192.168.100.25`) joins TW-CL1 and TW-CL2 with shared storage over iSCSI and a Cluster Shared Volume (CSV). Hyper-V is installed on both nodes; a running VM was live-migrated from TW-CL1 to TW-CL2 with no observed service interruption, and a manual failover test moved services between nodes without downtime.

## Design decisions & tradeoffs

- **Mirrored Storage Spaces over a simple volume**: trades raw capacity for redundancy, matching what a real file/data tier would need for availability.
- **Hard quota over soft quota on Buchhaltung**: a hard limit actively blocks writes past 0.5 MB instead of just monitoring, demonstrating enforceable capacity policy for a cost-sensitive department.
- **BitLocker (volume) + EFS (file) together**: layers whole-drive encryption with per-file encryption on a specifically sensitive document — defense in depth rather than relying on one mechanism.
- **Group-based RDS access**: users are granted remote access via membership in the Remote Desktop Users AD group rather than per-user server config, so access stays centrally auditable through AD.
- **Custom port for the intranet site (8080) instead of overriding the Default Web Site**: keeps the built-in site intact for baseline IIS administration while isolating the TechWork intranet app on its own binding and firewall rule.
- **Shared CSV + Live Migration over a single-node Hyper-V host**: the whole point of the cluster is to prove VM workloads survive a node failure/move without downtime, which a single host can't demonstrate.

## Screenshots

### Active Directory

Security groups and their memberships in `techwork.local`, and a user's own group membership (`Maria Huber` → `GG_Geschaeftsfuehrung`, `GG_Alle_Mitarbeiter`).

![AD security groups](screenshots/ad-security-groups.png)
![AD group members](screenshots/ad-group-members.png)
![AD user member of](screenshots/ad-user-member-of.png)

### File sharing & permissions

NTFS security permissions on the Geschaeftsfuehrung shared folder.

![NTFS share permissions](screenshots/ntfs-share-permissions.png)

### Group Policy — desktop wallpaper

The `GPO-TW-Desktop` policy enforcing a wallpaper, and the signed-in Windows 11 client it applies to.

![GPO wallpaper policy](screenshots/gpo-wallpaper-policy.png)
![Client desktop login](screenshots/client-desktop-login.png)

### Storage Spaces

The mirrored storage pool and its resulting `F:` volume.

![Storage pool](screenshots/storage-pool.png)
![Storage mirror volume](screenshots/storage-mirror-volume.png)

### BitLocker

The encrypted `G:` volume and its saved recovery key document.

![BitLocker drive](screenshots/bitlocker-drive.png)
![BitLocker recovery key](screenshots/bitlocker-recovery-key.png)

### Data Deduplication

Deduplication settings for the `E:` volume (General purpose file server).

![Data deduplication settings](screenshots/data-deduplication-settings.png)

### FSRM quotas

The hard quota applied to the Buchhaltung folder, and its configured limit/threshold.

![FSRM quota list](screenshots/fsrm-quota-list.png)
![FSRM quota properties](screenshots/fsrm-quota-properties.png)

### IIS intranet site

Firewall rule opening port 8080, the site's feature view, and the sites list showing both the Default Web Site and the TechWork intranet site.

![Firewall IIS rule](screenshots/firewall-iis-rule.png)
![IIS site features](screenshots/iis-site-features.png)
![IIS sites list](screenshots/iis-sites-list.png)
![Intranet site in browser](screenshots/intranet-site-browser.png)

### Remote Desktop Services

Remote Desktop Users group membership, and an active RDP session into TW-DC01.

![RDS group members](screenshots/rds-group-members.png)
![RDP session](screenshots/rdp-session.png)

### Print server

The shared printer's print queue as seen from the client.

![Print queue](screenshots/print-queue.png)

### Windows Admin Center

Server overview for TW-DC01 (Windows Server 2025 Standard Evaluation), and the managed connections list.

![WAC server overview](screenshots/wac-server-overview.png)
![WAC connections](screenshots/wac-connections.png)

### Backup

Local backup status and the daily 23:00 scheduled backup configuration, plus the Computer Management storage console it's managed from.

![Backup schedule status](screenshots/backup-schedule-status.png)
![Computer Management storage](screenshots/computer-management-storage.png)

### Failover cluster

Cluster disks and both nodes (TW-CL1, TW-CL2) online in Failover Cluster Manager.

![Cluster disks](screenshots/cluster-disks.png)
![Cluster nodes](screenshots/cluster-nodes.png)

## Troubleshooting reference

A quick-reference sheet of common failures in this environment (domain join, GPO, DHCP, IIS, RDP, BitLocker, deduplication, FSRM, clustering, live migration, backups), their causes, fixes, and the PowerShell/CLI commands used to diagnose them.

![Troubleshooting reference](screenshots/troubleshooting-reference.png)

## What I learned

- **Identity management** — structuring OUs, security groups, and group-based permissions so access stays centrally controlled through AD rather than per-resource.
- **Storage and security layering** — combining Storage Spaces redundancy, deduplication, quotas, BitLocker, and EFS to cover availability, capacity, and confidentiality at different layers.
- **Networking services** — DNS/DHCP, GPO distribution, and firewall rules all had to line up correctly for the client and intranet site to work end-to-end.
- **Virtualization and high availability** — building a real failover cluster with shared storage and testing live migration made the difference between "configured" and "actually resilient" concrete.
- **Backup and disaster recovery** — scheduling and verifying backups is only useful once you've confirmed the schedule actually ran and the destination has the expected data.

## Repository contents

- [`Server Final Project.txt`](./Server%20Final%20Project.txt) — the full project write-up this README is based on
- [`AD structure & users.txt`](./AD%20structure%20%26%20users.txt)
- [`NTFS & share permissions.txt`](./NTFS%20%26%20share%20permissions.txt)
- [`GPO desktop wallpaper.txt`](./GPO%20desktop%20wallpaper.txt)
- [`Disk quotas with FSRM.txt`](./Disk%20quotas%20with%20FSRM.txt)
- [`Data deduplication.txt`](./Data%20deduplication.txt)
- [`BitLocker & EFS encryption.txt`](./BitLocker%20%26%20EFS%20encryption.txt)
- [`Intranet website with IIS.txt`](./Intranet%20website%20with%20IIS.txt)
- [`Remote Desktop Services.txt`](./Remote%20Desktop%20Services.txt)
- [`Add a printer.txt`](./Add%20a%20printer.txt)
- [`Windows Admin Center.txt`](./Windows%20Admin%20Center.txt)
- [`Backup with Windows Server Backup.txt`](./Backup%20with%20Windows%20Server%20Backup.txt)
- [`Failover Cluster .txt`](./Failover%20Cluster%20.txt)
- `screenshots/` — all screenshots and the troubleshooting reference sheet
