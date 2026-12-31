# Branch IT & Data Center Operations — 21-Day Field Runbook

A practical, field-tested **21-Day Operations & Governance Runbook** for managing enterprise branch IT and Data Center infrastructure — covering bare-metal servers, switching/routing, storage, virtualization, core Microsoft services, databases, ERP, perimeter security, and disaster recovery.

> **Author:** [Abdelghany Omar](https://www.linkedin.com/in/abdelghany-omar/) — IT & Data Center Manager | M.Sc. Researcher in AI & Information Security
>
> **Language Note:** The field reference PDFs in the repository root are written in **Arabic** for regional engineering teams, while all CLI commands, architectures, and technical terminology are in **English**.

## Repository Structure

```
enterprise-it-dc-runbooks/
├── README.md
├── Day-01-Bare-Metal-Server-Governance.pdf
├── Day-02-Layer2-Switching-Network-Governance.pdf
├── Day-03-Layer3-Routing-Core-Switch.pdf
├── Day-04-SAN-NAS-Storage.pdf
├── Day-05-VMware-vSphere-vCenter.pdf
├── Day-06-VM-Lifecycle-Resource-Governance.pdf
├── Day-07-Week1-Integration-Review.pdf
├── Day-08-Active-Directory-AD-DS.pdf
├── Day-09-DNS-DHCP-GPO.pdf
├── Day-10-File-Server-Share-Folders.pdf
├── Day-11-Exchange-Server.pdf
├── Day-12-Exchange-Operations-Troubleshooting.pdf
├── Day-13-Endpoints-BitLocker-Printers.pdf
├── Day-14-Week2-Integration-Review.pdf
├── Day-15-Databases-SQL-Oracle.pdf
├── Day-16-ERP-Systems.pdf
├── Day-17-FortiGate-Firewall-Policies-NAT-SSL.pdf
├── LICENSE
└── .gitignore
```

## 21-Day Mastery Roadmap

### Week 1 — Core Hardware, Network & Virtualization

| Day | Topic | Key Focus & Technologies | Status | Reference | 
| ----- | ----- | ----- | ----- | ----- | 
| **01** | **Bare-Metal Server Governance** | HPE iLO / Dell iDRAC, RAID levels, out-of-band health, firmware & power checks | ✅ Published | [PDF](./Day-01-Bare-Metal-Server-Governance.pdf) | 
| **02** | **Layer 2 Switching & Network Governance** | VLANs, Access vs. Trunk (ESXi VST), STP, LACP, Port Security, L1/CRC diagnostics (Cisco & Aruba) | ✅ Published | [PDF](./Day-02-Layer2-Switching-Network-Governance.pdf) | 
| **03** | **Layer 3 Routing & Core Switch Governance** | Core SVIs vs. Firewall Sub-interfaces, Autostate, DHCP Relay (`giaddr`), Asymmetric Routing (`/30` Transit VLAN), L3 ACLs | ✅ Published | [PDF](./Day-03-Layer3-Routing-Core-Switch.pdf) | 
| **04** | **SAN & NAS Storage Architecture** | LUN provisioning, iSCSI / FC, Multipathing (MPIO), Thin/UNMAP & Backup NAS isolation | ✅ Published | [PDF](Day-04-SAN-NAS-Storage.pdf) | 
| **05** | **VMware ESXi & vCenter Architecture** | ESXi vs. VCSA, vSphere HA/DRS/EVC, VMkernel (`vmk0–vmk3`), `vSS` vs. `vDS`, 85% Datastore Rule, VAMI `:5480` Backup | ✅ Published | [PDF](./Day-05-VMware-vSphere-vCenter.pdf) | 
| **06** | **VM Lifecycle & Resource Governance** | Right-Sizing, Disk Provisioning (`Thin`/`Lazy`/`Eager`), `VMXNET3` & `PVSCSI`, Templates & `Sysprep` SID, 72h Snapshot Hygiene, `vMotion` | ✅ Published | [PDF](./Day-06-VM-Lifecycle-Resource-Governance.pdf) |
| **07** | **Week 1 Integration Review** | End-to-end readiness audit across Bare-Metal, L2/L3, SAN/NAS, ESXi/vCenter & VM Lifecycle (`Cross-Layer Rules`, `Checklist`, `ESXi CLI`) | ✅ Published | [PDF](./Day-07-Week1-Integration-Review.pdf) | 

### Week 2 — Identity, Core Services & Endpoints

| Day | Topic | Key Focus & Technologies | Status | Reference | 
| ----- | ----- | ----- | ----- | ----- | 
| **08** | **Active Directory (AD DS)** | Domain Controllers, FSMO roles, Sites & Services, replication health | ✅ Published | [PDF](./Day-08-Active-Directory-AD-DS.pdf) | 
| **09** | **DNS, DHCP & Group Policy (GPO)** | Scope governance, DNS hygiene, GPO precedence & security baselines | ✅ Published | [PDF](./Day-09-DNS-DHCP-GPO.pdf) | 
| **10** | **File Server & Share Governance** | NTFS vs. Share permissions, DFS, quotas & access auditing | ✅ Published | [PDF](./Day-10-File-Server-Share-Folders.pdf) | 
| **11** | **Exchange Server Operations** | Mail flow, Database Availability Groups (DAG), transport diagnostics  | ✅ Published | [PDF](./Day-11-Exchange-Server.pdf) | 
| **12** | **End-User Devices & Printers** | Workstation standards, imaging, domain join & print server governance | ✅ Published | [PDF](./Day-12-Exchange-Operations-Troubleshooting.pdf) | 
| **13** | **Endpoints, Laptops, BitLocker & Printers** | Domain join, Print Server, BitLocker AD escrow & onboarding | ✅ Published | [PDF](./Day-13-Endpoints-BitLocker-Printers.pdf) |
| **14** | **Week 2 Integration Review** | Finance onboarding scenario, 4 troubleshooting cases & Week 3 readiness | ✅ Published | [PDF](./Day-14-Week2-Integration-Review.pdf) |

### Week 3 — Databases, ERP, Security & Disaster Recovery

| Day | Topic | Key Focus & Technologies | Status | Reference | 
| ----- | ----- | ----- | ----- | ----- | 
| 15 | Enterprise Databases | SQL Server / Oracle health, backup verification, locks & performance | ✅ Published | [Day-15-Databases-SQL-Oracle.pdf](./Day-15-Databases-SQL-Oracle.pdf) | 
| **16** | **Enterprise ERP Operations** | Application tier stability, user access governance & integration checks | ✅ Published | [Day-16-ERP-Systems.pdf](./Day-16-ERP-Systems.pdf) | 
| **17** | **FortiGate Firewall Governance** | Security policies, NAT, IPsec / SSL VPN, `diagnose debug` CLI |  ✅ Published | [Day-17-FortiGate-Firewall-Policies-NAT-SSL.pdf](./Day-17-FortiGate-Firewall-Policies-NAT-SSL.pdf) |
| **18** | **Endpoint Security (Kaspersky KSC)** | Policy enforcement, agent health, threat containment & updates | ⏳ Upcoming | — | 
| **19** | **Backup & Replication (Veeam)** | 3-2-1-1-0 strategy, immutability, SureBackup & restore verification | ⏳ Upcoming | — | 
| **20–21** | **Full DR Simulation & Final Assessment** | Full branch recovery drill, RTO/RPO validation & operational sign-off | ⏳ Upcoming | — | 

## Security & Sanitization Standard

All published runbooks strictly use **private lab addressing (`10.x.x.x` / RFC 1918)** and sanitized topologies. No production IP addresses, internal hostnames, credentials, or organizational identifiers are included.

## Connect

* **LinkedIn:** [linkedin.com/in/abdelghany-omar](https://www.linkedin.com/in/abdelghany-omar/)

* **GitHub:** [github.com/Eng-AbdelghanyOmar](https://github.com/Eng-AbdelghanyOmar)
