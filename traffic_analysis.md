# Network Traffic Analysis

> Simulated, log-based traffic investigation for the network security lab.
> Related files: [`topology/network-topology.md`](topology/network-topology.md) · [`ip-addressing.md`](ip-addressing.md) · [`firewall-acl-rules.md`](firewall-acl-rules.md) · [`findings.md`](findings.md)

| | |
|---|---|
| **Investigation type** | Simulated network traffic analysis |
| **Environment** | Fictional corporate network |
| **Approach** | Log-based investigation |
| **Data** | 11 constructed events (not real captures) |

---

## 1. Overview

This document analyzes simulated firewall and switch log events to check whether network traffic matches the design in the topology, addressing and firewall documents. It looks for:

- Unauthorized connection attempts between zones
- Port scanning or service discovery indicators
- Attempts to reach management systems
- Policy violations between departments
- Exposure of internal resources

> **Important:** All events are constructed examples for educational analysis. They are not extracted from Wireshark, a real firewall or a live network.

---

## 2. Network Environment

| Zone | VLAN | Subnet | Log source |
|------|------|--------|-----------|
| Administration | 10 | `10.10.10.0/24` | Core switch ACL |
| Finance | 20 | `10.10.20.0/24` | Core switch ACL |
| Human Resources | 30 | `10.10.30.0/24` | Core switch ACL |
| IT Department | 40 | `10.10.40.0/24` | Core switch ACL |
| Guest | 50 | `10.10.50.0/24` | Perimeter firewall |
| DMZ | 60 | `10.10.60.0/24` | Perimeter firewall |
| Network Management | 70 | `10.10.70.0/24` | Perimeter firewall |

**Key addresses**

| Object | Address |
|--------|---------|
| DMZ web server | `10.10.60.10` (public address `203.0.113.3`, static NAT) |
| Firewall outside interface | `203.0.113.2` |
| Network management server | `10.10.70.10` |
| Firewall management IP | `10.10.70.3` |
| Approved admin host | `10.10.40.10` |

**External addresses** use documentation-only ranges (RFC 5737) and do not represent real infrastructure: `192.0.2.80` (an external website), `198.51.100.25` and `198.51.100.77` (external sources).

---

## 3. Analysis Methodology

| Step | Activity |
|------|----------|
| 1. Identify | Record source, destination, protocol, port, action and the log source |
| 2. Baseline | Compare each event with the expected behavior in `firewall-acl-rules.md` |
| 3. Detect anomalies | Look for unexpected destinations, repeated attempts, multi-port access and cross-zone traffic |
| 4. Evaluate | Classify as normal, policy violation or suspicious |
| 5. Document | Record impact, recommended action and what would confirm or rule out a concern |

---

## 4. Simulated Traffic Events

| ID | Time (UTC) | Source | Destination | Protocol / port | Action | Rule matched | Log source |
|----|-----------|--------|-------------|-----------------|--------|--------------|-----------|
| EVT-01 | 09:00:12 | `10.10.10.10` | `192.0.2.80` | TCP 443 | ALLOW | FW-10 | Firewall |
| EVT-02 | 09:02:45 | `10.10.20.10` | `192.0.2.80` | TCP 443 | ALLOW | FW-10 | Firewall |
| EVT-03 | 09:05:18 | `10.10.50.10` | `10.10.20.10` | TCP 445 | DENY | FW-09 | Firewall |
| EVT-04 | 09:07:32 | `198.51.100.25` | `203.0.113.3` | TCP 443 | ALLOW | FW-03 | Firewall |
| EVT-05 | 09:07:35 | `198.51.100.25` | `203.0.113.3` | TCP 22 | DENY | FW-04 | Firewall |
| EVT-06 | 09:07:38 | `198.51.100.25` | `203.0.113.3` | TCP 3389 | DENY | FW-04 | Firewall |
| EVT-07 | 09:10:22 | `10.10.30.10` | `10.10.20.10` | TCP 445 | DENY | ACL-02 | Core switch |
| EVT-08 | 09:12:41 | `10.10.40.10` | `10.10.70.10` | TCP 22 | ALLOW | FW-01 | Firewall |
| EVT-09 | 09:15:09 | `198.51.100.77` | `203.0.113.2` | TCP 22 | DENY | FW-11 | Firewall |
| EVT-10 | 09:18:56 | `10.10.50.10` | `10.10.60.10` | TCP 443 | DENY | FW-09 | Firewall |
| EVT-11 | 09:21:03 | `10.10.10.10` | `10.10.70.3` | TCP 22 | DENY | FW-02 | Firewall |

**Notes**

- Inbound events show the **public** web server address (`203.0.113.3`) because the firewall logs the packet before NAT.
- Ports: 22 = SSH, 443 = HTTPS, 445 = SMB (Windows file sharing), 3389 = RDP.
- EVT-07 comes from the **core switch ACL log**, not the firewall, because HR-to-Finance traffic is routed by the core switch and never reaches the firewall.

---

## 5. Investigation Cases

### Case 01: Normal HTTPS Browsing (EVT-01, EVT-02)

**Observation:** Administration and Finance workstations open HTTPS connections to an external website.

**Analysis:** Outbound web traffic is expected and matches FW-10. An allowed connection does not prove the destination is trustworthy.

**Assessment:** Normal. No action needed beyond routine web filtering and DNS monitoring.

**To verify:** Check the destination's reputation if it appears in other alerts.

---

### Case 02: Guest Device Probing Internal Systems (EVT-03, EVT-10)

**Observation:** A guest device (`10.10.50.10`) tries SMB to a Finance workstation, then later HTTPS to the DMZ web server's private address. Both are denied by FW-09.

**Analysis:** Guests should only reach the internet. SMB toward an internal host is a common way to look for file shares and is not something a visitor's device needs. The HTTPS attempt to the private address may be a misconfigured device or curiosity; guests can still reach the public website through the internet.

**Possible ATT&CK technique:** T1021.002 (SMB / Windows Admin Shares), if the intent was lateral movement.

**Assessment:** Policy violation; **suspicious**, because two internal targets were attempted in about 13 minutes.

**Recommended actions**
- Keep guest isolation (FW-09) and its logging enabled
- Identify the device (MAC address, DHCP lease) and check for further attempts
- Alert on any guest-to-internal deny

**What would confirm malicious intent:** repeated attempts, sweeps across many internal addresses, or the same device appearing elsewhere in the logs.

---

### Case 03: External Probing of the Web Server (EVT-04, EVT-05, EVT-06)

**Observation:** `198.51.100.25` connects to the web server on 443 (allowed), then 22 and 3389 (denied) within six seconds.

**Analysis:** Trying several services in a short time is consistent with service discovery. The HTTPS connection matches the public web policy, and the SSH and RDP denials show administrative services are not exposed. Since only port 443 is reachable, the attempt gained little.

**Possible ATT&CK technique:** T1046 (Network Service Discovery).

**Assessment:** **Suspicious, low impact.** This is probing, not a confirmed attack.

**Recommended actions**
- Keep only TCP 443 published (FW-03) and confirm no other services listen on the web server
- Alert when one source hits three or more different ports in 60 seconds
- Review the source's earlier history and consider temporary blocking if it continues

**What would confirm a scan:** many more ports or hosts from the same source, or an identical pattern from several sources.

---

### Case 04: HR Workstation to Finance Workstation (EVT-07)

**Observation:** An HR workstation tries SMB to a Finance workstation. The core switch ACL (ACL-02) denies it.

**Analysis:** Finance and HR should not communicate directly, so this is a departmental isolation violation. It may be a misconfigured shortcut or mapped drive, or an early sign of lateral movement from a compromised HR machine.

**Possible ATT&CK technique:** T1021.002 (SMB / Windows Admin Shares).

**Assessment:** Policy violation; **needs context**. A single event is not enough to say it is malicious.

**Recommended actions**
- Ask whether the HR user has a legitimate need to reach Finance resources
- Check the HR host for other unusual activity
- Allow exceptions only through documented, approved rules
- Make sure core switch ACL logs are forwarded to the central log server

---

### Case 05: Management Access, Authorized vs. Unauthorized (EVT-08, EVT-11)

**Observation:**
- EVT-08: the approved admin host `10.10.40.10` connects over SSH to the management server and is allowed (FW-01).
- EVT-11: an Administration PC (`10.10.10.10`) tries SSH to the firewall's management address and is denied (FW-02).

**Analysis:** EVT-08 is the intended administrative path. EVT-11 comes from a regular user workstation that has no reason to administer network devices.

**Assessment:** EVT-08 is **normal**; EVT-11 is a **high-priority policy violation** because it targets the management plane.

**Recommended actions**
- Alert on every denied connection to `10.10.70.0/24`
- Investigate the source host and its user immediately
- Confirm that VTY access on network devices is limited to `10.10.40.10`
- Review admin login logs for the same period

---

### Case 06: External SSH to the Firewall (EVT-09)

**Observation:** `198.51.100.77` tries SSH to the firewall's outside address. The default-deny rule (FW-11) blocks it.

**Analysis:** Internet-facing SSH attempts against network devices are common background noise, but management interfaces must never be reachable from outside. The block shows the management plane is not exposed.

**Possible ATT&CK technique:** T1133 (External Remote Services), if the attacker was looking for exposed remote access.

**Assessment:** **Suspicious but routine.** A single blocked attempt is low risk.

**Recommended actions**
- Keep device management disabled on the outside interface
- Alert on repeated attempts, then consider rate limiting or temporary blocking
- Confirm that SSH is enabled only on the management interface

---

## 6. Summary of Findings

| Case | Events | Type | Assessment | Priority |
|------|--------|------|------------|----------|
| 01 | EVT-01, 02 | Normal web traffic | Benign | None |
| 02 | EVT-03, 10 | Guest to internal and DMZ | Policy violation, suspicious | Medium |
| 03 | EVT-04 to 06 | External multi-port probing | Suspicious, low impact | Medium |
| 04 | EVT-07 | HR to Finance SMB | Policy violation, needs context | Medium |
| 05 | EVT-08, 11 | Management access | Normal / high-priority violation | High (EVT-11) |
| 06 | EVT-09 | External SSH to firewall | Suspicious, routine | Low |

Priority is an illustrative triage level, not a measured risk score.

---

## 7. Detection Ideas

| Detection | Trigger |
|-----------|---------|
| Guest to internal | Any DENY from `10.10.50.0/24` to `10.10.0.0/16` |
| Port scan | One source denied on 3 or more ports within 60 seconds |
| Management access | Any DENY to `10.10.70.0/24`, or an ALLOW from a source other than `10.10.40.10` |
| Department isolation | Any ACL-01 to ACL-06 deny logged on the core switch |
| External management | Any inbound attempt to the firewall's outside address on TCP 22 or 443 |

---

## 8. Recommendations

- **Segmentation:** keep separate VLANs for departments, guests, DMZ and management
- **Default deny:** allow only explicitly authorized traffic
- **Central logging:** send firewall and core switch logs to the management server so events from both sources can be correlated
- **Alerting:** implement the detections above and review denied traffic regularly
- **Management security:** restrict administrative access to approved hosts over SSH/HTTPS
- **DMZ hardening:** publish only required services and block DMZ-to-internal connections

---

## 9. Limitations

This analysis uses manually constructed records. It does **not** include:

- Real packet captures
- Live network monitoring
- Real firewall event collection
- Deep packet inspection
- Confirmed malicious activity
- Verified attacker attribution

A denied connection does not automatically prove malicious intent, and an allowed connection does not prove the traffic is safe. Real monitoring tools and testing in a simulator would be required to confirm these findings.

---

## 10. Conclusion

The simulated events show how source and destination addresses, ports, actions and matched rules can be combined with a documented security policy to separate normal traffic from policy violations and suspicious activity. Linking each event to a specific rule and log source also shows where each control is enforced, and that central logging is needed to see the full picture.
