# Network Topology Design

> Simulated enterprise network security design for educational and portfolio purposes.
> Related files: [`ip-addressing.md`](../ip-addressing.md) · [`firewall-acl-rules.md`](../firewall-acl-rules.md) · [`traffic-analysis.md`](../traffic-analysis.md) · [`findings.md`](../findings.md)

---

## 1. Project Overview

This document defines the network topology for a fictional medium-sized organization. The design focuses on **segmentation, controlled inter-zone communication, secure administration, and isolation of critical systems**.

Each department and network service sits in its own security zone, so an unauthorized access attempt or a compromised host has limited reach.

**Design goals**

- Limit lateral movement between departments
- Keep guest and public-facing systems away from internal resources
- Route all inter-zone traffic through a point where it can be filtered and logged
- Restrict management access to approved administrator systems

---

## 2. Organization Scenario

| Zone | Purpose |
|------|---------|
| Administration | General office staff |
| Finance | Sensitive financial data and systems |
| Human Resources (HR) | Employee records and personal data |
| IT Department | IT staff workstations |
| Management | Network device administration (admin-only) |
| DMZ | Public-facing services (web server) |
| Guest | Visitor internet access only |

---

## 3. Security Zones

| Zone | Trust level | Description |
|------|-------------|-------------|
| Internal Corporate (Admin, Finance, HR, IT) | Medium–High | Employee devices and departmental resources |
| Management | Highest | Reachable only from approved admin devices; manages routers, switches and the firewall |
| DMZ | Low | Hosts public services; assumed to be at higher risk of compromise |
| Guest | Untrusted | Internet only; no access to any internal zone |
| Internet | Untrusted | External networks |

> The IT VLAN (staff workstations) and the Management zone are separate. IT staff reach network devices only from a dedicated management VLAN or approved admin host.

---

## 4. Network Architecture

Hierarchical design with a perimeter firewall acting as the **inter-zone enforcement point**:

1. Internet
2. Edge router
3. Perimeter firewall (dedicated interface or sub-interface per sensitive zone)
4. Core Layer 3 switch (internal VLAN routing)
5. Access layer: departmental VLANs

**Design decision:** the DMZ, Guest and Management zones connect to dedicated firewall interfaces rather than hanging behind the core switch. If they were routed by the core switch, their traffic would never pass through the firewall and the zone policies could be bypassed. Internal department VLANs are routed by the core L3 switch, with ACLs applied on the VLAN interfaces and the firewall as the policy point for sensitive traffic.

---

## 5. Logical Topology

```text
                      INTERNET
                         |
                   [Edge Router]
                         |
                 [Perimeter Firewall]
                 /       |        \          \
                /        |         \          \
          [DMZ]     [Guest]   [Management]   [Core L3 Switch]
            |          |           |                 |
       Web Server  Guest Wi-Fi  Admin Host    +------+------+------+
                    / devices   Network       |      |      |      |
                                devices     ADMIN FINANCE   HR     IT
                                            VLAN   VLAN    VLAN   VLAN
```

> Conceptual logical topology. A real implementation needs separate firewall interfaces/sub-interfaces, VLAN interfaces and routing configuration.

---

## 6. Zone and VLAN Summary

| Zone | VLAN ID | Connected to | Notes |
|------|---------|--------------|-------|
| Administration | 10 | Core L3 switch | |
| Finance | 20 | Core L3 switch | Highest-sensitivity user VLAN |
| HR | 30 | Core L3 switch | Personal data |
| IT | 40 | Core L3 switch | Staff workstations |
| Management | 50 | Firewall | Admin-only |
| DMZ | 60 | Firewall | Public services |
| Guest | 70 | Firewall | Internet only |

VLAN IDs above are proposed. Subnets and gateways are defined in [`ip-addressing.md`](../ip-addressing.md); keep both files consistent.

---

## 7. Security Design Principles

| Principle | How it applies here |
|-----------|--------------------|
| **Segmentation** | One VLAN and subnet per department to limit unnecessary communication |
| **Least privilege** | Each zone gets only the access its role needs |
| **Default deny** | Everything is blocked unless explicitly permitted (last rule on every ACL is deny + log) |
| **Guest isolation** | Guests reach the internet only; never any internal subnet |
| **DMZ isolation** | The DMZ cannot initiate connections to internal networks |
| **Secure administration** | Management interfaces reachable only from the Management zone, over encrypted protocols (SSH/HTTPS) |
| **Logging and visibility** | Firewall and switch logs are sent to a central log destination for review |

---

## 8. Traffic Flow Policy

| # | Source | Destination | Policy | Notes |
|---|--------|-------------|--------|-------|
| 1 | Internal users | Internet | Allow | Via firewall, NAT, logged |
| 2 | Guest | Internet | Allow (restricted) | Web/DNS only, optional bandwidth limits |
| 3 | Guest | Internal LAN | Deny | |
| 4 | Guest | DMZ / Management | Deny | |
| 5 | Internet | DMZ web server | Allow (limited) | HTTP/HTTPS only |
| 6 | Internet | Internal LAN / Management | Deny | |
| 7 | Internal users | DMZ web server | Allow (limited) | HTTP/HTTPS only |
| 8 | DMZ | Internal LAN | Deny | Prevents pivoting after a DMZ compromise |
| 9 | DMZ | Internet | Allow (limited) | Updates/DNS only |
| 10 | Finance (and HR, reverse direction) | HR (and Finance) | Deny | Default; exceptions must be documented |
| 11 | Finance / HR | Other departmental VLANs | Deny | Default |
| 12 | IT Management | Network devices | Allow | SSH/HTTPS from approved admin hosts only |
| 13 | All internal VLANs | Management zone | Deny | Except approved admin hosts |

Exact ports, protocols and rule order are documented in [`firewall-acl-rules.md`](../firewall-acl-rules.md).

---

## 9. Security Benefits

| Control | Benefit |
|---------|---------|
| Per-department VLANs | Reduces lateral movement |
| Separate Finance and HR zones | Protects sensitive data from other departments |
| Dedicated DMZ interface | A compromised web server cannot reach internal hosts |
| Guest isolation | Unmanaged visitor devices cannot touch corporate systems |
| Separate Management zone | Network device administration cannot be reached from user networks |
| Firewall as enforcement point | One place to filter, log and audit inter-zone traffic |

---

## 10. Possible Future Improvements

- Dedicated internal server zone (file, directory or database servers)
- VPN for remote access
- Layer 2 hardening: port security, DHCP snooping, dynamic ARP inspection
- Intrusion detection or monitoring on the DMZ and core uplinks

---

## 11. Scope and Limitations

This is a simulated design for learning and portfolio use. The topology and policies are proposed configurations, not evidence of a deployed production network. Validating them would require a network simulator (e.g. Packet Tracer, GNS3) or physical equipment.

---

## 12. Conclusion

Separating departments, isolating public-facing and guest systems, restricting administration to a dedicated zone, and enforcing default-deny policy at a central firewall reduces the organization's attack surface and limits the impact of a single compromised system.
