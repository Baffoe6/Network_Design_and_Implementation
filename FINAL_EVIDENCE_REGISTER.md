# Final evidence register

Audit date: 2 October 2026. The Packet Tracer file was not modified. The 160 screenshots under `evidence/phase1` through `evidence/phase9` were not modified. Capture detail remains in `evidence/EVIDENCE_REGISTER.md`.

Classification counts: 27 KEEP — MAIN REPORT, 109 KEEP — APPENDIX, 10 REDUNDANT, 14 TROUBLESHOOTING EVIDENCE.

A preferred appendix subset of 44 figures is marked Preferred. Those are the appendix figures to draw on first. The other appendix figures stay filed for a point that needs that exact command.

## Architecture confirmed by the filed evidence

| Network | Prefix | Gateway | Evidence |
|---|---|---|---|
| VLAN 10 CUSTOMER_SUPPORT | 192.168.10.0/26 | 192.168.10.1 | Fig. 3.1, Fig. 5.15, Fig. 4.9 |
| VLAN 20 FINANCIAL_OPERATIONS | 192.168.20.0/26 | 192.168.20.1 | Fig. 3.1, Fig. 5.15, Fig. 4.12 |
| VLAN 30 SERVERS | 192.168.30.0/28 | 192.168.30.1 | Fig. 3.1, Fig. 5.15, Fig. 4.1 |
| VLAN 40 MANAGEMENT | 192.168.40.0/28 | 192.168.40.1 | Fig. 3.1, Fig. 5.15, Fig. 4.17 |
| VLAN 50 STAFF_WIFI | 192.168.50.0/26 | 192.168.50.1 | Fig. 3.1, Fig. 5.15, Fig. 7.10 |
| VLAN 60 GUEST_WIFI | 192.168.60.0/26 | 192.168.60.1 | Fig. 3.1, Fig. 5.15, Fig. 7.7 |
| Branch LAN | 192.168.70.0/27 | 192.168.70.1 | Fig. 5.4, Fig. 4.15 |
| Main WAN | 203.0.113.0/30 | MAIN-RTR 203.0.113.1, ISP 203.0.113.2 | Fig. 5.7, Fig. 5.15 |
| Branch WAN | 203.0.113.4/30 | ISP 203.0.113.5, BRANCH-RTR 203.0.113.6 | Fig. 5.4, Fig. 5.7 |
| Simulated Internet host | 198.51.100.10/24 | 198.51.100.1 | Fig. 6.1 |
| Internal server | 192.168.30.10/28 | 192.168.30.1 | Fig. 4.1 |

ROAS correlation: Fig. 3.1 is the configuration, Fig. 3.3 is the trunk, and Fig. 5.15 is the operational router state. Together they cover configuration and operation for VLANs 10–60. The parent Gi0/0 has no IP address in Fig. 3.1 and Fig. 3.6, and it is unassigned and up in Fig. 5.15.

Endpoint evidence is the `ipconfig` captures. GUEST-LT1 is `192.168.60.12`. Fig. 4.23 and Fig. 4.24 show zero DHCP leases and are not used as lease proof. MGMT-PC1 has no `ipconfig`; Fig. 6.17 identifies inside local `192.168.40.10` after that PC's external ping.

## Figure classification

| Figure | Class | Note |
|---|---|---|
| Fig. 1.1 | KEEP — APPENDIX | Physical workspace |
| Fig. 1.2 | KEEP — MAIN REPORT | Logical topology and saved filename |
| Fig. 2.1 | KEEP — APPENDIX | Preferred. VLAN creation commands |
| Fig. 2.2 | KEEP — APPENDIX | Preferred. Access-port commands |
| Fig. 2.3 | KEEP — APPENDIX | Preferred. First VLAN brief |
| Fig. 2.4 | TROUBLESHOOTING EVIDENCE | T1 and T2: operationally down, VLAN 40 missing |
| Fig. 2.5 | TROUBLESHOOTING EVIDENCE | T2 corrective command |
| Fig. 2.6 | TROUBLESHOOTING EVIDENCE | VLAN 40 restored; still operationally down |
| Fig. 2.7 | KEEP — APPENDIX | Preferred. Branch VLAN 70 configuration |
| Fig. 2.7b | REDUNDANT | Duplicate of Fig. 2.7 |
| Fig. 2.8 | KEEP — APPENDIX | Preferred. Branch uplink access VLAN 70 |
| Fig. 2.9 | KEEP — APPENDIX | Preferred. Branch VLAN brief |
| Fig. 3.1 | KEEP — MAIN REPORT | ROAS subinterface configuration |
| Fig. 3.2a | TROUBLESHOOTING EVIDENCE | T3: Gi0/0.50 absent |
| Fig. 3.2 | KEEP — APPENDIX | Preferred. First complete subinterface brief |
| Fig. 3.3 | KEEP — MAIN REPORT | Operational trunk and VLAN brief |
| Fig. 3.4 | KEEP — APPENDIX | Preferred. Server ping to its gateway |
| Fig. 3.5 | KEEP — APPENDIX | Preferred. Final DHCP pool configuration |
| Fig. 3.6 | KEEP — APPENDIX | Preferred. Parent Gi0/0 unnumbered; SSH user; ISAKMP |
| Fig. 3.7 | KEEP — APPENDIX | Preferred. NAT overload, default route, ACL text |
| Fig. 3.8 | KEEP — MAIN REPORT | VPN ACL, staff ACL, and VTY access-class |
| Fig. 4.1 | KEEP — MAIN REPORT | INT-SRV1 static address |
| Fig. 4.2 | KEEP — APPENDIX | Preferred. DHCP pool configuration session |
| Fig. 4.3 | KEEP — APPENDIX | Early pool list, zero leases |
| Fig. 4.4 | KEEP — APPENDIX | Preferred. Branch DHCP pool |
| Fig. 4.4b | REDUNDANT | Duplicate of Fig. 4.4 |
| Fig. 4.5 | KEEP — APPENDIX | Branch pool verification, zero leases |
| Fig. 4.6 | KEEP — APPENDIX | Branch exclusion `.1`–`.10` |
| Fig. 4.7 | KEEP — APPENDIX | Main exclusions `.1`–`.10` |
| Fig. 4.8 | KEEP — APPENDIX | CS DHCP success dialog |
| Fig. 4.9 | KEEP — MAIN REPORT | CS-PC1 `ipconfig /all` |
| Fig. 4.9b | REDUNDANT | Repeat of Fig. 4.9 |
| Fig. 4.10 | KEEP — APPENDIX | CS gateway ping |
| Fig. 4.11 | KEEP — APPENDIX | FO DHCP success dialog |
| Fig. 4.12 | KEEP — APPENDIX | Preferred. FO-PC1 `ipconfig /all` |
| Fig. 4.13 | KEEP — APPENDIX | FO gateway ping |
| Fig. 4.14 | KEEP — APPENDIX | Branch DHCP success dialog |
| Fig. 4.15 | KEEP — APPENDIX | Preferred. BRANCH-PC1 `ipconfig /all` |
| Fig. 4.16 | KEEP — APPENDIX | Branch gateway ping |
| Fig. 4.17 | KEEP — APPENDIX | MGMT-PC1 ping `192.168.40.1` |
| Fig. 4.18 | KEEP — APPENDIX | Preferred. MAIN-SW VLAN 40 SVI |
| Fig. 4.19 | TROUBLESHOOTING EVIDENCE | Gi0/1 down/down |
| Fig. 4.19b | REDUNDANT | Repeat of Fig. 4.19 |
| Fig. 4.20 | KEEP — APPENDIX | MGMT-PC1 ping switch SVI |
| Fig. 4.21 | KEEP — APPENDIX | Earlier CS ping to the server |
| Fig. 4.22 | KEEP — APPENDIX | Earlier FO ping to the server |
| Fig. 4.23 | KEEP — APPENDIX | Preferred. Pools report 0 leases and 4 excluded |
| Fig. 4.24 | KEEP — APPENDIX | Exclusions `.1`–`.10` and empty bindings |
| Fig. 4.25 | KEEP — MAIN REPORT | DNS A records |
| Fig. 4.26 | KEEP — MAIN REPORT | CS resolution of both names |
| Fig. 4.27 | KEEP — MAIN REPORT | CS HTTP |
| Fig. 4.28 | KEEP — MAIN REPORT | Branch resolution of `www.finance.local` |
| Fig. 4.29 | KEEP — APPENDIX | Later branch ping to `192.168.30.10` |
| Fig. 4.30 | KEEP — MAIN REPORT | Branch HTTP |
| Fig. 5.1 | KEEP — APPENDIX | ISP brief before the other links were up |
| Fig. 5.2 | KEEP — APPENDIX | ISP ping to MAIN |
| Fig. 5.3 | KEEP — APPENDIX | MAIN ping to ISP |
| Fig. 5.4 | KEEP — APPENDIX | Branch LAN and WAN addresses |
| Fig. 5.5 | KEEP — APPENDIX | Branch ping to ISP |
| Fig. 5.6 | KEEP — APPENDIX | ISP ping to branch |
| Fig. 5.7 | KEEP — APPENDIX | Preferred. All three ISP addresses up |
| Fig. 5.8 | KEEP — APPENDIX | Preferred. Earlier main routing table |
| Fig. 5.9 | KEEP — APPENDIX | Preferred. Branch default route |
| Fig. 5.10 | KEEP — APPENDIX | ISP private statics present |
| Fig. 5.11 | KEEP — MAIN REPORT | CS inter-VLAN, server, external, and branch pings |
| Fig. 5.12 | KEEP — MAIN REPORT | Branch ping to server and simulated Internet |
| Fig. 5.13 | TROUBLESHOOTING EVIDENCE | ISP table without private statics; cause not shown |
| Fig. 5.13b | REDUNDANT | Duplicate of Fig. 5.13 |
| Fig. 5.14 | KEEP — APPENDIX | Preferred. Private statics configured again |
| Fig. 5.15 | KEEP — MAIN REPORT | Final main interface and route state |
| Fig. 6.1 | KEEP — APPENDIX | Preferred. EXT-WEB address |
| Fig. 6.2 | KEEP — APPENDIX | Preferred. External HTTP index text |
| Fig. 6.3 | TROUBLESHOOTING EVIDENCE | T5: NAT inside on physical Gi0/0 |
| Fig. 6.4 | KEEP — APPENDIX | Branch NAT before translations |
| Fig. 6.5 | TROUBLESHOOTING EVIDENCE | T5: misses with zero translations |
| Fig. 6.6 | KEEP — APPENDIX | Preferred. Branch PAT success |
| Fig. 6.7 | TROUBLESHOOTING EVIDENCE | T5 verification: inside moved to subinterfaces |
| Fig. 6.8 | TROUBLESHOOTING EVIDENCE | T6: NAT still using ACL 1 |
| Fig. 6.9 | TROUBLESHOOTING EVIDENCE | T6: branch traffic translated toward 203.0.113.1 |
| Fig. 6.10 | KEEP — APPENDIX | Preferred. NAT-MAIN exemption |
| Fig. 6.11 | KEEP — APPENDIX | Preferred. NAT-BRANCH exemption |
| Fig. 6.12 | KEEP — APPENDIX | Branch NAT table cleared |
| Fig. 6.13 | KEEP — APPENDIX | Main NAT table cleared |
| Fig. 6.14 | KEEP — APPENDIX | MGMT-PC1 external ping |
| Fig. 6.15 | KEEP — APPENDIX | MGMT-PC1 ping to branch host |
| Fig. 6.16 | KEEP — APPENDIX | Preferred. NAT deny counter for that ping |
| Fig. 6.17 | KEEP — MAIN REPORT | External PAT kept; branch destination not translated |
| Fig. 7.1 | KEEP — MAIN REPORT | Staff SSID and WPA2-PSK |
| Fig. 7.2 | KEEP — APPENDIX | Preferred. Staff client scan |
| Fig. 7.3 | KEEP — APPENDIX | First staff DHCP result |
| Fig. 7.4 | REDUNDANT | Earlier staff `ipconfig`; Fig. 7.10 is the final capture |
| Fig. 7.5 | KEEP — APPENDIX | Staff gateway ping |
| Fig. 7.6 | KEEP — APPENDIX | Preferred. Guest scan shows both SSIDs |
| Fig. 7.7 | KEEP — MAIN REPORT | Guest address `192.168.60.12` |
| Fig. 7.8 | KEEP — APPENDIX | Guest `ipconfig /all` |
| Fig. 7.9 | KEEP — APPENDIX | Guest gateway ping |
| Fig. 7.10 | KEEP — MAIN REPORT | Final staff `ipconfig /all` |
| Fig. 8.1 | KEEP — APPENDIX | Guest baseline before the ACL |
| Fig. 8.2 | KEEP — APPENDIX | Preferred. GUEST-FILTER configuration |
| Fig. 8.3 | KEEP — APPENDIX | GUEST-FILTER contents |
| Fig. 8.4 | KEEP — APPENDIX | GUEST-FILTER inbound on Gi0/0.60 |
| Fig. 8.5 | KEEP — APPENDIX | First guest deny/permit test, including `192.168.10.11` |
| Fig. 8.6 | KEEP — APPENDIX | Preferred. Guest deny 12 and permit 8 |
| Fig. 8.7 | KEEP — APPENDIX | Preferred. CS-FILTER configuration |
| Fig. 8.8 | KEEP — APPENDIX | CS-FILTER inbound on Gi0/0.10 |
| Fig. 8.9 | KEEP — APPENDIX | CS-FILTER contents |
| Fig. 8.10 | KEEP — APPENDIX | CS test including FO host still allowed |
| Fig. 8.11 | KEEP — APPENDIX | FO-FILTER placement |
| Fig. 8.12 | REDUNDANT | Fuller crop of Fig. 8.11 |
| Fig. 8.13 | KEEP — APPENDIX | FO-FILTER contents. The configuration session was not captured |
| Fig. 8.14 | KEEP — APPENDIX | First FO deny/permit test |
| Fig. 8.15 | KEEP — APPENDIX | Preferred. STAFF-WIFI-FILTER configuration |
| Fig. 8.16 | KEEP — APPENDIX | Staff ACL inbound on Gi0/0.50 |
| Fig. 8.17 | KEEP — APPENDIX | Staff ACL contents, no hit counts |
| Fig. 8.18 | KEEP — APPENDIX | MAIN SSH configuration and save |
| Fig. 8.19 | KEEP — APPENDIX | Preferred. SSH version 2.0 |
| Fig. 8.20 | KEEP — APPENDIX | Preferred. SSH-MGMT applied on MAIN |
| Fig. 8.21 | KEEP — APPENDIX | First MGMT SSH session to MAIN |
| Fig. 8.22 | KEEP — MAIN REPORT | CS SSH refused |
| Fig. 8.23 | KEEP — APPENDIX | BRANCH SSH configuration |
| Fig. 8.24 | KEEP — APPENDIX | SSH-MGMT applied on BRANCH |
| Fig. 8.25 | KEEP — APPENDIX | Preferred. MGMT SSH to BRANCH |
| Fig. 8.26 | KEEP — APPENDIX | Full ACL inventory and early counters |
| Fig. 8.27 | KEEP — APPENDIX | Staff ACL still applied, still no hit counts |
| Fig. 8.28 | KEEP — MAIN REPORT | Later guest deny/permit test |
| Fig. 8.29 | KEEP — MAIN REPORT | Later CS deny/permit test |
| Fig. 8.30 | KEEP — MAIN REPORT | Later FO deny/permit test |
| Fig. 8.31 | KEEP — MAIN REPORT | MGMT SSH and SSH-MGMT 6 matches |
| Fig. 8.32 | KEEP — MAIN REPORT | Staff permit, deny, and external test |
| Fig. 9.1 | TROUBLESHOOTING EVIDENCE | T7: securityk9 accepted for next reboot |
| Fig. 9.2 | TROUBLESHOOTING EVIDENCE | T7: MAIN securityk9 current after reload |
| Fig. 9.3 | KEEP — APPENDIX | Crypto command set on MAIN |
| Fig. 9.4 | TROUBLESHOOTING EVIDENCE | T7: BRANCH securityk9 current after reload |
| Fig. 9.5 | KEEP — APPENDIX | Crypto command set on BRANCH |
| Fig. 9.6 | KEEP — APPENDIX | MAIN ISAKMP policy and peer key |
| Fig. 9.7 | KEEP — APPENDIX | Preferred. MAIN ISAKMP policy verification |
| Fig. 9.8 | REDUNDANT | Running-config repeat of Fig. 9.6 |
| Fig. 9.9 | KEEP — APPENDIX | BRANCH ISAKMP policy and peer key |
| Fig. 9.10 | KEEP — APPENDIX | BRANCH ISAKMP policy verification |
| Fig. 9.11 | REDUNDANT | Running-config repeat of Fig. 9.9 |
| Fig. 9.12 | KEEP — APPENDIX | Preferred. MAIN transform-set command |
| Fig. 9.13 | KEEP — APPENDIX | Preferred. MAIN VPN-TRAFFIC ACL |
| Fig. 9.14 | KEEP — APPENDIX | Preferred. BRANCH VPN-TRAFFIC ACL |
| Fig. 9.15 | KEEP — APPENDIX | MAIN crypto map applied |
| Fig. 9.16 | KEEP — APPENDIX | Preferred. MAIN `show crypto map` |
| Fig. 9.17 | KEEP — APPENDIX | BRANCH crypto map applied |
| Fig. 9.18 | KEEP — APPENDIX | Preferred. BRANCH `show crypto map` |
| Fig. 9.19 | KEEP — MAIN REPORT | MAIN IKE SA ACTIVE |
| Fig. 9.20 | KEEP — APPENDIX | Earlier MAIN VLAN 10 SA, decaps 18 |
| Fig. 9.21 | KEEP — APPENDIX | MAIN VLAN 20 SA, zero counters |
| Fig. 9.22 | KEEP — APPENDIX | Earlier MAIN VLAN 30 SA, zero counters |
| Fig. 9.23 | KEEP — APPENDIX | MAIN VLAN 40 SA, encaps 19, one send error |
| Fig. 9.24 | KEEP — APPENDIX | Branch route, NAT exemption counters, IKE SA |
| Fig. 9.25 | KEEP — APPENDIX | Earlier branch VLAN 10 SA, decaps 107 |
| Fig. 9.26 | KEEP — APPENDIX | Later earlier VLAN 10 snapshot, decaps 144 |
| Fig. 9.27 | KEEP — APPENDIX | Preferred. Branch VLAN 10 SA, encaps 1, decaps 167 |
| Fig. 9.28 | KEEP — MAIN REPORT | VLAN 20 zero counters; server VLAN encaps/encrypt 58 |
| Fig. 9.29 | KEEP — MAIN REPORT | Server ESP ACTIVE; VLAN 40 encaps/encrypt 168 |
| Fig. 9.30 | KEEP — APPENDIX | Preferred. VLAN 50 selector ACTIVE, zero counters |
| Fig. 9.31 | REDUNDANT | Fuller crop of the same zero-counter VLAN 50 selector |

## ROAS statement

Fig. 3.1, Fig. 3.3, and Fig. 5.15 together are complete ROAS configuration and operational evidence for the six main-site VLANs. Fig. 3.1 states the encapsulation and gateway on each subinterface. Fig. 3.3 states that the switch trunk is forwarding those VLAN IDs. Fig. 5.15 states that the router subinterfaces are up and installed in the routing table.
