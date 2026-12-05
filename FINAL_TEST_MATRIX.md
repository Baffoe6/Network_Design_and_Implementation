# Final test matrix

Status is PASS only where a filed screenshot shows the expected result. A blocked security test is PASS when the expected result was denial. `198.51.100.10` is a simulated Internet host inside Packet Tracer, not a host on the public Internet.

The DHCP binding-table row is NOT EVIDENCED. It is not counted as a functional failure of addressing, because the endpoint `ipconfig` captures show the leases.

| Test ID | Source | Destination / Service | Expected Result | Actual Result | Requirement Tested | Evidence Figure(s) | Status |
|---|---|---|---|---|---|---|---|
| T-01 | Workspace | Saved logical topology | 2911 routers, 2960 switches, two access points, internal and external servers, wired PCs, and two laptops present | Fig. 1.2 shows those devices in `FinanceOrg_Network_Design_and_Implementation_2416509.pkt` | Network artefact | Fig. 1.2 | PASS |
| T-02 | MAIN-SW | VLANs 10–60 | Six named departmental VLANs active | VLAN 10–60 active; access ports in those VLANs | Departmental VLANs | Fig. 2.1, Fig. 3.3 | PASS |
| T-03 | MAIN-SW | Fa0/2–Fa0/7 | Access ports assigned to VLANs 10, 20, 30, 40, 50, 60 | Fa0/2 VLAN 10, Fa0/3 VLAN 20, Fa0/4 VLAN 30, Fa0/5 VLAN 40, Fa0/6 VLAN 50, Fa0/7 VLAN 60 | Departmental VLANs | Fig. 2.2, Fig. 3.3 | PASS |
| T-04 | MAIN-SW Gi0/1 | Trunk to MAIN-RTR | 802.1Q trunk forwarding VLANs 10–60 | Mode on, 802.1Q, status trunking, those VLANs allowed, active, and forwarding | Inter-VLAN routing | Fig. 3.3 | PASS |
| T-05 | BRANCH-SW | VLAN 70 | Branch staff VLAN and access ports | VLAN 70 BRANCH_STAFF; Fa0/2 and Gi0/1 in VLAN 70 | Two-site connectivity | Fig. 2.7, Fig. 2.9 | PASS |
| T-06 | MAIN-RTR | Gi0/0.10–.60 | dot1Q subinterfaces and the design gateways; parent Gi0/0 unnumbered | All six encapsulation and address lines match the design. Parent has `no ip address` | Inter-VLAN routing | Fig. 3.1, Fig. 3.6 | PASS |
| T-07 | MAIN-RTR | Subinterface state | Gi0/0.10–.60 and Gi0/1 up | All six subinterfaces and Gi0/1 `203.0.113.1` up; Gi0/0 unassigned up | Inter-VLAN routing | Fig. 5.15 | PASS |
| T-08 | CS-PC1 | DHCP | Address in 192.168.10.0/26, gateway .1, DNS 192.168.30.10 | `192.168.10.11/26`, gateway `192.168.10.1`, DHCP server `192.168.10.1`, DNS `192.168.30.10` | DHCP | Fig. 4.8, Fig. 4.9 | PASS |
| T-09 | FO-PC1 | DHCP | Address in 192.168.20.0/26, gateway .1, DNS 192.168.30.10 | `192.168.20.11/26`, gateway `192.168.20.1`, DNS `192.168.30.10` | DHCP | Fig. 4.11, Fig. 4.12 | PASS |
| T-10 | BRANCH-PC1 | DHCP | Address in 192.168.70.0/27, gateway .1, DNS 192.168.30.10 | `192.168.70.11/27`, gateway `192.168.70.1`, DNS `192.168.30.10` | DHCP | Fig. 4.14, Fig. 4.15 | PASS |
| T-11 | STAFF-LT1 | DHCP on Wireless0 | Address in 192.168.50.0/26, gateway .1, DNS 192.168.30.10, domain finance.local | `192.168.50.11/26`, gateway and DHCP server `192.168.50.1`, DNS `192.168.30.10`, suffix `finance.local` | Staff wireless | Fig. 7.10 | PASS |
| T-12 | GUEST-LT1 | DHCP on Wireless0 | An address in 192.168.60.0/26 above the exclusion, gateway .1, DNS 192.168.30.10 | `192.168.60.12/26`, gateway and DHCP server `192.168.60.1`, DNS `192.168.30.10` | Guest wireless | Fig. 7.7, Fig. 7.8 | PASS |
| T-13 | INT-SRV1 | Static addressing | 192.168.30.10/28, gateway 192.168.30.1 | Those values, DNS `192.168.30.10` | Shared internal services | Fig. 4.1 | PASS |
| T-14 | INT-SRV1 | DNS | www and intranet names point at 192.168.30.10 | Both A records present; DNS On. `portal.finance.local` is not configured | Internal DNS | Fig. 4.25 | PASS |
| T-15 | CS-PC1 | Name resolution | Both configured names resolve to 192.168.30.10 and answer | `www.finance.local` and `intranet.finance.local` each resolve and reply 4/4 | Internal DNS | Fig. 4.26 | PASS |
| T-16 | CS-PC1 | HTTP | Page loads from `http://www.finance.local` | Default Packet Tracer welcome page loads | Internal HTTP | Fig. 4.27 | PASS |
| T-17 | BRANCH-PC1 | Name resolution | `www.finance.local` resolves to 192.168.30.10 and answers | Resolves to `192.168.30.10`, ping 4/4, TTL 126 | Internal DNS | Fig. 4.28 | PASS |
| T-18 | BRANCH-PC1 | HTTP | Page loads from `http://www.finance.local` | Default Packet Tracer welcome page loads | Internal HTTP | Fig. 4.30 | PASS |
| T-19 | CS-PC1 | 192.168.30.10 | ALLOWED | 4/4, including the later ACL retest | Shared internal services | Fig. 4.21, Fig. 8.29 | PASS |
| T-20 | FO-PC1 | 192.168.30.10 | ALLOWED | 4/4, including the later ACL retest | Shared internal services | Fig. 4.22, Fig. 8.30 | PASS |
| T-21 | CS-PC1 | 192.168.20.11 | ALLOWED | 4/4 | Inter-VLAN routing | Fig. 5.11, Fig. 8.10 | PASS |
| T-22 | MAIN-RTR / ISP-RTR | 203.0.113.1 and 203.0.113.2 | WAN adjacency up | Both pings 5/5; ISP Gi0/0 is `203.0.113.2` | Simulated Internet | Fig. 5.2, Fig. 5.3, Fig. 5.7 | PASS |
| T-23 | BRANCH-RTR / ISP-RTR | 203.0.113.6 and 203.0.113.5 | WAN adjacency up on the implemented addresses | Both pings 5/5 | Two-site connectivity | Fig. 5.5, Fig. 5.6, Fig. 5.7 | PASS |
| T-24 | MAIN-RTR | Default route | 0.0.0.0/0 via 203.0.113.2 | `S 0.0.0.0/0` via `203.0.113.2` | Simulated Internet | Fig. 5.15 | PASS |
| T-25 | BRANCH-RTR | Default route | 0.0.0.0/0 via 203.0.113.5 | Default via `203.0.113.5` | Simulated Internet | Fig. 5.9, Fig. 9.24 | PASS |
| T-26 | CS-PC1 | 198.51.100.10 | ALLOWED | 4/4 | Simulated Internet | Fig. 5.11, Fig. 8.29 | PASS |
| T-27 | BRANCH-PC1 | 198.51.100.10 | ALLOWED | 4/4 | Simulated Internet | Fig. 5.12 | PASS |
| T-28 | STAFF-LT1 | 198.51.100.10 | ALLOWED | 4/4, TTL 126 | Simulated Internet | Fig. 8.32 | PASS |
| T-29 | GUEST-LT1 | 198.51.100.10 | ALLOWED | 4/4 after the guest ACL | Simulated Internet | Fig. 8.28 | PASS |
| T-30 | MAIN-RTR NAT | PAT to 198.51.100.10 | Inside host translated to 203.0.113.1 | `192.168.10.11` and later `192.168.40.10` translated to `203.0.113.1` | NAT/PAT | Fig. 6.7, Fig. 6.17 | PASS |
| T-31 | BRANCH-RTR NAT | PAT to 198.51.100.10 | 192.168.70.11 translated to 203.0.113.6 | Translation present, 4 dynamic | NAT/PAT | Fig. 6.6 | PASS |
| T-32 | MGMT-PC1 | 192.168.70.11 via NAT exemption | Reachable and not translated | Ping 4/4. NAT deny ACE 4 matches. No translation entry for that destination | NAT/PAT | Fig. 6.15, Fig. 6.16, Fig. 6.17 | PASS |
| T-33 | CS-PC1 | 192.168.40.10 | BLOCKED by ACL | Unreachable from `192.168.10.1`, 4/4 lost | ACL segmentation | Fig. 8.29 | PASS |
| T-34 | FO-PC1 | 192.168.40.10 | BLOCKED by ACL | Unreachable from `192.168.20.1`, 4/4 lost | ACL segmentation | Fig. 8.30 | PASS |
| T-35 | STAFF-LT1 | 192.168.30.10 | ALLOWED | 4/4, TTL 127 | ACL segmentation | Fig. 8.32 | PASS |
| T-36 | STAFF-LT1 | 192.168.40.10 | BLOCKED by ACL | Unreachable from `192.168.50.1`, 4/4 lost | ACL segmentation | Fig. 8.32 | PASS |
| T-37 | GUEST-LT1 | 192.168.30.10, 192.168.40.10, and 192.168.10.11 | BLOCKED by ACL | Unreachable from `192.168.60.1`. Later retest repeats the server and management denials | ACL segmentation | Fig. 8.5, Fig. 8.28 | PASS |
| T-38 | MAIN-RTR VTY | SSH administration | Version 2, local login, SSH transport, access-class permitting 192.168.40.0/28 | `show ip ssh` version 2.0. Running-config: `access-class SSH-MGMT in`, `login local`, `transport input ssh` | Secure management | Fig. 8.19, Fig. 3.8 | PASS |
| T-39 | MGMT-PC1 | SSH to 192.168.40.1 | Privileged session | Password prompt, then `MAIN-RTR#`. SSH-MGMT shows 6 matches | Secure management | Fig. 8.21, Fig. 8.31 | PASS |
| T-40 | CS-PC1 | SSH to 192.168.10.1 | Refused | `Connection refused by remote host` | Secure management | Fig. 8.22 | PASS |
| T-41 | MGMT-PC1 | SSH to 192.168.70.1 | Privileged session | Password prompt, then `BRANCH-RTR#` | Secure management | Fig. 8.25 | PASS |
| T-42 | MAIN-RTR / BRANCH-RTR | IKE | QM_IDLE and ACTIVE | Both peers show an ACTIVE IKE SA between `203.0.113.1` and `203.0.113.6` | Site-to-site VPN | Fig. 9.19, Fig. 9.24 | PASS |
| T-43 | BRANCH-RTR | IPsec selector 192.168.70.0/27 to 192.168.30.0/28 | ACTIVE ESP tunnel with non-zero encrypt counters | encaps 58, encrypt 58, `esp-aes esp-sha-hmac`, tunnel, ACTIVE | Site-to-site VPN | Fig. 9.28, Fig. 9.29 | PASS |
| T-44 | BRANCH-PC1 | 192.168.30.10 | ALLOWED | 4/4, TTL 126, including the later capture | Two-site connectivity | Fig. 4.28, Fig. 4.29, Fig. 5.12 | PASS |
| T-45 | STAFF-LT1 | FINANCE-STAFF | WPA2-PSK association and a VLAN 50 address | AP shows WPA2-PSK AES. Client scans the SSID and receives `192.168.50.11` | Staff wireless | Fig. 7.1, Fig. 7.2, Fig. 7.10 | PASS |
| T-46 | GUEST-LT1 | FINANCE-GUEST | Association onto VLAN 60 | Scan shows `FINANCE-GUEST`. Client receives `192.168.60.12` | Guest wireless | Fig. 7.6, Fig. 7.7 | PASS |
| T-47 | CS-PC1 | 192.168.70.11 | ALLOWED | 4/4 | Two-site connectivity | Fig. 5.11 | PASS |
| T-48 | EXT-WEB | Static simulated server | 198.51.100.10/24, gateway 198.51.100.1 | Those values. HTTP service on, index text “External Financial Service” | Simulated Internet | Fig. 6.1, Fig. 6.2 | PASS |
| T-49 | MAIN-RTR | DHCP binding table | Bindings for the clients that hold DHCP addresses | Pools report leased 0. Binding table has headers only | DHCP | Fig. 4.23, Fig. 4.24 | NOT EVIDENCED |

Count: 48 PASS, 0 FAIL, 1 NOT EVIDENCED.

Denial tests T-33, T-34, T-36, T-37, and T-40 are PASS because the control produced the intended denial. The unreachable replies come from the source VLAN gateway, which distinguishes an ACL drop at that gateway from a dead route.
