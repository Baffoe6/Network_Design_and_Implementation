# Report figure captions

Captions describe only what the filed screenshot shows. The 27 main-report figures are the set to place in the body. The preferred appendix and troubleshooting figures are listed after them. REDUNDANT captures are not captioned.

## Main report

### Fig. 1.2
Short title: Logical topology of the saved network.
Caption: Figure 1.2 shows the logical Packet Tracer workspace for `FinanceOrg_Network_Design_and_Implementation_2416509.pkt`, including the three 2911 routers, both 2960 switches, the staff and guest access points, INT-SRV1, EXT-WEB, and the wired and wireless endpoints. It establishes the two-site topology that the later tests use.
Requirement: Network artefact.
Placement: Main report.

### Fig. 3.1
Short title: Router-on-a-stick subinterfaces.
Caption: Figure 3.1 shows the MAIN-RTR router-on-a-stick configuration, with IEEE 802.1Q subinterfaces Gi0/0.10 through Gi0/0.60, separate Layer-3 gateways for VLANs 10–60, NAT inside on each subinterface, and the source ACLs applied where the design uses them. The parent Gi0/0 has no IP address.
Requirement: Inter-VLAN routing.
Placement: Main report.

### Fig. 3.3
Short title: Main switch VLANs and operational trunk.
Caption: Figure 3.3 shows MAIN-SW VLANs 10–60 active on Fa0/2–Fa0/7 and Gi0/1 operating as an 802.1Q trunk with those VLANs allowed, active, and forwarding. It is the operational switch evidence that matches the router subinterfaces.
Requirement: Departmental VLANs and inter-VLAN routing.
Placement: Main report.

### Fig. 3.8
Short title: VPN selector, staff ACL, and VTY access class.
Caption: Figure 3.8 shows `VPN-TRAFFIC` permitting the five main subnets to the branch, `STAFF-WIFI-FILTER` permitting the server subnet before denying other internal destinations, and VTY 0–4 restricted by `access-class SSH-MGMT in` with local login and SSH as the only transport.
Requirement: Site-to-site VPN, ACL segmentation, and secure management.
Placement: Main report.

### Fig. 4.1
Short title: Internal server address.
Caption: Figure 4.1 shows INT-SRV1 statically addressed as `192.168.30.10/28` with gateway `192.168.30.1` and DNS `192.168.30.10`, which is the shared server used by the DNS and HTTP tests.
Requirement: Shared internal services.
Placement: Main report.

### Fig. 4.9
Short title: Customer Support DHCP lease.
Caption: Figure 4.9 shows CS-PC1 holding DHCP address `192.168.10.11/26`, with gateway and DHCP server `192.168.10.1` and DNS `192.168.30.10`. It is the endpoint evidence that the Customer Support pool issued a usable lease.
Requirement: DHCP.
Placement: Main report.

### Fig. 4.25
Short title: Internal DNS records.
Caption: Figure 4.25 shows the DNS service enabled on INT-SRV1, with `www.finance.local` and `intranet.finance.local` both resolving to `192.168.30.10`. No other name is configured on that screen.
Requirement: Internal DNS.
Placement: Main report.

### Fig. 4.26
Short title: Customer Support name resolution.
Caption: Figure 4.26 shows CS-PC1 resolving both `www.finance.local` and `intranet.finance.local` to `192.168.30.10`, with each ping succeeding 4/4. It confirms that the DNS records are usable from a departmental client.
Requirement: Internal DNS.
Placement: Main report.

### Fig. 4.27
Short title: Customer Support HTTP.
Caption: Figure 4.27 shows CS-PC1 loading `http://www.finance.local` and receiving the default Cisco Packet Tracer welcome page. The test demonstrates HTTP by hostname. It does not show a custom finance portal.
Requirement: Internal HTTP.
Placement: Main report.

### Fig. 4.28
Short title: Branch name resolution.
Caption: Figure 4.28 shows BRANCH-PC1 resolving `www.finance.local` to `192.168.30.10` and receiving a 4/4 reply at TTL 126. The branch can resolve and reach the main-site server by name.
Requirement: Internal DNS and two-site connectivity.
Placement: Main report.

### Fig. 4.30
Short title: Branch HTTP.
Caption: Figure 4.30 shows BRANCH-PC1 loading `http://www.finance.local` and receiving the same default Packet Tracer page returned to CS-PC1. This is the application-layer test of branch access to the shared server.
Requirement: Internal HTTP and shared internal services.
Placement: Main report.

### Fig. 5.11
Short title: Authorised Customer Support connectivity.
Caption: Figure 5.11 shows CS-PC1 reaching FO-PC1, INT-SRV1, EXT-WEB, and BRANCH-PC1, each with 4/4 replies. It verifies inter-VLAN routing, simulated Internet ICMP, and main-to-branch host connectivity in one capture.
Requirement: Inter-VLAN routing, simulated Internet, and two-site connectivity.
Placement: Main report.

### Fig. 5.12
Short title: Branch connectivity to the server and simulated Internet.
Caption: Figure 5.12 shows BRANCH-PC1 pinging `192.168.30.10` and `198.51.100.10`, both 4/4. The branch can reach the shared server and the simulated external host.
Requirement: Two-site connectivity and simulated Internet.
Placement: Main report.

### Fig. 5.15
Short title: Main router interfaces and routes.
Caption: Figure 5.15 shows Gi0/0 unassigned and up, Gi0/0.10–.60 and Gi0/1 `203.0.113.1` up, and a default route via `203.0.113.2`. The connected routes match the /26 and /28 VLAN design. No specific route to `192.168.70.0/27` appears in this table.
Requirement: Inter-VLAN routing and simulated Internet.
Placement: Main report.

### Fig. 6.17
Short title: PAT retained and inter-site traffic exempted.
Caption: Figure 6.17 shows `192.168.40.10` translated to `203.0.113.1` for ICMP to `198.51.100.10`, and no translation for the branch destination. It identifies the management host address and shows that the NAT exemption left the external session translated.
Requirement: NAT/PAT.
Placement: Main report.

### Fig. 7.1
Short title: Staff wireless security.
Caption: Figure 7.1 shows STAFF-AP advertising SSID `FINANCE-STAFF` with WPA2-PSK and AES. The evidenced wireless protection is a pre-shared key, not 802.1X.
Requirement: Staff wireless.
Placement: Main report.

### Fig. 7.7
Short title: Guest wireless address.
Caption: Figure 7.7 shows GUEST-LT1 receiving DHCP address `192.168.60.12/26`, gateway `192.168.60.1`, and DNS `192.168.30.10`. The address `.12` is the address the client actually received.
Requirement: Guest wireless.
Placement: Main report.

### Fig. 7.10
Short title: Final staff wireless address.
Caption: Figure 7.10 shows STAFF-LT1 Wireless0 at `192.168.50.11/26`, with gateway and DHCP server `192.168.50.1`, DNS `192.168.30.10`, and suffix `finance.local`. It is the final-state staff addressing evidence.
Requirement: Staff wireless and DHCP.
Placement: Main report.

### Fig. 8.22
Short title: SSH refused from Customer Support.
Caption: Figure 8.22 shows CS-PC1 reaching its own gateway by ICMP and then receiving `Connection refused by remote host` for `ssh -l netadmin 192.168.10.1`. The refused destination is the Customer Support gateway.
Requirement: Secure management.
Placement: Main report.

### Fig. 8.28
Short title: Guest internal denial and external ICMP.
Caption: Figure 8.28 shows GUEST-LT1 blocked to `192.168.30.10` and `192.168.40.10` by unreachable replies from `192.168.60.1`, while `198.51.100.10` still replies 4/4. The gateway source of the unreachable message is the guest ACL, not a missing route.
Requirement: ACL segmentation and simulated Internet.
Placement: Main report.

### Fig. 8.29
Short title: Customer Support ACL result.
Caption: Figure 8.29 shows CS-PC1 blocked to `192.168.40.10` by `192.168.10.1`, and still able to reach `192.168.30.10` and `198.51.100.10` with 4/4 replies. Management access is denied without removing the authorised server and simulated-Internet paths.
Requirement: ACL segmentation.
Placement: Main report.

### Fig. 8.30
Short title: Financial Operations ACL result.
Caption: Figure 8.30 shows FO-PC1 blocked to `192.168.40.10` by `192.168.20.1`, with `192.168.30.10` and `198.51.100.10` still answering 4/4. The same management restriction is evidenced for the second department.
Requirement: ACL segmentation.
Placement: Main report.

### Fig. 8.31
Short title: Management SSH and access-class counter.
Caption: Figure 8.31 shows MGMT-PC1 completing SSH to `192.168.40.1` and reaching `MAIN-RTR#`, then `SSH-MGMT` permitting `192.168.40.0/28` with 6 matches. The password text is not visible.
Requirement: Secure management.
Placement: Main report.

### Fig. 8.32
Short title: Staff Wi-Fi permit and deny test.
Caption: Figure 8.32 shows STAFF-LT1 reaching `192.168.30.10` and `198.51.100.10` with 4/4 replies, and receiving destination unreachable from `192.168.50.1` for `192.168.40.10`. Staff Wi-Fi can use the server and the simulated Internet, and is blocked from the tested management host.
Requirement: ACL segmentation.
Placement: Main report.

### Fig. 9.19
Short title: Active IKE security association.
Caption: Figure 9.19 shows an IKE SA from `203.0.113.1` to `203.0.113.6` in state `QM_IDLE` and status `ACTIVE`. Phase 1 of the site-to-site VPN is established between the implemented WAN addresses.
Requirement: Site-to-site VPN.
Placement: Main report.

### Fig. 9.28
Short title: Branch IPsec counters for the server VLAN.
Caption: Figure 9.28 shows the branch proxy to `192.168.20.0/26` with zero packet counters, and the proxy from `192.168.70.0/27` to `192.168.30.0/28` with 58 encapsulated and 58 encrypted packets. The non-zero counters show that traffic matching the server-VLAN selector was processed by IPsec. The zero counters do not show traffic on the VLAN 20 selector.
Requirement: Site-to-site VPN.
Placement: Main report.

### Fig. 9.29
Short title: Server-VLAN ESP SA and management selector.
Caption: Figure 9.29 continues the server-VLAN SA as `ACTIVE`, transform `esp-aes esp-sha-hmac`, in tunnel mode, and then shows the proxy to `192.168.40.0/28` with 168 encapsulated and 168 encrypted packets. The server selector is an active ESP tunnel, and the management selector separately has encrypted packets.
Requirement: Site-to-site VPN.
Placement: Main report.

## Preferred appendix

| Figure | Short title | Caption | Requirement | Placement |
|---|---|---|---|---|
| Fig. 2.1 | VLAN creation | MAIN-SW creates and names VLANs 10–60. | Departmental VLANs | Appendix |
| Fig. 2.2 | Access-port assignment | Fa0/2–Fa0/7 are assigned to VLANs 10–60. | Departmental VLANs | Appendix |
| Fig. 2.3 | First VLAN brief | The access ports appear in the correct VLANs. | Departmental VLANs | Appendix |
| Fig. 2.7 | Branch VLAN configuration | VLAN 70 BRANCH_STAFF is created and Fa0/2 is an access port. | Two-site connectivity | Appendix |
| Fig. 2.8 | Branch uplink | BRANCH-SW Gi0/1 is an access port in VLAN 70. | Two-site connectivity | Appendix |
| Fig. 2.9 | Branch VLAN brief | Fa0/2 and Gi0/1 are in VLAN 70. | Two-site connectivity | Appendix |
| Fig. 3.2 | First complete ROAS brief | Gi0/0.10–.60 and Gi0/1 are up after Gi0/0.50 was added. | Inter-VLAN routing | Appendix |
| Fig. 3.4 | Server gateway ping | INT-SRV1 pings `192.168.30.1` with no loss. | Shared internal services | Appendix |
| Fig. 3.5 | DHCP pools in running-config | Four main pools set gateway `.1`, DNS `192.168.30.10`, and domain `finance.local`, with exclusions `.1`–`.10`. | DHCP | Appendix |
| Fig. 3.6 | Parent interface and IKE configuration | Gi0/0 has no IP address. The local `netadmin` account, securityk9 boot statement, and ISAKMP policy are in the same running-config. | Inter-VLAN routing and VPN | Appendix |
| Fig. 3.7 | NAT statement and default route | Overload uses `NAT-MAIN` on Gi0/1. The default route points to `203.0.113.2`. ACL 1 is still defined. | NAT/PAT | Appendix |
| Fig. 4.2 | DHCP configuration session | The pool configuration commands are entered on MAIN-RTR. | DHCP | Appendix |
| Fig. 4.4 | Branch DHCP pool | BRANCH_STAFF covers `192.168.70.0/27` and uses DNS `192.168.30.10`. | DHCP | Appendix |
| Fig. 4.12 | Financial Operations lease | FO-PC1 holds `192.168.20.11/26`. | DHCP | Appendix |
| Fig. 4.15 | Branch lease | BRANCH-PC1 holds `192.168.70.11/27`. | DHCP | Appendix |
| Fig. 4.18 | Switch management SVI | MAIN-SW VLAN 40 SVI is `192.168.40.2/28`. | Secure management | Appendix |
| Fig. 4.23 | DHCP pool counters | Each pool reports 0 leased addresses. This figure does not prove the endpoint leases. | DHCP | Appendix |
| Fig. 5.7 | ISP interface addresses | ISP holds `203.0.113.2`, `203.0.113.5`, and `198.51.100.1`, all up. | Simulated Internet | Appendix |
| Fig. 5.8 | Earlier main route table | Connected VLAN routes and the default route via `203.0.113.2` are present. | Simulated Internet | Appendix |
| Fig. 5.9 | Branch route table | `192.168.70.0/27` is connected and the default route uses `203.0.113.5`. | Two-site connectivity | Appendix |
| Fig. 5.14 | ISP private static routes restored | Static routes toward the main and branch private networks are present again after Fig. 5.13. | Two-site connectivity | Appendix |
| Fig. 6.1 | External server address | EXT-WEB is `198.51.100.10/24` with gateway `198.51.100.1`. | Simulated Internet | Appendix |
| Fig. 6.2 | External HTTP content | The simulated server HTTP index reads “External Financial Service”. No client browser capture of this page is filed. | Simulated Internet | Appendix |
| Fig. 6.6 | Branch PAT | `192.168.70.11` is translated to `203.0.113.6` for `198.51.100.10`. | NAT/PAT | Appendix |
| Fig. 6.10 | NAT-MAIN configuration | Private branch destinations are denied before each main subnet is permitted to any. | NAT/PAT | Appendix |
| Fig. 6.11 | NAT-BRANCH configuration | Traffic from the branch LAN to `192.168.0.0/16` is denied for NAT, then other traffic is permitted. | NAT/PAT | Appendix |
| Fig. 6.16 | NAT exemption counter | The VLAN 40-to-branch deny ACE shows 4 matches after the management ping. | NAT/PAT | Appendix |
| Fig. 7.2 | Staff SSID scan | STAFF-LT1 sees `FINANCE-STAFF` with WPA2-PSK on a WPC300N adapter. | Staff wireless | Appendix |
| Fig. 7.6 | Guest SSID scan | GUEST-LT1 sees `FINANCE-GUEST` and `FINANCE-STAFF`. The guest AP configuration screen is not in this figure. | Guest wireless | Appendix |
| Fig. 8.2 | Guest ACL configuration | `GUEST-FILTER` denies `192.168.60.0/26` to `192.168.0.0/16` and is applied inbound on Gi0/0.60. | ACL segmentation | Appendix |
| Fig. 8.6 | Guest ACL counters | The deny ACE has 12 matches and the permit ACE has 8. | ACL segmentation | Appendix |
| Fig. 8.7 | Customer Support ACL configuration | `CS-FILTER` denies VLAN 10 to `192.168.40.0/28` and permits other VLAN 10 traffic. | ACL segmentation | Appendix |
| Fig. 8.15 | Staff ACL configuration | `STAFF-WIFI-FILTER` permits the server subnet, denies other internal networks, and then permits any. | ACL segmentation | Appendix |
| Fig. 8.19 | SSH version | `show ip ssh` reports version 2.0. The VTY crop on this page is before the access class. | Secure management | Appendix |
| Fig. 8.20 | Management ACL applied | `SSH-MGMT` permits `192.168.40.0/28` and is applied inbound on VTY 0–4. | Secure management | Appendix |
| Fig. 8.25 | Branch management SSH | MGMT-PC1 reaches `BRANCH-RTR#` through SSH to `192.168.70.1`. | Secure management | Appendix |
| Fig. 9.7 | IKE policy | MAIN policy 10 is AES, SHA, pre-shared key, Diffie-Hellman group 2, lifetime 86400. | Site-to-site VPN | Appendix |
| Fig. 9.12 | Transform set | MAIN creates `FINANCE-SET` as `esp-aes esp-sha-hmac`. The branch create command was not captured. | Site-to-site VPN | Appendix |
| Fig. 9.13 | Main interesting-traffic ACL | `VPN-TRAFFIC` permits VLANs 10–50 to `192.168.70.0/27` and does not include the guest subnet. | Site-to-site VPN | Appendix |
| Fig. 9.14 | Branch interesting-traffic ACL | The branch ACL mirrors those five selectors. | Site-to-site VPN | Appendix |
| Fig. 9.16 | Main crypto map | `FINANCE-VPN` peers with `203.0.113.6`, uses `FINANCE-SET`, and is applied to Gi0/1. | Site-to-site VPN | Appendix |
| Fig. 9.18 | Branch crypto map | `FINANCE-VPN` peers with `203.0.113.1`, uses `FINANCE-SET`, and is applied to Gi0/1. | Site-to-site VPN | Appendix |
| Fig. 9.27 | Branch VLAN 10 IPsec counters | The VLAN 10 selector shows 1 encrypted packet and 167 decrypted packets, status ACTIVE. | Site-to-site VPN | Appendix |
| Fig. 9.30 | Branch VLAN 50 IPsec selector | The staff-subnet selector is ACTIVE with zero encapsulation and decryption counters. | Site-to-site VPN | Appendix |

## Troubleshooting figures

| Figure | Short title | Caption | Incident | Placement |
|---|---|---|---|---|
| Fig. 2.4 | Trunk down and VLAN 40 missing | The trunk is administratively on, operationally down, and VLAN 40 is absent from the allowed list. | T1, T2 | Troubleshooting |
| Fig. 2.5 | Allowed-VLAN correction | The allowed list is changed to VLANs 10–60. | T2 | Troubleshooting |
| Fig. 2.6 | VLAN list corrected, trunk still down | VLAN 40 is present and Operational Mode is still down. | T1, T2 | Troubleshooting |
| Fig. 3.2a | VLAN 50 subinterface absent | The interface brief lists the other subinterfaces and does not list Gi0/0.50. | T3 | Troubleshooting |
| Fig. 4.19 | Switch uplink down | MAIN-SW Gi0/1 is down/down while the VLAN 40 SVI is up. | T1 | Troubleshooting |
| Fig. 5.13 | ISP private routes absent | The ISP table shows the connected WAN and Internet networks and no 192.168 routes. The cause is not in the capture. | Observed routing change | Troubleshooting |
| Fig. 6.3 | NAT inside on the parent interface | NAT statistics name physical Gi0/0 as inside and show zero translations. | T5 | Troubleshooting |
| Fig. 6.5 | NAT misses without translations | Four misses still produce zero translations. | T5 | Troubleshooting |
| Fig. 6.7 | NAT inside moved to the subinterfaces | Inside is Gi0/0.10–.60 and `192.168.10.11` is translated to `203.0.113.1`. | T5 | Troubleshooting |
| Fig. 6.8 | PAT still using ACL 1 | The NAT statement still references list 1, which permits whole inside subnets. | T6 | Troubleshooting |
| Fig. 6.9 | Inter-site traffic translated | Branch host `192.168.70.11` is translated toward `203.0.113.1`. | T6 | Troubleshooting |
| Fig. 9.1 | Security licence accepted | securityk9 is set as the package for the next reboot. | T7 | Troubleshooting |
| Fig. 9.2 | MAIN security package after reload | securityk9 Evaluation is the current package. Uptime is 1 minute 13 seconds. | T7 | Troubleshooting |
| Fig. 9.4 | BRANCH security package after reload | securityk9 Evaluation is current. Uptime is 33 seconds. | T7 | Troubleshooting |
