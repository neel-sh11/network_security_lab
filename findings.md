# Network Security Assessment Findings

> Findings from the simulated network security assessment of a fictional corporate network.
> Related files: [`topology/network-topology.md`](topology/network-topology.md) · [`ip-addressing.md`](ip-addressing.md) · [`firewall-acl-rules.md`](firewall-acl-rules.md) · [`traffic-analysis.md`](traffic-analysis.md)

| | |
|---|---|
| **Assessment type** | Simulated network security assessment |
| **Environment** | Fictional corporate network |
| **Approach** | Architecture review and simulated traffic analysis |
| **Status** | Design-level findings; nothing tested on a real network |

---

## 1. Executive Summary

This assessment reviews the network design, addressing plan, firewall and ACL policy, and 11 simulated traffic events.

**Control performance:** in all 11 simulated events, the controls behaved as designed. Guest isolation, department isolation, DMZ restriction and management protection each blocked the unauthorized attempts, and the legitimate traffic was allowed.

**Design gaps:** the review identified **7 improvement areas** in the design itself (1 High, 4 Medium, 2 Low). The most important is that management access depends on a single workstation inside a regular user VLAN. The others cover Layer 2 protections, DMZ outbound access, the stateless ACLs used between departments, incomplete monitoring, and resilience.

These are potential weaknesses in a proposed design, not confirmed vulnerabilities in a live environment.

---

## 2. Scope

**In scope**

- Network topology and security zones
- VLAN and subnet segmentation
- IP addressing
- Firewall rules (FW-01 to FW-11) and core switch ACLs (ACL-01 to ACL-07)
- Simulated traffic events (EVT-01 to EVT-11)

**Out of scope:** any production infrastructure, live network testing, real packet captures, or vulnerability scanning.

---

## 3. Risk Rating Method

Ratings are qualitative and combine the likely **impact** if the weakness were exploited with the **likelihood** that it could be.

| Rating | Meaning |
|--------|---------|
| **High** | Could expose critical systems or enable control of network infrastructure, with a realistic route to exploitation |
| **Medium** | Could weaken segmentation or visibility, or increase exposure under certain conditions |
| **Low** | Limited direct impact; worth fixing to keep controls strong |

These are preliminary assessments, not calculated or validated risk scores.

---

## 4. Control Validation Results (Simulated)

The traffic analysis shows how well the designed controls performed. These are **observations**, not weaknesses.

| ID | Control tested | Events | Result |
|----|----------------|--------|--------|
| OBS-01 | Guest isolation (FW-09) | EVT-03, EVT-10 | Guest attempts to reach Finance and the DMZ were blocked |
| OBS-02 | Department isolation (ACL-02) | EVT-07 | HR to Finance SMB attempt was blocked |
| OBS-03 | DMZ service restriction (FW-03, FW-04) | EVT-04 to 06 | Only HTTPS was allowed; SSH and RDP probes were blocked |
| OBS-04 | Management protection (FW-01, FW-02, FW-11) | EVT-08, EVT-09, EVT-11 | Approved admin host allowed; user PC and external attempts blocked |
| OBS-05 | Normal outbound access (FW-10) | EVT-01, EVT-02 | Web browsing worked as intended |

Several events were still **suspicious** and should trigger alerts in a real network (see [`traffic-analysis.md`](traffic-analysis.md), Detection Ideas): the guest device probing two internal targets, the multi-port probe of the web server, and the user PC attempting SSH to the firewall.

---

## 5. Findings

### NS-01: Administrative access depends on a host in a user VLAN

| | |
|---|---|
| **Severity** | High |
| **Components** | Management zone (VLAN 70), IT VLAN (VLAN 40) |
| **Related rules** | FW-01, FW-02 |
| **Related events** | EVT-08, EVT-11 |
| **Related control** | ISO/IEC 27001:2022 A.8.2 (privileged access rights) |

**Description:** FW-01 allows SSH and HTTPS to the management zone only from `10.10.40.10`, which is a workstation in the IT VLAN, a network shared with other user devices. Access is based on a single source IP address.

**Potential impact:** If that workstation is compromised, or its address is spoofed on the IT VLAN, an attacker gains a direct path to the firewall, switches and router. EVT-11 shows that ordinary user PCs already try to reach this zone.

**Recommendations**
- Use a dedicated, hardened administration workstation or jump host located in the management zone
- Require multi-factor authentication and named admin accounts
- Log and review all administrative sessions
- Keep FW-01 limited to that single host

---

### NS-02: Layer 2 attack surface not addressed in the design

| | |
|---|---|
| **Severity** | Medium |
| **Components** | Access switches, trunks, all VLANs |
| **Related control** | ISO/IEC 27001:2022 A.8.22 (segregation of networks) |

**Description:** Segmentation relies on VLANs, but the design does not describe protection against VLAN hopping, ARP spoofing, DHCP spoofing or rogue devices.

**Potential impact:** An attacker or misconfigured device on one VLAN could bypass segmentation, intercept traffic or hand out false addresses, weakening the controls in the firewall rules.

**Recommendations**
- Disable unused switch ports and trunk negotiation (DTP)
- Use a dedicated unused native VLAN and prune trunks to the VLANs they need
- Enable port security, DHCP snooping and Dynamic ARP Inspection
- Document these settings in the topology design

---

### NS-03: DMZ outbound access is broad and public traffic is uninspected

| | |
|---|---|
| **Severity** | Medium |
| **Component** | DMZ web server (VLAN 60) |
| **Related rules** | FW-03, FW-07 |
| **Related events** | EVT-04 to EVT-06 |
| **Related control** | ISO/IEC 27001:2022 A.8.20 (network security) |

**Description:** FW-07 lets the DMZ reach any internet destination on TCP 80/443 and DNS. The web server's inbound HTTPS (FW-03) is allowed without any application-layer inspection.

**Potential impact:** If the web server is compromised, the open outbound access could be used for command-and-control or data exfiltration, and web attacks could pass through the allowed HTTPS port.

**Recommendations**
- Restrict DMZ outbound traffic to specific update servers and DNS resolvers
- Add a web application firewall or intrusion prevention for the public service
- Patch regularly and disable unnecessary services
- Alert on unexpected DMZ outbound connections

---

### NS-04: Inter-department traffic is controlled by stateless ACLs

| | |
|---|---|
| **Severity** | Medium |
| **Components** | Core L3 switch, VLANs 10 to 40 |
| **Related rules** | ACL-01 to ACL-07 |
| **Related events** | EVT-07 |
| **Related control** | ISO/IEC 27001:2022 A.8.22 (segregation of networks) |

**Description:** Traffic between Administration, Finance, HR and IT is routed by the core switch and filtered by basic ACLs. Those do not track connection state or inspect traffic, and the firewall never sees it.

**Potential impact:** Rules are easier to misorder or leave incomplete, permitted traffic is not inspected, and ACL logging may be limited or rate-restricted, so attempted lateral movement between departments could be missed.

**Recommendations**
- Route the most sensitive VLANs (Finance and HR) through the firewall
- Verify ACL logging works and is forwarded to central logs
- Review ACL order and hit counters on a schedule
- Document approved exceptions

---

### NS-05: Monitoring and validation are incomplete

| | |
|---|---|
| **Severity** | Medium |
| **Component** | Logging and monitoring |
| **Related control** | ISO/IEC 27001:2022 A.8.15 (logging), A.8.16 (monitoring activities) |

**Description:** Central logging to the management server is proposed but not implemented, and all analysis uses manually constructed records. Logs come from two sources (firewall and core switch) that must be correlated.

**Potential impact:** Without real traffic visibility, scanning, unauthorized access attempts and incidents could go undetected, and the rule set's real behavior remains unproven.

**Recommendations**
- Collect firewall and core switch logs centrally on `10.10.70.10`
- Capture and review real traffic (e.g. Wireshark) in a lab
- Establish baseline traffic patterns
- Implement the alerts listed in `traffic-analysis.md`
- Test the rules and record the actual results

---

### NS-06: Single points of failure

| | |
|---|---|
| **Severity** | Low |
| **Components** | Perimeter firewall, core switch, edge router |
| **Related control** | ISO/IEC 27001:2022 A.8.14 (redundancy) |

**Description:** The design has one firewall, one core switch and one internet path.

**Potential impact:** A device failure would interrupt all inter-zone traffic or internet access.

**Recommendations**
- Consider a firewall high-availability pair and redundant core links
- Keep backups of all device configurations

---

### NS-07: Broad outbound web and DNS access without filtering

| | |
|---|---|
| **Severity** | Low |
| **Components** | Internal and guest networks |
| **Related rules** | FW-08, FW-10 |
| **Related control** | ISO/IEC 27001:2022 A.8.23 (web filtering) |

**Description:** Internal users and guests can reach any internet destination on web ports and DNS. The design has no web or DNS filtering, and guests are not isolated from each other.

**Potential impact:** Higher exposure to malicious sites and DNS-based threats, and guest devices could attack one another.

**Recommendations**
- Add DNS or web filtering
- Enable wireless client isolation on the guest network
- Apply bandwidth limits to guests

---

## 6. Findings Summary

| ID | Finding | Severity | Related control (ISO/IEC 27001:2022) |
|----|---------|----------|-----------------------------------|
| NS-01 | Admin access depends on a host in a user VLAN | High | A.8.2 |
| NS-02 | Layer 2 attack surface not addressed | Medium | A.8.22 |
| NS-03 | DMZ outbound broad, public traffic uninspected | Medium | A.8.20 |
| NS-04 | Inter-department traffic uses stateless ACLs | Medium | A.8.22 |
| NS-05 | Monitoring and validation incomplete | Medium | A.8.15, A.8.16 |
| NS-06 | Single points of failure | Low | A.8.14 |
| NS-07 | Broad outbound access, no filtering | Low | A.8.23 |

**Total:** 7 findings: 1 High, 4 Medium, 2 Low.

---

## 7. Remediation Roadmap

| Priority | Focus | Findings |
|----------|-------|----------|
| 1 | Protect the management plane | NS-01 |
| 2 | Strengthen segmentation and exposure | NS-02, NS-03, NS-04 |
| 3 | Gain visibility and prove the controls | NS-05 |
| 4 | Improve resilience and hygiene | NS-06, NS-07 |

---

## 8. Overall Assessment

**Strengths of the design**

- Departmental VLAN segmentation with a dedicated subnet per zone
- Guest isolation and DMZ separation on dedicated firewall interfaces
- Default-deny firewall policy with logging
- Management restricted to an approved source and secure protocols
- Consistent documentation across the topology, addressing, rules and analysis

**Main limitation:** none of these controls has been validated on running equipment. The findings are potential risks in a proposed design and simulated events, not confirmed vulnerabilities.

---

## 9. Limitations and Next Steps

- Build the topology in Cisco Packet Tracer or GNS3
- Capture and examine real traffic with Wireshark
- Test the firewall and ACL rules and record actual results
- Run authorized connectivity and segmentation tests in the lab
- Automate log analysis
- Re-assess the findings with real evidence and update their status

---

## 10. Conclusion

The simulated assessment shows that segmentation and default-deny policy block the unauthorized traffic they were designed to stop. It also shows that a good design still has gaps, most importantly around administrative access, Layer 2 protections, DMZ outbound traffic and monitoring. Fixing these and validating the result in a lab would turn this design into a technically proven network security project.
