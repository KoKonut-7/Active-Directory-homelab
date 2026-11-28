# Active Directory Penetration Testing Homelab (`vulnerablelab.local`)

An end-to-end, hands-on Active Directory (AD) security homelab built in Oracle VirtualBox. This project documents building a Windows Server 2025 Domain Controller and Windows 11 workstation from scratch, introducing realistic enterprise misconfigurations with BadBlood, executing an **Assumed Breach** attack chain from Kali Linux, and documenting defensive mitigations.

> **Ethical Disclaimer:** All configurations, scans, and attacks documented in this repository were performed strictly inside a private, self-hosted virtual lab environment (`vulnerablelab.local`) created solely for educational and defensive security learning. Never run these techniques against systems without explicit written authorization.

---

## Lab Architecture

```text
                    VirtualBox NAT Network: NatNetwork (10.0.2.0/24)
                                    Gateway: 10.0.2.1
             ┌──────────────────────────────┼──────────────────────────────┐
             │                              │                              │
             ▼                              ▼                              ▼
┌─────────────────────────┐    ┌─────────────────────────┐    ┌─────────────────────────┐
│ DC01.vulnerablelab.local│    │ Client01 (Workstation)  │    │ Kali Linux (Attacker)   │
│ IP: 10.0.2.10 (Static)  │    │ IP: 10.0.2.4 (DHCP)     │    │ IP: 10.0.2.5 (DHCP)     │
│ OS: Windows Server 2025 │    │ OS: Windows 11 Ent.     │    │ OS: Kali Linux 2026.3   │
│ Roles: AD DS, DNS, AD CS│    │ Domain-Joined Client    │    │ Assumed Breach Host     │
└─────────────────────────┘    └─────────────────────────┘    └─────────────────────────┘
```

### Virtual Machine Specifications

| Hostname   | Role                                      | Operating System                        | IP Address           | RAM / CPU / Disk       |
|            |                                           |                                         |                      |                        |
| `DC01`     | Domain Controller (`vulnerablelab.local`) | Windows Server 2025 Standard Evaluation | `10.0.2.10` (Static) | 4 GB / 2 vCPU / 50 GB  |
| `Client01` | Domain Workstation                        | Windows 11 Enterprise Evaluation        | `10.0.2.4` (DHCP)    | 4 GB / 2 vCPU / 65 GB  |
| `kali`     | Attacker Machine                          | Kali Linux 2026.3 (VirtualBox VM)       | `10.0.2.5` (DHCP)    | 2 GB / 2 vCPU / ~80 GB |

---

## Project Walkthrough & Table of Contents

### Phase 1: Lab Deployment & Configuration
1. [Setting Up the Windows Server (Domain Controller)](./docs/01-setting-up-the-windows-server.md) — VirtualBox setup, `NatNetwork`, static IP, AD DS installation, and promoting `DC01` to `vulnerablelab.local`.
2. [Setting Up the Client VM (Windows 11)](./docs/02-setting-up-the-client-vm.md) — TPM 2.0 & Secure Boot emulation, manual DNS configuration (`10.0.2.10`), and joining `Client01` to the domain.
3. [Setting Up the Attacker VM (Kali Linux)](./docs/03-setting-up-the-attacker-vm.md) — Importing the Kali VirtualBox image into `NatNetwork` and verifying connectivity to `DC01`.
4. [Making the Server Vulnerable (BadBlood)](./docs/04-making-the-server-vulnerable.md) — Populating the domain with 2,500 users, 500 groups, 100 computers, and randomized misconfigured permissions.

### Phase 2: Reconnaissance & Initial Foothold
5. [Scanning the Network with Nmap](./docs/05-scanning-the-network-with-nmap.md) — Host discovery (`-sn`), OS fingerprinting (`-O`), and service/version detection (`-sV`) identifying `DC01`.
6. [LLMNR Poisoning and Hash Cracking](./docs/06-llmnr-poisoning-and-hash-cracking.md) — Capturing NetNTLMv2 hashes with Responder and cracking credentials offline with Hashcat (`-m 5600`).

### Phase 3: Enumeration & Privilege Escalation
7. [Enumerating the Network with BloodHound](./docs/07-enumerating-the-network-with-bloodhound.md) — Setting up Neo4j & BloodHound CE, collecting domain data with `bloodhound-python`, and graphing shortest paths from Kerberoastable accounts to Domain Admins.
8. [Kerberoasting](./docs/08-kerberoasting.md) — Enabling Kerberos RC4 encryption for demonstration, requesting TGS tickets with `impacket-GetUserSPNs`, and cracking `MADELINE_MENDEZ`'s password with Hashcat (`-m 13100`).

### Phase 4: Post-Exploitation & Defense *(Work in Progress)*
9. (WIP) [Lateral Movement & Forging a Golden Ticket](./docs/09-lateral-movement-and-golden-ticket.md) — *Work in Progress:* Following the BloodHound ACL path to Domain Admin and forging a Kerberos Golden Ticket for persistence.
10. (WIP) [Defending the System (Detection & Remediation)](./docs/10-defending-the-system.md) — *Work in Progress:* Hardening GPOs, fixing AD misconfigurations, and mapping attacks to Windows Event IDs.

---

## Attack Chain & MITRE ATT&CK Mapping

| Stage                         | Technique                                          | Tools Used                                 | MITRE ATT&CK ID                                                                                                           | Status           |
|                               |                                                    |                                            |                                                                                                                           |                  |
| **Discovery**                 | Network Service & Host Discovery                   | Nmap                                       | [T1046](https://attack.mitre.org/techniques/T1046/)                                                                       | Complete         |
| **Credential Access**         | LLMNR / NBT-NS / mDNS Poisoning & Offline Cracking | Responder, Hashcat                         | [T1557.001](https://attack.mitre.org/techniques/T1557/001/) / [T1110.002](https://attack.mitre.org/techniques/T1110/002/) | Complete         |
| **Discovery**                 | Active Directory Account & Trust Enumeration       | BloodHound CE, `bloodhound-python`, Neo4j  | [T1087.002](https://attack.mitre.org/techniques/T1087/002/)                                                               | Complete         |
| **Credential Access**         | Kerberoasting                                      | Impacket (`impacket-GetUserSPNs`), Hashcat | [T1558.003](https://attack.mitre.org/techniques/T1558/003/)                                                               | Complete         |
| **Lateral Movement / PrivEsc**| AD ACL Abuse (`GenericAll`)                        | *TBD*                                      | [T1098](https://attack.mitre.org/techniques/T1098/)                                                                       | Work in Progress |
| **Persistence**               | Golden Ticket                                      | *TBD*                                      | [T1558.001](https://attack.mitre.org/techniques/T1558/001/)                                                               | Work in Progress |

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── 01-setting-up-the-windows-server.md
│   ├── 02-setting-up-the-client-vm.md
│   ├── 03-setting-up-the-attacker-vm.md
│   ├── 04-making-the-server-vulnerable.md
│   ├── 05-scanning-the-network-with-nmap.md
│   ├── 06-llmnr-poisoning-and-hash-cracking.md
│   ├── 07-enumerating-the-network-with-bloodhound.md
│   ├── 08-kerberoasting.md
│   ├── 09-lateral-movement-and-golden-ticket.md     # WIP placeholder
│   └── 10-defending-the-system.md                   # WIP placeholder
└── screenshots/
    ├── 01-windows-server/
    ├── 02-client-vm/
    ├── 03-attacker-vm/
    ├── 04-making-server-vulnerable/
    ├── 05-nmap-scanning/
    ├── 06-llmnr-poisoning/
    ├── 07-bloodhound-enumeration/
    └── 08-kerberoasting/
```

---

## Tools & Technologies Used

* **Virtualization:** Oracle VirtualBox
* **Target Infrastructure:** Windows Server 2025 (AD DS, DNS, AD CS), Windows 11 Enterprise, [BadBlood](https://github.com/davidprowe/BadBlood)
* **Attack & Analysis Toolkit:** Kali Linux, Nmap, Responder, Hashcat (`v8.0.0`, `rockyou.txt`, `best66.rule`), Neo4j, BloodHound Community Edition (`v9.9.2`), `bloodhound-python`, Impacket (`impacket-GetUserSPNs`)
