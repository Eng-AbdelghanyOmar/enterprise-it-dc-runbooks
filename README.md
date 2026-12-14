# Branch IT & Data Center Operations — 21-Day Field Runbook

A practical, field-tested **21-Day Operations & Governance Runbook** for managing enterprise branch IT and Data Center infrastructure — covering bare-metal servers, switching/routing, storage, virtualization, core Microsoft services, databases, ERP, perimeter security, and disaster recovery.

> **Author:** [Abdelghany Omar](https://www.linkedin.com/in/abdelghany-omar/) — IT & Data Center Manager | M.Sc. Researcher in AI & Information Security
>
> **Language Note:** The field reference PDFs in `pdfs/` are written in **Arabic** for regional engineering teams, while all CLI commands, architectures, and technical terminology are in **English**.

## Repository Structure

```
branch-it-datacenter-runbook/
├── README.md
└── pdfs/
    ├── Day-01-Bare-Metal-Server-Governance.pdf
    ├── Day-02-Layer2-Switching-Network-Governance.pdf
    └── Day-03-Layer3-Routing-Core-Switch.pdf

```

## 21-Day Mastery Roadmap

### Week 1 — Core Hardware, Network & Virtualization

| Day | Topic | Key Focus & Technologies | Status | Reference | 
| ----- | ----- | ----- | ----- | ----- | 
| **01** | **Bare-Metal Server Governance** | HPE iLO / Dell iDRAC, RAID levels, out-of-band health, firmware & power checks | ✅ Published | [PDF](https://www.google.com/search?q=pdfs%2FDay-01-Bare-Metal-Server-Governance.pdf) | 
| **02** | **Layer 2 Switching & Network Governance** | VLANs, Access vs. Trunk (ESXi VST), STP, LACP, Port Security, L1/CRC diagnostics (Cisco & Aruba) | ✅ Published | [PDF](https://www.google.com/search?q=pdfs%2FDay-02-Layer2-Switching-Network-Governance.pdf) | 
| **03** | **Layer 3 Routing & Core Switch Governance** | Core SVIs vs. Firewall Sub-interfaces, Autostate, DHCP Relay (`giaddr`), Asymmetric Routing (`/30` Transit VLAN), L3 ACLs | ✅ Published | [PDF](https://www.google.com/search?q=pdfs%2FDay-03-Layer3-Routing-Core-Switch.pdf) | 
| **04** | **SAN & NAS Storage Architecture** | LUN provisioning, iSCSI / FC, Multipathing (MPIO), latency & capacity governance | ⏳ Upcoming | — | 
| **05** | **VMware ESXi & vCenter Architecture** | Hosts, Clusters, vSwitch / dvSwitch, HA/DRS, Datastores | ⏳ Upcoming | — | 
| **06** | **VM Lifecycle & Resource Governance** | Templates, Snapshots hygiene, vMotion, CPU/RAM right-sizing | ⏳ Upcoming | — | 
| **07** | **Week 1 Integration Review** | End-to-end hardware, network, storage & hypervisor readiness audit | ⏳ Upcoming | — | 

### Week 2 — Identity, Core Services & Endpoints

| Day | Topic | Key Focus & Technologies | Status | Reference | 
| ----- | ----- | ----- | ----- | ----- | 
| **08** | **Active Directory (AD DS)** | Domain Controllers, FSMO roles, Sites & Services, replication health | ⏳ Upcoming | — | 
| **09** | **DNS, DHCP & Group Policy (GPO)** | Scope governance, DNS hygiene, GPO precedence & security baselines | ⏳ Upcoming | — | 
| **10** | **File Server & Share Governance** | NTFS vs. Share permissions, DFS, quotas & access auditing | ⏳ Upcoming | — | 
| **11** | **Exchange Server Operations** | Mail flow, Database Availability Groups (DAG), transport diagnostics | ⏳ Upcoming | — | 
| **12** | **End-User Devices & Printers** | Workstation standards, imaging, domain join & print server governance | ⏳ Upcoming | — | 
| **13–14** | **Week 2 Integration Review** | Identity, messaging & endpoint troubleshooting drills | ⏳ Upcoming | — | 

### Week 3 — Databases, ERP, Security & Disaster Recovery

| Day | Topic | Key Focus & Technologies | Status | Reference | 
| ----- | ----- | ----- | ----- | ----- | 
| **15** | **Enterprise Databases** | SQL Server / Oracle health, backup verification, locks & performance | ⏳ Upcoming | — | 
| **16** | **Enterprise ERP Operations** | Application tier stability, user access governance & integration checks | ⏳ Upcoming | — | 
| **17** | **FortiGate Firewall Governance** | Security policies, NAT, IPsec / SSL VPN, `diagnose debug` CLI | ⏳ Upcoming | — | 
| **18** | **Endpoint Security (Kaspersky KSC)** | Policy enforcement, agent health, threat containment & updates | ⏳ Upcoming | — | 
| **19** | **Backup & Replication (Veeam)** | 3-2-1-1-0 strategy, immutability, SureBackup & restore verification | ⏳ Upcoming | — | 
| **20–21** | **Full DR Simulation & Final Assessment** | Full branch recovery drill, RTO/RPO validation & operational sign-off | ⏳ Upcoming | — | 

## Security & Sanitization Standard

All published runbooks strictly use **private lab addressing (`10.x.x.x` / RFC 1918)** and sanitized topologies. No production IP addresses, internal hostnames, credentials, or organizational identifiers are included.

## Connect

* **LinkedIn:** [linkedin.com/in/abdelghany-omar](https://www.linkedin.com/in/abdelghany-omar/)

* **GitHub:** [github.com/Eng-AbdelghanyOmar](https://github.com/Eng-AbdelghanyOmar)