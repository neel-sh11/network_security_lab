# Firewall and ACL Rules

> Proposed firewall policy and access control lists for the simulated network security lab.
> Related files: [`topology/network-topology.md`](topology/network-topology.md) · [`ip-addressing.md`](ip-addressing.md) · [`traffic-analysis.md`](traffic-analysis.md) · [`findings.md`](findings.md)

---

## 1. Overview

This document defines the proposed firewall and ACL rules for the fictional organization. The rules restrict unauthorized communication, protect sensitive departments, isolate guest devices and control access to public-facing services.

The policy follows **least privilege** and **default deny**: traffic is permitted only when a rule explicitly allows it.

---

## 2. Policy Objectives

- Prevent unauthorized communication between departments
- Keep guest devices away from all internal resources
- Protect internal systems from direct internet exposure
- Allow only controlled access to the DMZ web server
- Restrict network management to approved administrator systems
- Log denied and security-relevant traffic for review

---

## 3. Where Each Policy Is Enforced

| Enforcement point | Controls | Why |
|-------------------|----------|-----|
| **Perimeter firewall** | Traffic to and from the Internet, DMZ (VLAN 60), Guest (VLAN 50) and Management (VLAN 70) | These zones connect directly to firewall interfaces, so all their traffic is inspected |
| **Core L3 switch ACLs** | Traffic between internal department VLANs (10 to 40) | The core switch routes these VLANs, so traffic never reaches the firewall |

---

## 4. Zones and Key Addresses

| Zone | VLAN | Subnet |
|------|------|--------|
| Administration | 10 | `10.10.10.0/24` |
| Finance | 20 | `10.10.20.0/24` |
| Human Resources | 30 | `10.10.30.0/24` |
| IT Department | 40 | `10.10.40.0/24` |
| Guest | 50 | `10.10.50.0/24` |
| DMZ | 60 | `10.10.60.0/24` |
| Network Management | 70 | `10.10.70.0/24` |

| Object | Address |
|--------|---------|
| Internal Networks | `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24` |
| All private space | `10.10.0.0/16` |
| Approved admin host | `10.10.40.10` |
| DMZ web server | `10.10.60.10` (public: `203.0.113.3`, static NAT) |
| Management devices | `10.10.70.2` – `10.10.70.4` |
| Firewall outside address | `203.0.113.2` (PAT for internal and guest users) |

---

## 5. Perimeter Firewall Rules

Rules are evaluated **top to bottom; first match wins**. Rule order matters: the specific allows come before the broader denies that would otherwise block them.

| Rule | Source | Destination | Protocol / port | Action | Log |
|------|--------|-------------|-----------------|--------|-----|
| FW-01 | Admin host `10.10.40.10` | Management `10.10.70.0/24` | TCP 22, 443 | ALLOW | Yes |
| FW-02 | Any | Management `10.10.70.0/24` | Any | DENY | Yes |
| FW-03 | Internet | DMZ web server `10.10.60.10` | TCP 443 | ALLOW | Yes |
| FW-04 | Internet | Any internal zone | Any | DENY | Yes |
| FW-05 | Internal Networks | DMZ web server `10.10.60.10` | TCP 443 | ALLOW | No |
| FW-06 | DMZ `10.10.60.0/24` | Internal Networks, Management | Any (new connections) | DENY | Yes |
| FW-07 | DMZ `10.10.60.0/24` | Internet | TCP 80, 443; TCP/UDP 53 | ALLOW | No |
| FW-08 | Guest `10.10.50.0/24` | Internet | TCP 80, 443; TCP/UDP 53 | ALLOW | No |
| FW-09 | Guest `10.10.50.0/24` | All private space `10.10.0.0/16` | Any | DENY | Yes |
| FW-10 | Internal Networks | Internet | TCP 80, 443; TCP/UDP 53 | ALLOW | No |
| FW-11 | Any | Any | Any | DENY (default) | Yes |

Rules are written with private (post-NAT) addresses. Exact NAT handling depends on the firewall platform.

---

## 6. Core Switch ACLs (Inter-VLAN)

Applied **inbound** on each department VLAN interface.

| Rule | Source | Destination | Action | Log |
|------|--------|-------------|--------|-----|
| ACL-01 | Finance `10.10.20.0/24` | HR `10.10.30.0/24` | DENY | Yes |
| ACL-02 | HR `10.10.30.0/24` | Finance `10.10.20.0/24` | DENY | Yes |
| ACL-03 | Finance, HR | Administration, IT VLANs | DENY | Yes |
| ACL-04 | Administration, IT | Finance, HR VLANs | DENY | Yes |
| ACL-05 | Administration `10.10.10.0/24` | IT `10.10.40.0/24` | DENY | Yes |
| ACL-06 | IT `10.10.40.0/24` | Administration `10.10.10.0/24` | DENY | Yes |
| ACL-07 | Any department VLAN | Everything else | PERMIT | No |

ACL-07 only passes traffic on to the firewall, where FW rules above decide whether it is allowed (internet, DMZ, management). If a legitimate business need appears (for example, IT support access), add a specific permit **above** the relevant deny and document it.

---

## 7. Rule Justification

| Rule | Purpose |
|------|---------|
| FW-01 | Lets only the approved admin host administer network devices, over encrypted protocols |
| FW-02 | Blocks everyone else from the management zone, and is placed after FW-01 so the admin host is not blocked |
| FW-03 | Publishes only HTTPS on the web server; no other service is reachable from the internet |
| FW-04 | Explicit, logged block of unsolicited internet traffic to internal zones |
| FW-05 | Lets employees reach the company web server |
| FW-06 | A compromised DMZ server cannot start connections to internal or management systems |
| FW-07 | Allows the web server to fetch updates and resolve DNS; nothing else |
| FW-08 | Gives guests basic web browsing and DNS only |
| FW-09 | Blocks guests from every internal, DMZ and management address |
| FW-10 | Lets employees browse the web and resolve DNS |
| FW-11 | Default deny: anything not explicitly allowed is blocked and logged |
| ACL-01 – 06 | Isolate departments from one another, with Finance and HR (most sensitive) fully separated |
| ACL-07 | Passes remaining traffic to the firewall, so only one place decides zone access |

The Management zone has no rule allowing it to reach the internet, so it is blocked by FW-11. If a management system needs updates or NTP, add a narrow, documented exception.

---

## 8. Security Considerations

| Area | Requirement |
|------|-------------|
| Stateful inspection | Track established connections and allow return traffic only; no arbitrary inbound connections |
| Secure management | SSH (v2) and HTTPS only; Telnet and plain HTTP disabled; restrict VTY access to `10.10.40.10` |
| Anti-spoofing | Drop packets arriving on the outside interface with private (RFC 1918) source addresses; enable uRPF where supported |
| Logging | Send logs to the management server `10.10.70.10`; review denied traffic and admin logins regularly |
| ICMP | Permit only where needed for troubleshooting; log unexpected ICMP from untrusted zones |
| DHCP and DNS | DHCP stays inside each VLAN (not forwarded across zones); guests use public DNS, never internal DNS |
| Rule maintenance | Review rules on a schedule; remove unused rules and document every exception |

---

## 9. Expected Test Results

These cases are meant to be validated in a simulator and recorded in [`traffic-analysis.md`](traffic-analysis.md).

| Test | Expected result | Rule |
|------|-----------------|------|
| Guest `10.10.50.10` → Finance PC `10.10.20.10` | Blocked | FW-09 |
| Guest → internet web (TCP 443) | Allowed | FW-08 |
| Internet → web server `203.0.113.3` TCP 443 | Allowed | FW-03 |
| Internet → web server TCP 22 | Blocked | FW-04 |
| DMZ web server → HR PC `10.10.30.10` | Blocked | FW-06 |
| Finance PC → HR PC | Blocked | ACL-01 |
| Admin PC `10.10.10.10` → firewall SSH `10.10.70.3` | Blocked | FW-02 |
| IT Admin PC `10.10.40.10` → firewall SSH `10.10.70.3` | Allowed | FW-01 |
| Employee → web server TCP 443 | Allowed | FW-05 |

---

## 10. Scope and Limitations

This is a conceptual policy for an educational lab, not a vendor-specific configuration. No production firewall has been configured. Final implementation must account for platform syntax, stateful tracking, NAT, routing and rule order, and the policy must be validated in a simulator or controlled test before any real use.

---

## 11. Conclusion

Default-deny rules, clear separation between departments, a tightly controlled DMZ and restricted management access reduce exposure and limit the impact of a compromised system. Splitting enforcement between the perimeter firewall and the core switch ACLs ensures every traffic path is covered by a rule.
