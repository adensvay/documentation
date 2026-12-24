
**Last Updated:** November 2, 2026


**focusing on ubuntu server as of December, hosting gaming server with friends + updating documentation early January (12.24.26)**

## 🎫 Featured IT Support Incidents

This repository documents 50 hands-on, simulated IT support scenarios performed in a virtualized hybrid Microsoft enterprise homelab.

Exercises cover Active Directory, Microsoft Entra ID, endpoint administration, network troubleshooting, Windows file sharing, Microsoft 365, and PowerShell automation.

The following incidents highlight representative troubleshooting and administrative skills developed throughout the project.

### 🔐 Identity & Access Management

| Incident | Scenario | Skills Demonstrated |
|---|---|---|
| [INC-024](INC-024.md) | Hybrid AD New Hire Onboarding | AD DS, user provisioning, hybrid identity |
| [INC-041](INC-041.md) | AD Account Expiration & Monitoring | AD DS, PowerShell, account lifecycle |
| [INC-042](INC-042.md) | Entra Security Group Restoration | Entra ID, group management, access recovery |
| [INC-043](INC-043.md) | Hybrid Identity Delta Synchronization | Entra Connect, ADSync PowerShell, synchronization troubleshooting |
| [INC-050](INC-050.md) | New Employee Provisioning: AD to Entra ID | AD DS, security groups, UPN configuration, hybrid synchronization, identity verification |

### 🌐 Networking & Connectivity

| Incident | Scenario | Skills Demonstrated |
|---|---|---|
| [INC-029](INC-029.md) | DHCP/APIPA Connectivity Failure | DHCP, TCP/IP, `ipconfig`, network diagnosis |
| [INC-031](INC-031.md) | DNS Resolution Troubleshooting | DNS, PowerShell, `nslookup`, client configuration |
| [INC-045](INC-045.md) | Network Adapter Connectivity Failure | Network adapter diagnostics, PowerShell, connectivity restoration, `ping` |

### 🖥️ Endpoint & Device Support

| Incident | Scenario | Skills Demonstrated |
|---|---|---|
| [INC-027](INC-027.md) | 7-Zip Application Deployment | Software deployment, application packaging, endpoint administration |
| [INC-039](INC-039.md) | Windows Print Spooler Troubleshooting | Windows Services, printer diagnostics |
| [INC-040](INC-040.md) | Network Printer IP Misconfiguration | TCP/IP, printer connectivity, endpoint support |

### 📁 Windows File Services & Permissions

| Incident | Scenario | Skills Demonstrated |
|---|---|---|
| [INC-046](INC-046.md) | SMB Department Share Provisioning | Windows file sharing, SMB, share permissions, remote access verification |
| [INC-047](INC-047.md) | SMB Access Denied & Permission Troubleshooting | NTFS permissions, SMB access control, AD security groups, permission troubleshooting |

> **Troubleshooting Note:** INC-047 documents a partial resolution. Access was restored through direct user permissions, while the underlying group-based access issue remained unresolved. The incident includes the investigation, workaround, and verification limitations.

### ⚙️ Automation & Administration

| Incident | Scenario | Skills Demonstrated |
|---|---|---|
| [INC-025](INC-025.md) | PowerShell New Hire Onboarding Automation | PowerShell scripting, user provisioning, workflow automation |

---

### 📂 Complete Incident Archive

The featured incidents represent a curated selection of hands-on troubleshooting and administration exercises documented throughout this project.

Additional scenarios cover:

- **Active Directory:** Account lockouts, password resets, organizational units, Group Policy, onboarding, and offboarding.
- **Microsoft Entra ID:** Hybrid synchronization, identity management, security groups, and authentication.
- **Microsoft Intune:** Device enrollment, compliance policies, configuration profiles, and application deployment.
- **Microsoft 365:** Exchange Online, OneDrive permissions, SharePoint, and user administration.
- **Windows Support:** Event Viewer, Windows Search, services, application troubleshooting, and printer management.
- **Windows File Services:** SMB share provisioning, NTFS permissions, security group access, and file-sharing troubleshooting.
- **Networking:** DNS, DHCP, APIPA, default gateways, Windows Firewall, network adapters, and connectivity diagnostics.
- **Automation:** PowerShell, Microsoft Graph, user provisioning, and administrative scripting.

### 📈 Project Progress

**Project Status:** Homelab V2 — Completed (November 2026)

**Milestone:** 50 simulated IT support incidents covering identity management, endpoint support, networking, file services, and hybrid Microsoft administration.

**Next Phase — V3:**

- Develop more complex, end-to-end troubleshooting scenarios.
- Expand Windows Server, Active Directory, and networking administration.
- Practice complete employee onboarding and offboarding workflows.
- Improve PowerShell scripting independence and error handling.
- Expand Microsoft Entra ID, Intune, and Microsoft 365 administration.
- Integrate Ubuntu Server and additional self-hosted services.
- Improve technical documentation, architecture diagrams, and reproducible lab procedures.

> **Lab Disclaimer:** All incidents are simulated exercises performed in a controlled homelab environment and do not represent production support tickets. Some scenarios document partial resolutions or deliberately limited verification.
