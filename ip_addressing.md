# IP Addressing Plan

> Simulated addressing plan for the network security lab.
> Related files: [`topology/network-topology.md`](topology/network-topology.md) · [`firewall-acl-rules.md`](firewall-acl-rules.md) · [`traffic-analysis.md`](traffic-analysis.md) · [`findings.md`](findings.md)

---

## 1. Overview

This document defines the IP addressing scheme for the fictional organization described in the network topology design. It uses private IPv4 addressing with one subnet per VLAN so that departments, guests, public-facing systems and network management stay separated and can be controlled with firewall and ACL rules.

---

## 2. Addressing Scheme

| Item | Value |
|------|-------|
| Internal address space | `10.10.0.0/16` (RFC 1918 private range) |
| Subnet size | `/24` per VLAN (255.255.255.0) |
| Numbering convention | VLAN ID = third octet (VLAN 20 → `10.10.20.0/24`) |
| Gateway convention | First usable address (`.1`) in every subnet |

The VLAN-ID-equals-third-octet convention makes an address easy to read: `10.10.20.x` is always Finance.

---

## 3. VLAN and Subnet Allocation

| VLAN ID | Zone | Subnet | Gateway | Gateway lives on |
|---------|------|--------|---------|------------------|
| 10 | Administration | `10.10.10.0/24` | `10.10.10.1` | Core L3 switch |
| 20 | Finance | `10.10.20.0/24` | `10.10.20.1` | Core L3 switch |
| 30 | Human Resources | `10.10.30.0/24` | `10.10.30.1` | Core L3 switch |
| 40 | IT Department | `10.10.40.0/24` | `10.10.40.1` | Core L3 switch |
| 50 | Guest | `10.10.50.0/24` | `10.10.50.1` | Perimeter firewall |
| 60 | DMZ | `10.10.60.0/24` | `10.10.60.1` | Perimeter firewall |
| 70 | Network Management | `10.10.70.0/24` | `10.10.70.1` | Perimeter firewall |

Guest, DMZ and Management gateways sit on the firewall so their traffic is always filtered, as described in the topology design.

---

## 4. Subnet Details (/24)

| Property | Value |
|----------|-------|
| Subnet mask | 255.255.255.0 |
| Total addresses | 256 |
| Usable hosts | 254 (`.1` to `.254`) |
| Network address | `.0` |
| Broadcast address | `.255` |

---

## 5. Address Ranges Within Each Subnet

| Range | Use |
|-------|-----|
| `.1` | Default gateway |
| `.2` – `.99` | Static: infrastructure and designated systems |
| `.100` – `.199` | DHCP pool (Admin, Finance, HR, IT) |
| `.200` – `.254` | Reserved for future use |

Exceptions:

- **Guest (VLAN 50):** DHCP only, pool `10.10.50.10` – `10.10.50.250`, short lease time.
- **DMZ (VLAN 60) and Management (VLAN 70):** static addresses only, no DHCP.

---

## 6. Link and Public Addressing (Proposed)

| Link | Subnet | Addresses |
|------|--------|-----------|
| Firewall ↔ Core L3 switch (routed link) | `10.10.255.0/30` | Firewall `.1`, Core switch `.2` |
| Edge router ↔ Firewall (simulated public side) | `203.0.113.0/28` | Edge router `.1`, Firewall outside `.2`, Web server public (static NAT) `.3` |

- `203.0.113.0/24` is a documentation range (RFC 5737), safe to use for simulated "public" addresses.
- Internal and guest users reach the internet through NAT on the firewall outside address.
- The core switch uses `10.10.255.1` as its default route; the firewall routes `10.10.10.0/24` – `10.10.40.0/24` via `10.10.255.2`.

---

## 7. Example Device Allocation

| Device | IP address | VLAN | Assignment |
|--------|-----------|------|------------|
| Administration PC | `10.10.10.10` | 10 | Static (example) |
| Finance PC | `10.10.20.10` | 20 | Static (example) |
| HR PC | `10.10.30.10` | 30 | Static (example) |
| IT Administrator PC | `10.10.40.10` | 40 | Static (approved admin host) |
| Guest device | `10.10.50.10` | 50 | DHCP |
| Public web server | `10.10.60.10` | 60 | Static |
| Network management server | `10.10.70.10` | 70 | Static |

Network device management addresses (VLAN 70):

| Device | Management IP |
|--------|---------------|
| Edge router | `10.10.70.2` |
| Perimeter firewall | `10.10.70.3` |
| Core L3 switch | `10.10.70.4` |

Illustrative assignments for the simulated environment. In practice, user PCs would normally use DHCP.

---

## 8. Addressing and Security Considerations

| Area | Consideration |
|------|---------------|
| Department separation | Each department has its own subnet, so ACLs and firewall rules can target one department precisely |
| Guest isolation | Guests use a separate subnet and are denied access to all internal subnets |
| DMZ protection | The DMZ subnet cannot initiate connections to internal subnets |
| Management protection | Only the approved admin host (`10.10.40.10`) and the management server may reach VLAN 70 |
| IP management | Static addresses for infrastructure and servers, DHCP for user and guest devices |
| Documentation | Keep this plan and the ACLs in `firewall-acl-rules.md` consistent; every rule refers to the subnets above |

---

## 9. Scope and Limitations

This is a simulated design. The allocations are proposed and have not been deployed or tested on physical equipment. A real implementation may need changes based on equipment, routing design, DHCP configuration and firewall policy. For example, small zones like the DMZ and Management could use smaller subnets (such as `/27`) to reduce wasted address space. `/24` is kept here for consistency and simplicity.

---

## 10. Conclusion

A consistent addressing plan, with one subnet per zone and a VLAN ID matching the third octet, makes the network easier to document, secure and troubleshoot. It also gives the firewall rules and the traffic analysis a clear, readable foundation.
