# Network Security Lab

A simulated enterprise network security project covering network topology design, IP addressing, segmentation, firewall and ACL policy, traffic analysis and a security assessment, all built around a fictional medium-sized organization.

![Status](https://img.shields.io/badge/status-documentation%20%26%20simulated%20analysis-blue)
![Category](https://img.shields.io/badge/category-network%20security%20%7C%20blue%20team-informational)
![Scope](https://img.shields.io/badge/scope-educational%20portfolio-lightgrey)

---

## Overview

This project shows how an organization can structure its network, separate departments and public-facing systems, restrict communication with explicit rules, and then check whether those controls hold up by examining traffic and reviewing the design.

Each document builds on the previous one, so the whole repository reads as a single network security case study:

**design → addressing → policy → traffic analysis → findings**

> **Scope note:** this is a design-and-documentation project. Policies are proposed, and traffic records are manually constructed. No packet captures, live monitoring or deployed equipment are claimed. See [Limitations](#limitations).

---

## Quick Facts

| | |
|---|---|
| **Environment** | Fictional medium-sized organization |
| **Zones** | 7 (Administration, Finance, HR, IT, Guest, DMZ, Management) |
| **Address space** | `10.10.0.0/16`, one `/24` per VLAN |
| **Firewall policy** | 11 firewall rules + 7 core switch ACLs, default deny |
| **Traffic events analyzed** | 11 simulated events, 6 investigation cases |
| **Assessment result** | 7 findings (1 High, 4 Medium, 2 Low) + 5 control validation results |
| **Author** | Neel Shrimali |

---

## Network Architecture

```text
                    INTERNET
                       |
                 [Edge Router]
                       |
               [Perimeter Firewall]
          /        |         \         \
        DMZ      Guest    Management    |
      VLAN 60   VLAN 50    VLAN 70      |
                                  [Core L3 Switch]
                                        |
                      +-------+---------+--------+
                      |       |         |        |
                    Admin  Finance      HR       IT
                    VLAN 10 VLAN 20   VLAN 30  VLAN 40
```

| VLAN | Zone | Subnet | Gateway on |
|------|------|--------|-----------|
| 10 | Administration | `10.10.10.0/24` | Core L3 switch |
| 20 | Finance | `10.10.20.0/24` | Core L3 switch |
| 30 | Human Resources | `10.10.30.0/24` | Core L3 switch |
| 40 | IT Department | `10.10.40.0/24` | Core L3 switch |
| 50 | Guest | `10.10.50.0/24` | Perimeter firewall |
| 60 | DMZ | `10.10.60.0/24` | Perimeter firewall |
| 70 | Network Management | `10.10.70.0/24` | Perimeter firewall |

**Key design decision:** the Guest, DMZ and Management zones connect directly to the firewall, so their traffic is always filtered. Department VLANs are routed by the core switch and separated with ACLs.

---

## Security Controls

| Control | Implementation |
|---------|----------------|
| **Network segmentation** | Dedicated VLAN and subnet per department and service zone |
| **Least privilege** | Only explicitly authorized traffic is allowed |
| **Default deny** | Final rule blocks and logs anything unmatched |
| **Guest isolation** | Guests can reach the internet only, never internal subnets |
| **DMZ protection** | Only HTTPS to the web server; the DMZ cannot start connections to internal networks |
| **Secure management** | Administration only from an approved host over SSH/HTTPS |
| **Logging** | Denied and administrative traffic logged for review |

---

## Repository Structure

```text
network-security-lab/
├── README.md
├── topology/
│   └── network-topology.md
├── ip-addressing.md
├── firewall-acl-rules.md
├── traffic-analysis.md
└── findings.md
```

| File | What it contains |
|------|------------------|
| [`topology/network-topology.md`](topology/network-topology.md) | Zones, architecture, logical diagram, VLAN summary, traffic flow policy |
| [`ip-addressing.md`](ip-addressing.md) | Subnets, gateways, host ranges, link addressing, example devices |
| [`firewall-acl-rules.md`](firewall-acl-rules.md) | Firewall rules, core switch ACLs, justification, expected test results |
| [`traffic-analysis.md`](traffic-analysis.md) | 11 simulated events, 6 investigation cases, detection ideas |
| [`findings.md`](findings.md) | Control validation results, 7 findings, remediation roadmap |

**Suggested reading order:** topology → IP addressing → firewall rules → traffic analysis → findings.

---

## Traffic Analysis Cases

| Case | Scenario | Assessment |
|------|----------|------------|
| 01 | Normal HTTPS browsing | Benign |
| 02 | Guest device probing internal and DMZ systems | Policy violation, suspicious |
| 03 | External multi-port probing of the web server | Suspicious, low impact |
| 04 | HR workstation reaching Finance over SMB | Policy violation, needs context |
| 05 | Management access: approved admin vs. user PC | Normal / high-priority violation |
| 06 | External SSH attempt against the firewall | Suspicious, routine |

Each event is mapped to the rule that handled it and the log source (firewall or core switch), with recommended actions and what would confirm a real threat.

---

## Assessment Findings

| ID | Finding | Severity |
|----|---------|----------|
| NS-01 | Admin access depends on a host in a user VLAN | High |
| NS-02 | Layer 2 attack surface not addressed | Medium |
| NS-03 | DMZ outbound access broad, public traffic uninspected | Medium |
| NS-04 | Inter-department traffic uses stateless ACLs | Medium |
| NS-05 | Monitoring and validation incomplete | Medium |
| NS-06 | Single points of failure | Low |
| NS-07 | Broad outbound access, no filtering | Low |

In all 11 simulated events the designed controls blocked the unauthorized traffic. The findings are **design-level gaps** to address, not confirmed vulnerabilities. Details, evidence, ISO/IEC 27001:2022 control mappings and a remediation roadmap are in [`findings.md`](findings.md).

---

## Methodology

1. Design the network topology and security zones
2. Define VLANs and IP addressing
3. Write firewall and ACL policy with explicit rule order
4. Analyze simulated traffic against the policy
5. Review the design and identify weaknesses
6. Document findings and prioritized remediation

---

## Skills Demonstrated

- Network architecture and segmentation design
- IPv4 subnetting and address planning
- Firewall rule and ACL design (rule order, NAT awareness, stateful vs. stateless enforcement)
- Log-based traffic analysis and triage
- Security assessment, risk rating and remediation planning
- Technical documentation

**Concepts and tools:** IPv4, VLANs, TCP/IP, firewalls, ACLs, NAT, network traffic analysis, MITRE ATT&CK references, ISO/IEC 27001:2022 Annex A references.

---

## Limitations

- All organizations, addresses and traffic records are fictional or illustrative.
- The firewall and ACL rules are conceptual, not vendor-specific configuration.
- Traffic records are manually constructed; there are no real packet captures or live monitoring.
- Nothing has been deployed or tested on real or simulated equipment yet.
- Findings and severity ratings are preliminary and qualitative.

---

## Future Improvements

- [ ] Build the topology in Cisco Packet Tracer or GNS3
- [ ] Capture and examine real traffic with Wireshark
- [ ] Test VLAN isolation and ACL behavior and record the results
- [ ] Run controlled connectivity and segmentation tests
- [ ] Automate log analysis
- [ ] Update findings with validated evidence

---

## Disclaimer

This project is for educational and portfolio purposes only. No unauthorized access or testing of any real network was performed.

---

**Author:** Neel Shrimali · **Category:** Cybersecurity | Network Security | Blue Team
