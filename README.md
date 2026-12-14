# Enterprise IT & Data Center Recovery Runbooks

A comprehensive collection of **operational governance, hardening, and disaster recovery runbooks** for enterprise IT infrastructure and mission-critical data centers—built from 11+ years of hands-on production operations.

---

## Overview

Modern enterprise data centers require standardized, repeatable procedures to maintain high availability, enforce zero-trust network segmentation, and guarantee rapid recovery against hardware failures or ransomware incidents. This repository documents production-tested architectures, CLI references, policy matrices, and recovery workflows across core infrastructure layers.

---

## Infrastructure & Governance Domains

| Domain | Scope & Operational Controls |
| :--- | :--- |
| **Bare-Metal & Server Governance** | Hardware provisioning, RAID 5/10 storage arrays, iLO/iDRAC out-of-band management isolation, firmware baselines |
| **Layer 2/3 Switching & Networking** | Cisco IOS & Aruba/HP ProCurve governance, VLAN segmentation, STP/RSTP hardening (Root Bridge, PortFast, BPDU Guard), LACP (802.3ad), Port Security |
| **SAN / NAS Storage** | Storage pool provisioning, LUN mapping, multipathing, capacity & IOPS health monitoring |
| **VMware vSphere / vCenter** | ESXi cluster governance, HA/DRS policies, datastore management, snapshot hygiene, Bastion-only vCenter access |
| **Active Directory (AD DS)** | Domain Controller health, replication checks, GPO baselines, Least Privilege & Tiered Admin model, MFA enforcement |
| **File Servers** | NTFS/SMB permission governance, quota management, shadow copies, access auditing |
| **Microsoft Exchange** | Mail flow & DAG health checks, queue monitoring, certificate lifecycle, database recovery |
| **Databases (SQL Server / Oracle)** | High availability, backup/restore verification, index/job maintenance, integrity checks |
| **Enterprise Applications (ERP / LIMS)** | **SAP S/4HANA** & **LIMS (Health Insights)** operational coordination, service dependencies, vendor escalation |
| **FortiGate Firewalls** | Strict VLAN-to-VLAN policy matrices, elimination of `Any-to-Any` rules, IPS/Web Filtering, VPN & Bastion Host MFA |
| **Kaspersky Endpoint Security** | Centralized policy enforcement, EDR/XDR telemetry, quarantine & incident containment |
| **Veeam Backup & Replication** | **3-2-1-1-0** immutable & offline backup strategy, SureBackup recovery verification, ransomware recovery playbooks |

---

## Core Security & Resilience Architecture

```text
[Management Plane Isolation: Bastion / Jump Server + App-Based MFA]
                              │
                              ▼
[FortiGate NGFW: Explicit Segmentation + IPS + Zero Any-to-Any]
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
 [Compute & Virt]      [Identity & Apps]     [Data & Recovery]
  VMware vCenter        Active Directory      SAN / NAS Storage
  ESXi & Bare-Metal     Exchange / File       SQL & Oracle DBs
  Cisco / Aruba L2      SAP S/4HANA & LIMS    Veeam (3-2-1-1-0)
```

---

## Author

**Abdelghany Omar**  
IT & Data Center Manager | M.Sc. Researcher in AI & Information Security | Healthcare AI  
- [LinkedIn](https://www.linkedin.com/in/abdelghany-omar) | [GitHub](https://github.com/Eng-AbdelghanyOmar)
