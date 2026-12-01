# Project 01 — Small Office Network Infrastructure

> **Status:** Lab blueprint / evidence not captured yet. Change this status only after you build and test the Packet Tracer file. Do not claim a test passed until you have recorded its actual result.

## 1. Project overview
**Project title:** Small Office Network Infrastructure with VLAN Segmentation, Inter-VLAN Routing, DHCP, DNS, NAT, and Guest Isolation  
**Project type:** Individual simulated networking lab  
**Platform:** Cisco Packet Tracer [version]  
**Role:** Network design, configuration, testing, troubleshooting, and documentation  
**Date:** [DD Month YYYY – DD Month YYYY]  
**Project file:** `SmallOfficeNetwork_Final.pkt`

### Executive summary
[Write 3–5 sentences after completion. State what you designed, how many VLANs you implemented, which services/policies were configured, and what your test evidence proves.]

## 2. Business scenario and requirements
A small office needs to separate Administration, Operations, Guest, Server, and Management traffic. Guest devices should not reach private office networks, but should be able to ping their own gateway and query the lab DNS service, while authorized office users need internal DNS/HTTP services. Internal clients should receive addressing automatically and access a simulated external endpoint through NAT.

**Functional requirements**
- [ ] Separate the five functional networks using VLANs 10, 20, 30, 40, and 99.
- [ ] Route between VLANs using router-on-a-stick.
- [ ] Provide DHCP for Admin, Operations, and Guest clients.
- [ ] Provide a static server with DNS and HTTP services.
- [ ] Translate inside traffic to the WAN interface using NAT overload.
- [ ] Allow Guest DNS queries to the lab DNS server but block Guest access to private office subnets.
- [ ] Restrict switch SSH management to the Admin subnet (optional if supported by your Packet Tracer IOS image).
- [ ] Disable unused switch access ports.

## 3. Topology and design decisions
[Insert `topology-design.png` as the logical design, then insert your own Packet Tracer screenshot as implementation evidence. They are different artifacts.]

**Design decisions:**
- A 2960 Layer-2 switch provides access VLANs and one 802.1Q trunk.
- A 2911 router provides subinterfaces for inter-VLAN routing and DHCP.
- A separate ISP-SIM router loopback represents an external test destination. The documentation-only addresses are not real Internet connectivity.
- The Server-PT has static address `192.168.40.10/24` and provides DNS + HTTP for the lab.
- VLAN 999 is reserved as the trunk native/unused VLAN and has no endpoint subnet.

## 4. Addressing and VLAN plan
Attach `IP_ADDRESSING_PLAN.csv`. Record the actual DHCP leases in the test matrix. Do not publish credentials or private network details from your internship/employer.

## 5. Configuration summary
**Switching:** VLAN database, access-port assignment, 802.1Q trunk, native VLAN 999, management SVI, unused-port shutdown.  
**Routing:** router-on-a-stick subinterfaces for VLANs 10/20/30/40/99.  
**Services:** DHCP pools for VLANs 10/20/30; static DNS/HTTP server in VLAN 40.  
**Security:** Guest inbound ACL permits DNS to `192.168.40.10`, denies private network destinations, and permits other destinations for simulated external access.  
**WAN:** default route to ISP-SIM and NAT overload on R1 G0/1.  
**Management:** SSH from Admin subnet only, when supported by the PT IOS image.

Insert configuration evidence with secrets masked. Do not paste enable secrets, local user passwords, or RSA private key material.

## 6. Testing and validation
Attach the completed `TESTING_MATRIX.csv`. Summarize only real results:

| Test | Expected result | Actual result | Evidence |
|---|---|---|---|
| Admin DHCP | 192.168.10.0/24 lease | [fill] | [filename] |
| Operations DHCP | 192.168.20.0/24 lease | [fill] | [filename] |
| Guest DHCP | 192.168.30.0/24 lease | [fill] | [filename] |
| Inter-VLAN | Admin reaches Ops/server as permitted | [fill] | [filename] |
| Internal DNS/HTTP | intranet.office.lab resolves and web page loads for office clients | [fill] | [filename] |
| Guest isolation | Guest cannot reach private office networks | [fill] | [filename] |
| Guest external simulation | Guest reaches 198.51.100.1 | [fill] | [filename] |
| NAT | R1 shows translations | [fill] | [filename] |

## 7. Troubleshooting case
**Case title:** Guest client was placed in the wrong VLAN and received an Operations address.

**Symptom:** [Record what the Guest PC actually displayed after DHCP.]  
**Impact in the lab:** [Explain which intended policy/behavior was not being tested correctly.]  
**Initial hypothesis:** The access port Fa0/3 may be assigned to VLAN 20 instead of VLAN 30.  
**Diagnostic commands:** `show vlan brief`, `show interfaces fa0/3 switchport`, and `ipconfig /all` on PC-GUEST.  
**Root cause:** [Fill only after verification.]  
**Corrective action:** `interface fa0/3` → `switchport mode access` → `switchport access vlan 30`.  
**Validation:** Renew DHCP on Guest PC; verify a 192.168.30.x lease; repeat Guest isolation tests.  
**Evidence:** E20 before, E21 diagnosis, E22 correction, E23 after.

## 8. Results and conclusion
[Summarize passed / failed / not tested items based on the testing matrix. Mention any feature that Packet Tracer or the selected IOS image did not support.]

## 9. Limitations and next improvements
- This is a Packet Tracer simulation, not a production deployment.
- The ISP router and loopback are only an external-network simulation; they do not prove real Internet access.
- [Record any Packet Tracer feature limitations or test cases not completed.]
- Possible next iteration: add a second switch, redundant uplinks, port-security, syslog/NTP, or a monitoring server in a separate lab.

## 10. Skills demonstrated
Only retain skills that you personally configured and can explain in an interview: VLANs, 802.1Q trunking, router-on-a-stick, DHCP, DNS, NAT/PAT, standard/extended ACL, SSH device management, troubleshooting, and technical documentation.

## 11. Deliverables
- [ ] Final `.pkt` opens successfully.
- [ ] Topology screenshot and logical design are included.
- [ ] Configuration screenshots are included with credentials masked.
- [ ] Testing matrix is completed and matches screenshots.
- [ ] Troubleshooting before/diagnosis/after evidence is included.
- [ ] Case study PDF is exported from this filled document.
- [ ] README explains how to open the Packet Tracer file and the lab scope.
