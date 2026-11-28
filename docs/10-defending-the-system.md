# 10 — Defending the System (Detection & Remediation)

> **🚧 Status: Work in Progress**  
> This section is currently under development. Once all attack phases are complete, each technique demonstrated in this lab will be mapped to defensive hardening controls and Windows Event ID detections.

---

## Planned Remediation & Detection Matrix

| Attack Phase | Technique | Remediation / Hardening (GPO & AD Controls) | Detection (Windows Event IDs / Logs) | Status |
||||||
| **Initial Access** | LLMNR / NBT-NS / mDNS Poisoning | Disable LLMNR via GPO, disable NBT-NS via DHCP/registry, enforce SMB signing | Monitor anomalous multicast responses / Event ID `4625`, `4624` | 🚧 Planned |
| **Discovery** | BloodHound / AD Enumeration | Restrict LDAP read permissions where feasible, audit AD ACLs regularly (PingCastle / Purple Knight) | Event ID `4662` (LDAP object access), `4661`, high-volume LDAP queries | 🚧 Planned |
| **Credential Access** | Kerberoasting | Disable `RC4_HMAC_MD5`, enforce AES-256 Kerberos encryption, use gMSAs or 25+ char service passwords | Event ID `4769` (Kerberos TGS requests with encryption type `0x17` / RC4) | 🚧 Planned |
| **Lateral Movement** | AD ACL Abuse (`GenericAll`) | Enforce least privilege, remove overly permissive ACEs, implement Tiered AD Administration | Event ID `5136` (AD object modified), `4728` / `4732` (privileged group changes) | 🚧 Planned |
| **Persistence** | Golden Ticket | Rotate `krbtgt` password **twice** (waiting 10+ hours between rotations), protect Tier 0 assets | Event ID `4769` / `4624` anomalies (ticket lifetime > 10 hrs, RC4 encryption, mismatched usernames) | 🚧 Planned |

---

## Detailed Defensive Walkthroughs (Placeholders)

### 1. Mitigating LLMNR / mDNS Poisoning
- [ ] Document GPO path (`Turn off multicast name resolution`).
- [ ] Verify Responder can no longer capture hashes after hardening.

### 2. Securing Against Kerberoasting
- [ ] Revert RC4 encryption settings on `DC01` and verify AES-only enforcement.
- [ ] Document `4769` Event Viewer logs showing RC4 (`0x17`) TGS requests.

### 3. Auditing & Fixing Excessive AD Permissions
- [ ] Document removal of BadBlood/excessive `GenericAll` ACEs along the attack path.
- [ ] Re-run BloodHound to verify the attack path to Domain Admins is closed.

### 4. Recovering from a Golden Ticket Attack
- [ ] Document the double `krbtgt` password reset procedure and verify forged tickets are invalidated.

---

[← Previous: 09. Lateral Movement & Golden Ticket (WIP)](./09-lateral-movement-and-golden-ticket.md) | [Back to README](../README.md)
