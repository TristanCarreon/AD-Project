
# Active Directory Homelab (`corp.local`)

A virtualized enterprise Active Directory environment built in **Oracle VirtualBox** to practice Windows Server administration, Group Policy hardening, role-based access control (RBAC), and Tier 1/Tier 2 break-fix troubleshooting.

## Lab Environment & Network Topology

<img width="682" height="612" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/7721a881-061f-4505-a01f-45441043fc67" />

| Component | Role | OS | IP Address | DNS |
| :--- | :--- | :--- | :--- | :--- |
| **`AD-LabNet`** | VirtualBox NAT Network | — | `10.0.2.0/24` | Gateway: `10.0.2.1` |
| **`DC01`** (`AD-LAB-DC01`) | Domain Controller (AD DS, DNS) | Windows Server 2025 Evaluation | `10.0.2.10/24` | `127.0.0.1` |
| **`CLIENT01`** | Domain-Joined Workstation | Windows 11 Pro | `10.0.2.50/24` | `10.0.2.10` |

* **Domain:** `corp.local` (Forest Root)
* **OU Structure:** `Corp_Users` (`IT`, `Sales`, `HR`), `Corp_Workstations`, `Corp_Servers`, `Tier0_Admins`

## Baseline Configuration

### Organizational Units & RBAC
Created separated OUs for users, workstations, servers, and privileged admins, along with global security groups (`GS_IT_HelpDesk`, `GS_Sales`) to manage permissions by role rather than individual accounts.

<img width="733" height="500" alt="Screenshot 2026-12-15 172420" src="https://github.com/user-attachments/assets/a3a950ad-be51-44fb-bfa9-0a123b58eec7" /><img width="734" height="498" alt="Screenshot 2026-12-15 172445" src="https://github.com/user-attachments/assets/8d453378-7864-4089-8824-3ee5e3fc8581" />


### Group Policy Baselines
* **`GPO_Workstation_Login_Banner`** (linked to `Corp_Workstations`): Enforces an interactive logon legal notice (*"Authorized Access Only"*).
* **`Default Domain Policy`** (domain root): Configures Account Lockout Policy (**5 invalid logon attempts**, **10-minute** lockout duration and counter reset, administrator lockout enabled).

<img width="686" height="440" alt="Screenshot 2026-12-15 174454" src="https://github.com/user-attachments/assets/c1a2c3f4-b9bf-4c6d-827d-6307db9b55b4" />
<img width="711" height="459" alt="Screenshot 2026-12-15 174640" src="https://github.com/user-attachments/assets/4bda737b-b2fa-454b-be15-b33a5f271fc0" />

### Workstation Domain Join & Policy Verification
`CLIENT01` was upgraded to Windows 11 Pro, joined to `corp.local`, and moved from `CN=Computers` into `OU=Corp_Workstations`. Policy application was verified via `gpresult /r /scope computer`.

<img width="679" height="509" alt="Screenshot 2026-12-15 205749" src="https://github.com/user-attachments/assets/d44711a8-59da-45c9-8d86-a3b8924a9464" />

## Troubleshooting Tickets

* [Ticket #01 — DNS Domain-Join Failure](Tickets/01-dns-domain-join.md)
* [Ticket #02 — Group Policy Not Applying / Missing RSoP Output](Tickets/02-gpo-not-applying.md)
* [Ticket #03 — Locked-Out User Account](Tickets/03-account-lockout.md)
