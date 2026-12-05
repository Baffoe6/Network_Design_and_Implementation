# Screenshot / Evidence Register

Phase 10 audit documents are in the project root: `FINAL_EVIDENCE_REGISTER.md`, `FINAL_TEST_MATRIX.md`, `REQUIREMENTS_TRACEABILITY_MATRIX.md`, `REPORT_FIGURE_CAPTIONS.md`, and `FINAL_EVIDENCE_AUDIT.md`. This file remains the capture log. Screenshots were not altered.

Status key: FILED = image saved from supplied Packet Tracer output. MISSING = required evidence not supplied. NOT CLAIMED = not treated as working.

## Phase 1 — Topology and device selection

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 1.1 | `evidence/phase1/Fig_1.1_topology_overview.png` | Full workspace | Physical topology and labelled devices | Network artefact / topology | FILED |
| Fig. 1.2 | `evidence/phase1/Fig_1.2_logical_topology.png` | Full logical workspace | Saved file `FinanceOrg_Network_Design_and_Implementation_2416509.pkt`, Logical tab, Realtime. Routers labelled 2911: ISP-RTR, MAIN-RTR, BRANCH-RTR. Switches labelled 2960-24TT: MAIN-SW, BRANCH-SW. Access points labelled AccessPoint-PT-N: STAFF-AP, GUEST-AP. Servers: EXT-WEB, INT-SRV1. PCs: CS-PC1, FO-PC1, MGMT-PC1, BRANCH-PC1. Laptops: STAFF-LT1, GUEST-LT1. Wired links shown among EXT-WEB–ISP-RTR–MAIN-RTR/BRANCH-RTR, each router to its switch, and MAIN-SW to the four wired hosts plus both APs. BRANCH-SW to BRANCH-PC1. PDU list is empty | Current logical topology of the saved artefact | FILED |

Phase 1 gaps (not in this screenshot set): router/switch interface inventory, WPC300N Physical-tab proof, Packet Tracer version. Fig. 1.2 does not show a cable between the laptops and the access points.

## Phase 2 — Addressing and VLAN foundation

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 2.1 | `evidence/phase2/Fig_2.1_MAIN-SW_VLAN_creation.png` | MAIN-SW | VLANs 10, 20, 30, 40, 50, 60 created and named | VLAN design | FILED |
| Fig. 2.2 | `evidence/phase2/Fig_2.2_MAIN-SW_access_port_assignment.png` | MAIN-SW | Access ports Fa0/2–Fa0/7 assigned to VLANs 10–60 | Access-port configuration | FILED |
| Fig. 2.3 | `evidence/phase2/Fig_2.3_MAIN-SW_vlan_brief_after_access_ports.png` | MAIN-SW | Ports appear in correct VLANs | VLAN verification | FILED |
| Fig. 2.4 | `evidence/phase2/Fig_2.4_MAIN-SW_trunk_VLAN40_missing_operational_down.png` | MAIN-SW Gi0/1 | Trunk admin mode; VLAN 40 missing from allowed list; operational mode down | Trunking + genuine incident | FILED |
| Fig. 2.5 | `evidence/phase2/Fig_2.5_MAIN-SW_trunk_allowed_VLAN_correction.png` | MAIN-SW Gi0/1 | Allowed VLANs corrected to 10,20,30,40,50,60 | Corrective action | FILED |
| Fig. 2.6 | `evidence/phase2/Fig_2.6_MAIN-SW_trunk_after_VLAN40_still_down.png` | MAIN-SW Gi0/1 | VLAN 40 now allowed; operational mode still down | Incident not yet closed | FILED |
| Fig. 2.7 | `evidence/phase2/Fig_2.7_BRANCH-SW_VLAN70_and_Fa0-2.png` | BRANCH-SW | VLAN 70 BRANCH_STAFF; Fa0/2 access VLAN 70 | Branch VLAN foundation | FILED |
| Fig. 2.7b | `evidence/phase2/Fig_2.7b_BRANCH-SW_VLAN70_Fa0-2_duplicate_capture.png` | BRANCH-SW | Duplicate of Fig. 2.7 | Duplicate capture | FILED |
| Fig. 2.8 | `evidence/phase2/Fig_2.8_BRANCH-SW_Gi0-1_access_VLAN70.png` | BRANCH-SW Gi0/1 | Uplink set as access VLAN 70 | Branch router uplink | FILED |
| Fig. 2.9 | `evidence/phase2/Fig_2.9_BRANCH-SW_vlan_brief.png` | BRANCH-SW | Fa0/2 and Gi0/1 in VLAN 70 | Branch VLAN verification | FILED |

## Phase 3 — Inter-VLAN routing (ROAS)

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 3.1 | `evidence/phase3/Fig_3.1_MAIN-RTR_ROAS_subinterfaces.png` | MAIN-RTR | `show running-config` subinterfaces. Gi0/0.10 `encapsulation dot1Q 10`, `192.168.10.1 255.255.255.192`, `ip nat inside`, `CS-FILTER in`. Gi0/0.20 dot1Q 20, `192.168.20.1 255.255.255.192`, `FO-FILTER in`. Gi0/0.30 dot1Q 30, `192.168.30.1 255.255.255.240`, nat inside, no access-group. Gi0/0.40 dot1Q 40, `192.168.40.1 255.255.255.240`, nat inside, no access-group. Gi0/0.50 dot1Q 50, `192.168.50.1 255.255.255.192`, `STAFF-WIFI-FILTER in`. Gi0/0.60 dot1Q 60, `192.168.60.1 255.255.255.192`, `GUEST-FILTER in`. Gi0/1 `203.0.113.1 255.255.255.252`, nat outside, `crypto map FINANCE-VPN` | Direct ROAS configuration. Same addresses as Fig. 3.2 and Fig. 5.15 | FILED |
| Fig. 3.2a | `evidence/phase3/Fig_3.2a_MAIN-RTR_ip_brief_VLAN50_missing.png` | MAIN-RTR | Gi0/0.10/.20/.30/.40/.60 up; Gi0/0.50 absent; WAN Gi0/1 down | Mid-config ROAS / T3 | FILED |
| Fig. 3.2 | `evidence/phase3/Fig_3.2_MAIN-RTR_ip_brief_ROAS_and_WAN.png` | MAIN-RTR | Gi0/0.10–.60 all up (`192.168.x.1`); Gi0/1 `203.0.113.1` up/up | ROAS gateways + main WAN | FILED |
| Fig. 3.3 | `evidence/phase3/Fig_3.3_MAIN-SW_trunk_trunking_and_vlan_brief.png` | MAIN-SW | `show vlan brief`: VLAN 10 Fa0/2, VLAN 20 Fa0/3, VLAN 30 Fa0/4, VLAN 40 Fa0/5, VLAN 50 Fa0/6, VLAN 60 Fa0/7, all active. VLAN 1 holds Fa0/1, Fa0/8–24, and Gi0/2. `show interfaces trunk`: Gi0/1 mode on, 802.1q, status trunking, native VLAN 1. Allowed, active, and forwarding VLANs: 10,20,30,40,50,60 | Later trunk state. Not the earlier `switchport` Operational Mode field | FILED |
| Fig. 3.4 | `evidence/phase3/Fig_3.4_INT-SRV1_ping_gateway_192.168.30.1.png` | INT-SRV1 | Ping `192.168.30.1`: 4 sent, 0 lost | VLAN 30 gateway reachable | FILED |
| Fig. 3.5 | `evidence/phase3/Fig_3.5_MAIN-RTR_running-config_header_dhcp.png` | MAIN-RTR | Opening page of the same `show running-config`. 5725 bytes, version 15.1, `service password-encryption`, hostname MAIN-RTR, enable secret 5. DHCP exclusions `.1`–`.10` on `192.168.10/20/50/60`. Pools `CUSTOMER_SUPPORT`, `FINANCIAL_OPERATIONS`, `STAFF_WIFI`, `GUEST_WIFI`, each with gateway `.1`, DNS `192.168.30.10`, domain `finance.local` | DHCP configuration in the final running-config. No VLAN 30 or VLAN 40 pool on this page | FILED |
| Fig. 3.6 | `evidence/phase3/Fig_3.6_MAIN-RTR_running-config_crypto_Gi00.png` | MAIN-RTR | `username netadmin privilege 15 secret 5` (hash cut off at the right edge). `securityk9` boot license. ISAKMP policy 10 AES, pre-share, group 2. Pre-shared key shown in clear text for peer `203.0.113.6`. Transform set `FINANCE-SET esp-aes esp-sha-hmac`. Crypto map `FINANCE-VPN` peer `203.0.113.6`, match `VPN-TRAFFIC`. SSH version 2, domain `finance.local`. Gi0/0 description `TRUNK_TO_MAIN-SW_G10/1`, `no ip address` | Parent trunk interface has no IP address. The crop starts after Fig. 3.5; lines between `no ipv6 cef` and this username line are not in either crop | FILED |
| Fig. 3.7 | `evidence/phase3/Fig_3.7_MAIN-RTR_running-config_nat_acls.png` | MAIN-RTR | Gi0/2 and Vlan1 shutdown. `ip nat inside source list NAT-MAIN interface GigabitEthernet0/1 overload`. Default route via `203.0.113.2`. Numbered ACL 1 still permits the six main subnets. `GUEST-FILTER`, `CS-FILTER`, and `FO-FILTER` match the applied ACLs. `NAT-MAIN` denies each main subnet to `192.168.70.0 0.0.0.31`, then permits each to any | NAT overload uses `NAT-MAIN`, not ACL 1. ACL 1 remains in the configuration | FILED |
| Fig. 3.8 | `evidence/phase3/Fig_3.8_MAIN-RTR_running-config_vpn_vty.png` | MAIN-RTR | `VPN-TRAFFIC` permits `192.168.10/20/30/40/50` to `192.168.70.0 0.0.0.31`. Guest is not in that ACL. `SSH-MGMT` permits `192.168.40.0 0.0.0.15`. `STAFF-WIFI-FILTER` permits staff to `192.168.30.0 0.0.0.15`, denies other `192.168.0.0 0.0.255.255`, then permits any. `line vty 0 4`: `access-class SSH-MGMT in`, `login local`, `transport input ssh`, then `end` | VTY access-class is in the running-config. This page overlaps the end of Fig. 3.7 | FILED |

Phase 3: Fig. 3.1 is the ROAS configuration. Each subinterface uses `encapsulation dot1Q` for VLANs 10, 20, 30, 40, 50, and 60, with the gateway addresses already seen up/up in Fig. 3.2 and Fig. 5.15. The parent Gi0/0 has no IP address (Fig. 3.1 and Fig. 3.6), which matches Gi0/0 unassigned in Fig. 5.15. Fig. 3.3 shows MAIN-SW Gi0/1 trunking with those same six VLANs allowed, active, and forwarding. Fig. 2.4, Fig. 2.6, and Fig. 4.19 remain the earlier captures in which that trunk was down.

## Phase 4 — DHCP and internal services

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 4.1 | `evidence/phase4/Fig_4.1_INT-SRV1_static_IPv4.png` | INT-SRV1 | Static `192.168.30.10/28`, GW `192.168.30.1`, DNS `192.168.30.10` | Server addressing | FILED |
| Fig. 4.2 | `evidence/phase4/Fig_4.2_MAIN-RTR_DHCP_pool_configuration.png` | MAIN-RTR | Pools CUSTOMER_SUPPORT, FINANCIAL_OPERATIONS, STAFF_WIFI, GUEST_WIFI; exclusions `.1`–`.10` | DHCP configuration | FILED |
| Fig. 4.3 | `evidence/phase4/Fig_4.3_MAIN-RTR_show_ip_dhcp_pool.png` | MAIN-RTR | Four pools present; 0 leases at time of capture | DHCP verification | FILED |
| Fig. 4.4 | `evidence/phase4/Fig_4.4_BRANCH-RTR_DHCP_pool_configuration.png` | BRANCH-RTR | Pool BRANCH_STAFF `192.168.70.0/27`; exclude `.1`–`.10`; DNS `192.168.30.10` | Branch DHCP | FILED |
| Fig. 4.4b | `evidence/phase4/Fig_4.4b_BRANCH-RTR_DHCP_config_duplicate.png` | BRANCH-RTR | Duplicate of Fig. 4.4 | Duplicate capture | FILED |
| Fig. 4.5 | `evidence/phase4/Fig_4.5_BRANCH-RTR_show_ip_dhcp_pool.png` | BRANCH-RTR | BRANCH_STAFF pool; 0 leases at time of capture | Branch DHCP verification | FILED |
| Fig. 4.6 | `evidence/phase4/Fig_4.6_BRANCH-RTR_excluded_address_running_config.png` | BRANCH-RTR | `ip dhcp excluded-address 192.168.70.1 192.168.70.10` | Infrastructure reservation | FILED |
| Fig. 4.7 | `evidence/phase4/Fig_4.7_MAIN-RTR_excluded_address_running_config.png` | MAIN-RTR | Exclusions on 10, 20, 50, 60 (`.1`–`.10`) | Infrastructure reservation | FILED |
| Fig. 4.8 | `evidence/phase4/Fig_4.8_CS-PC1_DHCP_successful.png` | CS-PC1 | DHCP success: `192.168.10.11/26`, GW `192.168.10.1`, DNS `192.168.30.10` | DHCP allocation test | FILED |
| Fig. 4.9 | `evidence/phase4/Fig_4.9_CS-PC1_ipconfig_all.png` | CS-PC1 | `ipconfig /all` matches Fig. 4.8; DHCP server `192.168.10.1` | DHCP verification | FILED |
| Fig. 4.9b | `evidence/phase4/Fig_4.9b_CS-PC1_ipconfig_all_repeat.png` | CS-PC1 | Repeat of `ipconfig /all` | Duplicate capture | FILED |
| Fig. 4.10 | `evidence/phase4/Fig_4.10_CS-PC1_ping_gateway_192.168.10.1.png` | CS-PC1 | Ping `192.168.10.1`: 4/4 | VLAN 10 gateway reachable | FILED |
| Fig. 4.11 | `evidence/phase4/Fig_4.11_FO-PC1_DHCP_successful.png` | FO-PC1 | DHCP success: `192.168.20.11/26`, GW `192.168.20.1`, DNS `192.168.30.10` | DHCP allocation test | FILED |
| Fig. 4.12 | `evidence/phase4/Fig_4.12_FO-PC1_ipconfig_all.png` | FO-PC1 | `ipconfig /all` matches Fig. 4.11; DHCP server `192.168.20.1` | DHCP verification | FILED |
| Fig. 4.13 | `evidence/phase4/Fig_4.13_FO-PC1_ping_gateway_192.168.20.1.png` | FO-PC1 | Ping `192.168.20.1`: 4/4 | VLAN 20 gateway reachable | FILED |
| Fig. 4.14 | `evidence/phase4/Fig_4.14_BRANCH-PC1_DHCP_successful.png` | BRANCH-PC1 | DHCP success: `192.168.70.11/27`, GW `192.168.70.1`, DNS `192.168.30.10` | Branch DHCP allocation | FILED |
| Fig. 4.15 | `evidence/phase4/Fig_4.15_BRANCH-PC1_ipconfig_all.png` | BRANCH-PC1 | `ipconfig /all` matches Fig. 4.14; DHCP server `192.168.70.1` | Branch DHCP verification | FILED |
| Fig. 4.16 | `evidence/phase4/Fig_4.16_BRANCH-PC1_ping_gateway_192.168.70.1.png` | BRANCH-PC1 | Ping `192.168.70.1`: 4/4 | Branch gateway reachable | FILED |
| Fig. 4.17 | `evidence/phase4/Fig_4.17_MGMT-PC1_ping_gateway_192.168.40.1.png` | MGMT-PC1 | Ping `192.168.40.1`: 4/4 | VLAN 40 gateway reachable | FILED |
| Fig. 4.18 | `evidence/phase4/Fig_4.18_MAIN-SW_VLAN40_SVI_configuration.png` | MAIN-SW | SVI VLAN 40 = `192.168.40.2/28`; default-gateway `192.168.40.1`; Vlan40 up | Management addressing | FILED |
| Fig. 4.19 | `evidence/phase4/Fig_4.19_MAIN-SW_show_ip_interface_brief.png` | MAIN-SW | Vlan40 `192.168.40.2` up/up; Fa0/2–5 and Fa0/7 up; Gi0/1 down/down | Interface state / T1 | FILED |
| Fig. 4.19b | `evidence/phase4/Fig_4.19b_MAIN-SW_show_ip_interface_brief_repeat.png` | MAIN-SW | Repeat of Fig. 4.19; Gi0/1 still down/down | Duplicate / T1 still open | FILED |
| Fig. 4.20 | `evidence/phase4/Fig_4.20_MGMT-PC1_ping_MAIN-SW_SVI_192.168.40.2.png` | MGMT-PC1 | Ping `192.168.40.2`: 4/4 | Management host to switch SVI | FILED |
| Fig. 4.21 | `evidence/phase4/Fig_4.21_CS-PC1_ping_192.168.30.10.png` | CS-PC1 | Ping `192.168.30.10`: 4/4, TTL 127 | Customer Support reaches the internal server by address | FILED |
| Fig. 4.22 | `evidence/phase4/Fig_4.22_FO-PC1_ping_192.168.30.10.png` | FO-PC1 | Ping `192.168.30.10`: 4/4, TTL 127 | Finance Operations reaches the internal server by address | FILED |
| Fig. 4.23 | `evidence/phase4/Fig_4.23_MAIN-RTR_dhcp_pools_zero_leases.png` | MAIN-RTR | Pools CUSTOMER_SUPPORT, FINANCIAL_OPERATIONS, STAFF_WIFI, GUEST_WIFI. Each reports total 62, leased 0, excluded 4. Ranges shown as `.1`–`.62`. `show ip dhcp binding` has headers only | Later DHCP snapshot: no active leases | FILED |
| Fig. 4.24 | `evidence/phase4/Fig_4.24_MAIN-RTR_dhcp_running-config_empty_bindings.png` | MAIN-RTR | Exclusions `.1`–`.10` on VLANs 10, 20, 50, 60. Each pool: network `/26`, default-router `.1`, `dns-server 192.168.30.10`, `domain-name finance.local`. Binding table still empty | DHCP options still in running-config. Exclusion count in Fig. 4.23 does not match `.1`–`.10` | FILED |
| Fig. 4.25 | `evidence/phase4/Fig_4.25_INT-SRV1_DNS_records.png` | INT-SRV1 | DNS service On. A record `intranet.finance.local` → `192.168.30.10`. A record `www.finance.local` → `192.168.30.10`. No other records on this screen | Internal DNS names. `portal.finance.local` is not in the list | FILED |
| Fig. 4.26 | `evidence/phase4/Fig_4.26_CS-PC1_ping_www_and_intranet.png` | CS-PC1 | `ping www.finance.local` resolves to `192.168.30.10`, 4/4. `ping intranet.finance.local` resolves to the same address, 4/4 | Name resolution from Customer Support | FILED |
| Fig. 4.27 | `evidence/phase4/Fig_4.27_CS-PC1_browser_www.finance.local.png` | CS-PC1 | Browser URL `http://www.finance.local` displays the default Packet Tracer page: “Welcome to Cisco Packet Tracer…” | HTTP by name succeeds. The page is the default server page, not a custom finance page | FILED |
| Fig. 4.28 | `evidence/phase4/Fig_4.28_BRANCH-PC1_ping_server_and_www.png` | BRANCH-PC1 | Ping `192.168.30.10` 4/4, TTL 126. `ping www.finance.local` resolves to `192.168.30.10`, 4/4, TTL 126 | Branch reaches the server by address and by name | FILED |
| Fig. 4.29 | `evidence/phase4/Fig_4.29_BRANCH-PC1_ping_192.168.30.10.png` | BRANCH-PC1 | Ping `192.168.30.10`: 4/4, TTL 126 | Later branch-to-server ICMP | FILED |
| Fig. 4.30 | `evidence/phase4/Fig_4.30_BRANCH-PC1_browser_www.finance.local.png` | BRANCH-PC1 | Browser URL `http://www.finance.local` displays the default Packet Tracer page | Branch HTTP by hostname. Same default page as Fig. 4.27 | FILED |

Observed (not claimed beyond the screenshots):

- CS-PC1 `192.168.10.11`, FO-PC1 `192.168.20.11`, BRANCH-PC1 `192.168.70.11` are consistent with excluding `.1`–`.10`.
- Same-subnet gateway pings succeeded for VLANs 10, 20, 30, 40 and 70.
- These are local gateway tests, not PC-to-PC inter-VLAN or main-to-branch tests.
- Fig. 4.19 shows GigabitEthernet0/1 down/down. Fig. 3.3, captured later, shows the same port status trunking. The change between those captures was not screenshotted.
- Fig. 3.3 assigns Fa0/6 to VLAN 50. Fig. 4.19 did not show that port's line status.
- MGMT-PC1 IPv4 address itself is still not screenshot.
- Fig. 4.23 again reports 4 excluded addresses per pool and 0 leased addresses. Fig. 4.24 still excludes `.1` through `.10` and shows an empty binding table. Earlier client `ipconfig` captures (Fig. 4.8–4.16, Fig. 7.3–7.9) showed addresses; this later router table does not list those leases.
- DNS names in use are `www.finance.local` and `intranet.finance.local`, both pointing at `192.168.30.10`. `portal.finance.local` was not configured on the DNS screen.
- The HTTP page returned to CS-PC1 is the default Packet Tracer welcome page.

Phase 4 status: DNS records, CS-PC1 hostname resolution and HTTP, and BRANCH-PC1 hostname resolution, later server ping, and HTTP are filed (Fig. 4.25–4.30). The DHCP binding table in Fig. 4.23–4.24 still shows zero leases and is not used as proof of active leases.

## Phase 7 — Wireless networking

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 7.1 | `evidence/phase7/Fig_7.1_STAFF-AP_WPA2-PSK_SSID.png` | STAFF-AP | SSID `FINANCE-STAFF`; WPA2-PSK; AES; channel 6 | Staff wireless security (PSK, not enterprise) | FILED |
| Fig. 7.2 | `evidence/phase7/Fig_7.2_STAFF-LT1_wireless_scan_WPC300N.png` | STAFF-LT1 | `FINANCE-STAFF` visible; WPA2-PSK; adapter WPC300N | Staff SSID discovery | FILED |
| Fig. 7.3 | `evidence/phase7/Fig_7.3_STAFF-LT1_DHCP_192.168.50.11.png` | STAFF-LT1 | Wireless0 DHCP `192.168.50.11/26`, GW `192.168.50.1`, DNS `192.168.30.10` | Staff Wi-Fi addressing | FILED |
| Fig. 7.4 | `evidence/phase7/Fig_7.4_STAFF-LT1_ipconfig_all.png` | STAFF-LT1 | Wireless0 lease; DHCP server `192.168.50.1` | Staff DHCP verification | FILED |
| Fig. 7.5 | `evidence/phase7/Fig_7.5_STAFF-LT1_ping_gateway_192.168.50.1.png` | STAFF-LT1 | Ping `192.168.50.1`: 4/4 | Staff gateway reachable | FILED |
| Fig. 7.6 | `evidence/phase7/Fig_7.6_GUEST-LT1_wireless_scan.png` | GUEST-LT1 | Both `FINANCE-GUEST` and `FINANCE-STAFF` visible; WPC300N | Guest SSID discovery | FILED |
| Fig. 7.7 | `evidence/phase7/Fig_7.7_GUEST-LT1_DHCP_192.168.60.12.png` | GUEST-LT1 | Wireless0 DHCP `192.168.60.12/26`, GW `192.168.60.1`, DNS `192.168.30.10` | Guest Wi-Fi addressing | FILED |
| Fig. 7.8 | `evidence/phase7/Fig_7.8_GUEST-LT1_ipconfig_all.png` | GUEST-LT1 | Wireless0 lease; DHCP server `192.168.60.1` | Guest DHCP verification | FILED |
| Fig. 7.9 | `evidence/phase7/Fig_7.9_GUEST-LT1_ping_gateway_192.168.60.1.png` | GUEST-LT1 | Ping `192.168.60.1`: 4/4 | Guest gateway reachable | FILED |
| Fig. 7.10 | `evidence/phase7/Fig_7.10_STAFF-LT1_ipconfig_all_final.png` | STAFF-LT1 | `ipconfig /all`. Wireless0: `192.168.50.11`, mask `255.255.255.192`, gateway `192.168.50.1`, DHCP server `192.168.50.1`, DNS `192.168.30.10`, suffix `finance.local`. Bluetooth adapter shows `0.0.0.0` | Final staff Wi-Fi addressing. Matches Fig. 7.3–7.4 | FILED |

Wireless observations (not claimed beyond these images):

- Security demonstrated is WPA2-PSK, not WPA2-Enterprise / 802.1X.
- Staff and guest clients received VLAN 50 / VLAN 60 addresses and reached their own gateways. Guest isolation is evidenced in Phase 8, not here.
- GUEST-LT1 received `.12` (not `.11`); still consistent with excluding `.1`–`.10`.
- GUEST-AP configuration screen was not supplied; SSID `FINANCE-GUEST` is inferred from the client scan.
- No staff name-resolution or HTTP test is filed. Fig. 8.32 shows STAFF-LT1 reaching `192.168.30.10` by address.

Phase 7 status: staff and guest association, DHCP, and gateway pings are filed. Fig. 7.10 is the later staff `ipconfig`. Guest isolation tests are in Phase 8. Staff permit/deny pings are Fig. 8.32. No GUEST-AP Config tab is filed. The guest address on file is `192.168.60.12`. No `169.254` capture is filed.

## Phase 8 — Access control

Before ACL implementation, Guest Wi-Fi could reach internal servers, management systems and corporate endpoints. After applying an inbound extended ACL to the Guest VLAN gateway, internal access was denied while external connectivity remained available through PAT.

Customer Support and Finance Operations were then restricted from the management subnet, while remaining authorised destinations stayed reachable. Staff Wi-Fi received a separate inbound ACL allowing the internal server subnet and denying other `192.168.0.0/16` destinations.

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 8.1 | `evidence/phase8/Fig_8.1_GUEST-LT1_before_ACL_internal_and_external_success.png` | GUEST-LT1 | Before ACL: ping `192.168.30.10`, `192.168.40.10`, `192.168.10.11`, `198.51.100.10` all 4/4 | Baseline: guest reached internal server, management-range host, corporate endpoint, and simulated Internet | FILED |
| Fig. 8.2 | `evidence/phase8/Fig_8.2_MAIN-RTR_GUEST-FILTER_ACL_configuration.png` | MAIN-RTR | `ip access-list extended GUEST-FILTER`; `deny ip 192.168.60.0 0.0.0.63 192.168.0.0 0.0.255.255`; `permit ip 192.168.60.0 0.0.0.63 any`; applied `ip access-group GUEST-FILTER in` on Gi0/0.60 | Inbound extended ACL on Guest VLAN gateway | FILED |
| Fig. 8.3 | `evidence/phase8/Fig_8.3_MAIN-RTR_show_access-lists_GUEST-FILTER.png` | MAIN-RTR | `show access-lists GUEST-FILTER` confirms deny-then-permit ACE order (no hit counts yet) | ACL contents verified | FILED |
| Fig. 8.4 | `evidence/phase8/Fig_8.4_MAIN-RTR_Gi0-0.60_inbound_GUEST-FILTER.png` | MAIN-RTR | Gi0/0.60 `192.168.60.1/26` up; Inbound access list is GUEST-FILTER; outgoing ACL not set | Placement: inbound on guest subinterface | FILED |
| Fig. 8.5 | `evidence/phase8/Fig_8.5_GUEST-LT1_after_ACL_deny_internal_permit_external.png` | GUEST-LT1 | After ACL: `192.168.30.10`, `192.168.40.10`, `192.168.10.11` fail (`Destination host unreachable` from `192.168.60.1`, 4/4 lost); `198.51.100.10` still 4/4 | Unauthorised internal denied; authorised external still available | FILED |
| Fig. 8.6 | `evidence/phase8/Fig_8.6_GUEST-FILTER_match_counters.png` | MAIN-RTR | `deny` 12 matches; `permit` 8 matches | Counters consistent with three 4-packet internal denies and one 4-packet external permit | FILED |
| Fig. 8.7 | `evidence/phase8/Fig_8.7_MAIN-RTR_CS-FILTER_ACL_configuration.png` | MAIN-RTR | `ip access-list extended CS-FILTER`; `deny ip 192.168.10.0 0.0.0.63 192.168.40.0 0.0.0.15`; `permit ip 192.168.10.0 0.0.0.63 any`; applied `ip access-group CS-FILTER in` on Gi0/0.10 | CS VLAN blocked from management subnet | FILED |
| Fig. 8.8 | `evidence/phase8/Fig_8.8_MAIN-RTR_Gi0-0.10_inbound_CS-FILTER.png` | MAIN-RTR | Gi0/0.10 `192.168.10.1/26` up; Inbound access list is CS-FILTER | Placement: inbound on CS subinterface | FILED |
| Fig. 8.9 | `evidence/phase8/Fig_8.9_MAIN-RTR_show_access-lists_CS-FILTER.png` | MAIN-RTR | `show access-lists CS-FILTER` deny-then-permit (no hit counts) | CS ACL contents verified | FILED |
| Fig. 8.10 | `evidence/phase8/Fig_8.10_CS-PC1_after_CS-FILTER_deny_mgmt_permit_authorised.png` | CS-PC1 | After ACL: `192.168.40.10` unreachable from `192.168.10.1` (4/4 lost); `192.168.30.10`, `192.168.20.11`, `198.51.100.10` all 4/4 | Unauthorised management denied; server, FO, and external still authorised | FILED |
| Fig. 8.11 | `evidence/phase8/Fig_8.11_MAIN-RTR_Gi0-0.20_inbound_FO-FILTER.png` | MAIN-RTR | Gi0/0.20 `192.168.20.1/26` up; Inbound access list is FO-FILTER | Placement: inbound on FO subinterface | FILED |
| Fig. 8.12 | `evidence/phase8/Fig_8.12_MAIN-RTR_Gi0-0.20_inbound_FO-FILTER_full.png` | MAIN-RTR | Same `show ip interface Gi0/0.20`; outgoing ACL not set; inbound `FO-FILTER` | Fuller crop of Fig. 8.11 | FILED |
| Fig. 8.13 | `evidence/phase8/Fig_8.13_MAIN-RTR_show_access-lists_FO-FILTER.png` | MAIN-RTR | `deny ip 192.168.20.0 0.0.0.63 192.168.40.0 0.0.0.15`; `permit ip 192.168.20.0 0.0.0.63 any` | FO ACL contents verified. Configure-terminal session for FO-FILTER was not supplied | FILED |
| Fig. 8.14 | `evidence/phase8/Fig_8.14_FO-PC1_after_FO-FILTER_deny_mgmt_permit_authorised.png` | FO-PC1 | After ACL: `192.168.40.10` unreachable from `192.168.20.1` (4/4 lost); `192.168.30.10`, `192.168.10.11`, `198.51.100.10` all 4/4 | Unauthorised management denied; server, CS, and external still authorised | FILED |
| Fig. 8.15 | `evidence/phase8/Fig_8.15_MAIN-RTR_STAFF-WIFI-FILTER_ACL_configuration.png` | MAIN-RTR | `STAFF-WIFI-FILTER`: permit `192.168.50.0/26` to `192.168.30.0/28`; deny `192.168.50.0/26` to `192.168.0.0/16`; permit `192.168.50.0/26` any; applied `in` on Gi0/0.50 | Staff Wi-Fi allowed to server subnet; other internals denied | FILED |
| Fig. 8.16 | `evidence/phase8/Fig_8.16_MAIN-RTR_Gi0-0.50_inbound_STAFF-WIFI-FILTER.png` | MAIN-RTR | Gi0/0.50 `192.168.50.1/26` up; Inbound access list is STAFF-WIFI-FILTER | Placement: inbound on staff Wi-Fi subinterface | FILED |
| Fig. 8.17 | `evidence/phase8/Fig_8.17_MAIN-RTR_show_access-lists_STAFF-WIFI-FILTER.png` | MAIN-RTR | `show access-lists STAFF-WIFI-FILTER` permit-deny-permit order (no hit counts) | Staff Wi-Fi ACL contents verified | FILED |
| Fig. 8.18 | `evidence/phase8/Fig_8.18_MAIN-RTR_SSH_configuration_and_save.png` | MAIN-RTR | `ip domain-name finance.local`; `username netadmin privilege 15 secret`; RSA 1024, key name `MAIN-RTR.finance.local`, non-exportable; `ip ssh version 2` (log says SSH 1.99 enabled); VTY 0–4 `login local`, `transport input ssh`, `exec-timeout 10 0`; `service password-encryption`; `enable secret`; `copy running-config startup-config` OK | SSH configured and startup-config written | FILED |
| Fig. 8.19 | `evidence/phase8/Fig_8.19_MAIN-RTR_show_ip_ssh_version_2.png` | MAIN-RTR | `show ip ssh`: version 2.0, timeout 120, retries 3. Username stored as `secret 5` (hash shown). VTY section shows `login local` and `transport input ssh` only. This crop is before the access-class | SSH version 2 verified | FILED |
| Fig. 8.20 | `evidence/phase8/Fig_8.20_MAIN-RTR_SSH-MGMT_VTY_ACL.png` | MAIN-RTR | Standard `SSH-MGMT`: permit `192.168.40.0 0.0.0.15`. Applied `access-class SSH-MGMT in` on VTY 0–4. Startup-config saved. `show access-lists` confirms the permit | SSH sources limited to the management subnet | FILED |
| Fig. 8.21 | `evidence/phase8/Fig_8.21_MGMT-PC1_SSH_to_MAIN-RTR.png` | MGMT-PC1 | Ping `192.168.40.1` 4/4, TTL 255. `ssh -l netadmin 192.168.40.1` shows a Password prompt, then a `MAIN-RTR#` prompt. `show ip interface brief` from that prompt: Gi0/0 unassigned up; Gi0/0.10–.60 and Gi0/1 `203.0.113.1` up; Method NVRAM; Gi0/2 and Vlan1 administratively down | Management host reaches a privileged MAIN session. Password text is not visible | FILED |
| Fig. 8.22 | `evidence/phase8/Fig_8.22_CS-PC1_SSH_connection_refused.png` | CS-PC1 | Ping `192.168.10.1` 4/4, TTL 255. `ssh -l netadmin 192.168.10.1` returns `Connection refused by remote host` | SSH from Customer Support refused. Destination tested was the CS gateway, not `192.168.40.1` | FILED |
| Fig. 8.23 | `evidence/phase8/Fig_8.23_BRANCH-RTR_SSH_configuration_and_show.png` | BRANCH-RTR | Same SSH pattern: domain `finance.local`, `netadmin` privilege 15, RSA 1024 named `BRANCH-RTR.finance.local`, `ip ssh version 2`, VTY `login local` / `transport input ssh` / `exec-timeout 10 0`, enable secret, startup-config saved. `show ip ssh` version 2.0. Username `secret 5`. VTY crop does not yet show an access-class | Branch SSH configured | FILED |
| Fig. 8.24 | `evidence/phase8/Fig_8.24_BRANCH-RTR_SSH-MGMT_VTY_ACL.png` | BRANCH-RTR | Standard `SSH-MGMT` permit `192.168.40.0 0.0.0.15`, remark allowing the main management VLAN. `access-class SSH-MGMT in` on VTY 0–4. Startup-config saved | Branch SSH limited to `192.168.40.0/28` | FILED |
| Fig. 8.25 | `evidence/phase8/Fig_8.25_MGMT-PC1_SSH_to_BRANCH-RTR.png` | MGMT-PC1 | Ping `192.168.70.1` 4/4, TTL 254. `ssh -l netadmin 192.168.70.1` shows a Password prompt, then a `BRANCH-RTR#` prompt. `show ip interface brief`: Gi0/0 `192.168.70.1` up, Gi0/1 `203.0.113.6` up, Method NVRAM; Gi0/2 and Vlan1 administratively down | Management host reaches a privileged branch session | FILED |
| Fig. 8.26 | `evidence/phase8/Fig_8.26_MAIN-RTR_show_access-lists_all.png` | MAIN-RTR | ACL 1 permits VLANs 10–60. `GUEST-FILTER`, `CS-FILTER` (permit 27 matches), `FO-FILTER`, `STAFF-WIFI-FILTER`, `NAT-MAIN` (VLAN 10 deny 1 match; VLAN 40 deny 112 matches), `VPN-TRAFFIC` (VLAN 40 permit 4 matches), `SSH-MGMT` permit 2 matches. Guest is still absent from `VPN-TRAFFIC`. `STAFF-WIFI-FILTER` still shows no hit counts | Post-configuration ACL inventory | FILED |
| Fig. 8.27 | `evidence/phase8/Fig_8.27_STAFF-WIFI-FILTER_still_on_Gi0-0.50.png` | MAIN-RTR | `STAFF-WIFI-FILTER` unchanged: permit to `192.168.30.0/28`, deny other `192.168.0.0/16`, permit any. No hit counts. Gi0/0.50 `192.168.50.1/26` up; inbound list is `STAFF-WIFI-FILTER` | Staff ACL still applied. No new client test | FILED |
| Fig. 8.28 | `evidence/phase8/Fig_8.28_GUEST-LT1_deny_server_and_mgmt_permit_external.png` | GUEST-LT1 | `192.168.30.10` and `192.168.40.10` unreachable from `192.168.60.1`, 4/4 lost. `198.51.100.10` 4/4, TTL 126, times 11–30 ms | Later guest retest: internal server and management host denied; external ICMP still succeeds | FILED |
| Fig. 8.29 | `evidence/phase8/Fig_8.29_CS-PC1_deny_mgmt_permit_server_and_external.png` | CS-PC1 | `192.168.40.10` unreachable from `192.168.10.1`, 4/4 lost. `192.168.30.10` 4/4. `198.51.100.10` 4/4, TTL 126 | Later CS retest: management denied; server and external still reachable | FILED |
| Fig. 8.30 | `evidence/phase8/Fig_8.30_FO-PC1_deny_mgmt_permit_server_and_external.png` | FO-PC1 | `192.168.40.10` unreachable from `192.168.20.1`, 4/4 lost. `192.168.30.10` 4/4, TTL 127. `198.51.100.10` 4/4, TTL 126 | Later FO retest: management denied; server and external still reachable | FILED |
| Fig. 8.31 | `evidence/phase8/Fig_8.31_MGMT-PC1_SSH_SSH-MGMT_6_matches.png` | MGMT-PC1 | `ssh -l netadmin 192.168.40.1` shows a Password prompt, then `MAIN-RTR#`. `show access-lists SSH-MGMT`: permit `192.168.40.0 0.0.0.15` (6 matches) | Another management SSH session. Counter was 2 in Fig. 8.26 | FILED |
| Fig. 8.32 | `evidence/phase8/Fig_8.32_STAFF-LT1_permit_server_deny_mgmt_permit_external.png` | STAFF-LT1 | Ping `192.168.30.10` 4/4, TTL 127. Ping `192.168.40.10` unreachable from `192.168.50.1`, 4/4 lost. Ping `198.51.100.10` 4/4, TTL 126 | Staff Wi-Fi: server allowed, management host blocked, external ICMP allowed | FILED |

ACL observations (not claimed beyond these images):

- Guest policy is inbound on Gi0/0.60 (`GUEST-FILTER`). Destination host unreachable from `192.168.60.1` shows the guest gateway is rejecting the internal packets.
- Deny destination `192.168.0.0 0.0.255.255` covers the RFC1918 `192.168.0.0/16` range used by this design (including VLANs 10/20/30/40/50/70). Only `192.168.30.10`, `192.168.40.10`, and `192.168.10.11` were ping-tested as guest deny targets.
- External ICMP to `198.51.100.10` remaining 4/4 after the guest ACL, together with the earlier PAT translations, supports continued outbound Internet access. No HTTP browser evidence to EXT-WEB.
- `192.168.40.10` replied before the guest ACL. Fig. 6.17 later shows that address as the NAT inside local for the MGMT-PC1 external ping. No `ipconfig` screenshot.
- Management restriction is implemented on the source VLANs, not on Gi0/0.40: `CS-FILTER` inbound on Gi0/0.10 and `FO-FILTER` inbound on Gi0/0.20 each deny only `192.168.40.0/28`. CS-PC1 and FO-PC1 were then denied `192.168.40.10` while still reaching the server, each other, and `198.51.100.10`. No before-ACL CS/FO management pings were supplied in this batch.
- `STAFF-WIFI-FILTER` is inbound on Gi0/0.50. First match permits staff to `192.168.30.0/28`, then denies other `192.168.0.0/16`, then permits any (external). Fig. 8.32 is the later STAFF-LT1 test: `192.168.30.10` 4/4, `192.168.40.10` unreachable from `192.168.50.1`, and `198.51.100.10` 4/4. Fig. 8.26 and Fig. 8.27 still show no hit counts on that ACL.
- Router administration is SSH version 2 with local login. VTY 0–4 on both routers use `access-class SSH-MGMT in`, permitting `192.168.40.0/28` only. MGMT-PC1's window reaches `MAIN-RTR#` and `BRANCH-RTR#`. CS-PC1 SSH to `192.168.10.1` is refused. There is still no ACL on Gi0/0.40 itself, and no `ipconfig` for MGMT-PC1.
- Fig. 8.18, 8.20, 8.23, and 8.24 show `copy running-config startup-config` completed. Fig. 8.21 shows the MAIN interface addresses with Method NVRAM.

Phase 8 status: CS-PC1 and FO-PC1 final ACL tests are Fig. 8.29 and Fig. 8.30. Staff tests are Fig. 8.32. Guest deny/permit behaviour is Fig. 8.5 and Fig. 8.28. `GUEST-FILTER` inbound on Gi0/0.60 is Fig. 8.4; match counters (deny 12, permit 8) are Fig. 8.6. MGMT-PC1 SSH to `192.168.40.1` with `SSH-MGMT` showing 6 matches is Fig. 8.31. CS-PC1 SSH refusal is Fig. 8.22.

## Phase 9 — Site-to-site IPsec (partial)

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 9.1 | `evidence/phase9/Fig_9.1_MAIN-RTR_securityk9_license_accepted.png` | MAIN-RTR | `license boot module c2900 technology-package securityk9`; EULA accepted. Next reboot security level = securityk9. UDI `CISCO2911/K9:FTX1524ASB7-` | Security license required before crypto | FILED |
| Fig. 9.2 | `evidence/phase9/Fig_9.2_MAIN-RTR_show_version_securityk9_after_reload.png` | MAIN-RTR | IOS 15.1(4)M4, image `c2900-universalk9-mz.SPA.151-1.M4.bin`, uptime 1 minute 13 seconds. License: ipbase permanent; securityk9 Evaluation, current and next reboot; uc and data disabled | securityk9 active after reload | FILED |
| Fig. 9.3 | `evidence/phase9/Fig_9.3_MAIN-RTR_crypto_commands_available.png` | MAIN-RTR | `crypto ?` lists `dynamic-map`, `ipsec`, `isakmp`, `key`, `map` | IPsec CLI available on MAIN | FILED |
| Fig. 9.4 | `evidence/phase9/Fig_9.4_BRANCH-RTR_show_version_securityk9_after_reload.png` | BRANCH-RTR | Same IOS and image. Uptime 33 seconds. UDI `FTX15247AWK-`. securityk9 Evaluation, current and next reboot; uc and data disabled | securityk9 active after reload | FILED |
| Fig. 9.5 | `evidence/phase9/Fig_9.5_BRANCH-RTR_crypto_commands_available.png` | BRANCH-RTR | `crypto ?` lists the same five options | IPsec CLI available on BRANCH | FILED |
| Fig. 9.6 | `evidence/phase9/Fig_9.6_MAIN-RTR_ISAKMP_policy_and_key.png` | MAIN-RTR | ISAKMP policy 10: `encryption aes`, `hash sha`, `authentication pre-share`, `group 2`, `lifetime 86400`. `crypto isakmp key FinanceVPN2026 address 203.0.113.6` | Phase 1 peer is the implemented branch WAN address | FILED |
| Fig. 9.7 | `evidence/phase9/Fig_9.7_MAIN-RTR_show_crypto_isakmp_policy.png` | MAIN-RTR | Policy 10: AES-128, SHA, pre-shared key, DH group 2, lifetime 86400 | MAIN IKE policy verified | FILED |
| Fig. 9.8 | `evidence/phase9/Fig_9.8_MAIN-RTR_running-config_crypto_isakmp.png` | MAIN-RTR | Running config contains policy 10 and the pre-shared key toward `203.0.113.6` | Key stored for the branch peer | FILED |
| Fig. 9.9 | `evidence/phase9/Fig_9.9_BRANCH-RTR_ISAKMP_policy_and_key.png` | BRANCH-RTR | Same ISAKMP policy 10. `crypto isakmp key FinanceVPN2026 address 203.0.113.1` | Matching policy; peer is MAIN WAN | FILED |
| Fig. 9.10 | `evidence/phase9/Fig_9.10_BRANCH-RTR_show_crypto_isakmp_policy.png` | BRANCH-RTR | Policy 10 matches MAIN: AES-128, SHA, pre-share, group 2, 86400 | BRANCH IKE policy verified | FILED |
| Fig. 9.11 | `evidence/phase9/Fig_9.11_BRANCH-RTR_running-config_crypto_isakmp.png` | BRANCH-RTR | Running config contains policy 10 and the pre-shared key toward `203.0.113.1` | Key stored for the main peer | FILED |
| Fig. 9.12 | `evidence/phase9/Fig_9.12_MAIN-RTR_ipsec_transform-set_FINANCE-SET.png` | MAIN-RTR | `crypto ipsec transform-set FINANCE-SET esp-aes esp-sha-hmac` | Transform set configured on MAIN. The BRANCH create command was not captured; Fig. 9.17–9.18 later reference `FINANCE-SET` on BRANCH | FILED |
| Fig. 9.13 | `evidence/phase9/Fig_9.13_MAIN-RTR_VPN-TRAFFIC_ACL.png` | MAIN-RTR | Extended `VPN-TRAFFIC`: permit `192.168.10.0/26`, `192.168.20.0/26`, `192.168.30.0/28`, `192.168.40.0/28`, and `192.168.50.0/26` to `192.168.70.0/27`. `show access-lists` matches. `192.168.60.0` is not in the list | Interesting traffic from main VLANs 10–50 to the branch | FILED |
| Fig. 9.14 | `evidence/phase9/Fig_9.14_BRANCH-RTR_VPN-TRAFFIC_ACL.png` | BRANCH-RTR | Mirror ACL: permit `192.168.70.0/27` to those same five main subnets. `show access-lists` matches. Guest subnet not included | Interesting traffic from branch to main VLANs 10–50 | FILED |
| Fig. 9.15 | `evidence/phase9/Fig_9.15_MAIN-RTR_crypto_map_applied_Gi0-1.png` | MAIN-RTR | `crypto map FINANCE-VPN 10 ipsec-isakmp`; peer `203.0.113.6`; transform-set `FINANCE-SET`; `match address VPN-TRAFFIC`; applied on Gi0/1. Log: `ISAKMP is ON` | Crypto map on the main WAN interface | FILED |
| Fig. 9.16 | `evidence/phase9/Fig_9.16_MAIN-RTR_show_crypto_map.png` | MAIN-RTR | Peer `203.0.113.6`, ACL `VPN-TRAFFIC`, lifetime `4608000 kilobytes/3600 seconds`, PFS N, transform-set `FINANCE-SET`, interface Gi0/1 | MAIN map verified | FILED |
| Fig. 9.17 | `evidence/phase9/Fig_9.17_BRANCH-RTR_crypto_map_applied_Gi0-1.png` | BRANCH-RTR | `crypto map FINANCE-VPN 10 ipsec-isakmp`; peer `203.0.113.1`; transform-set `FINANCE-SET`; `match address VPN-TRAFFIC`; applied on Gi0/1. Log: `ISAKMP is ON` | Crypto map on the branch WAN interface | FILED |
| Fig. 9.18 | `evidence/phase9/Fig_9.18_BRANCH-RTR_show_crypto_map.png` | BRANCH-RTR | Peer `203.0.113.1`, mirror ACL, same lifetime and PFS N, transform-set `FINANCE-SET`, interface Gi0/1 | BRANCH map verified | FILED |
| Fig. 9.19 | `evidence/phase9/Fig_9.19_MAIN-RTR_ISAKMP_SA_QM_IDLE_ACTIVE.png` | MAIN-RTR | `show crypto isakmp sa`: dst `203.0.113.6`, src `203.0.113.1`, state `QM_IDLE`, conn-id 1074, status `ACTIVE` | IKE security association established | FILED |
| Fig. 9.20 | `evidence/phase9/Fig_9.20_MAIN-RTR_IPsec_SA_VLAN10_decaps_18.png` | MAIN-RTR | Gi0/1, map `FINANCE-VPN`, local `203.0.113.1`. Proxy `192.168.10.0/26` to `192.168.70.0/27`, peer `203.0.113.6` port 500. encaps/encrypt/digest 0; decaps/decrypt 18; verify 0. Outbound SPI `0x15C94B02`. Output paged (`--More--`) | IPsec SA for VLAN 10; inbound packets decrypted | FILED |
| Fig. 9.21 | `evidence/phase9/Fig_9.21_MAIN-RTR_IPsec_SA_VLAN10_detail_VLAN20_zero.png` | MAIN-RTR | VLAN 10 inbound and outbound ESP SAs `ACTIVE`, transform `esp-aes esp-sha-hmac`, tunnel mode. Next proxy `192.168.20.0/26` to `192.168.70.0/27`: encaps and decaps all 0 | VLAN 20 SA present with no packet counts on this page | FILED |
| Fig. 9.22 | `evidence/phase9/Fig_9.22_MAIN-RTR_IPsec_SA_VLAN30_zero.png` | MAIN-RTR | Proxy `192.168.30.0/28` to `192.168.70.0/27`: encaps and decaps all 0. ESP SAs `ACTIVE`, same transform | VLAN 30 SA present with zero counts | FILED |
| Fig. 9.23 | `evidence/phase9/Fig_9.23_MAIN-RTR_IPsec_SA_VLAN40_encaps_19.png` | MAIN-RTR | Proxy `192.168.40.0/28` to `192.168.70.0/27`: encaps 19, encrypt 19, digest 0, decaps 0, decrypt 0, verify 0, send errors 1. ESP SAs `ACTIVE`. Page ends before a VLAN 50 proxy | Management subnet has encrypted outbound packets | FILED |
| Fig. 9.24 | `evidence/phase9/Fig_9.24_BRANCH-RTR_route_NAT_ISAKMP_SA.png` | BRANCH-RTR | Gi0/0 `192.168.70.1` and Gi0/1 `203.0.113.6` up, Method NVRAM. Route: connected `192.168.70.0/27` and `203.0.113.4/30`; default via `203.0.113.5`. `NAT-BRANCH` deny 165 matches; NAT translations 0; inside Gi0/0, outside Gi0/1; hits 11, misses 1388. `SSH-MGMT` 2 matches. `show crypto isakmp sa`: dst `203.0.113.1`, src `203.0.113.6`, `QM_IDLE`, conn-id 1081, `ACTIVE` | Branch IKE SA up; routing and NAT exemption still present | FILED |
| Fig. 9.25 | `evidence/phase9/Fig_9.25_BRANCH-RTR_IPsec_SA_VLAN10_decaps_107.png` | BRANCH-RTR | Gi0/1, map `FINANCE-VPN`, local `203.0.113.6`. Proxy `192.168.70.0/27` to `192.168.10.0/26`, peer `203.0.113.1` port 500. encaps/encrypt 1; decaps/decrypt 107; verify 0; send and recv errors 0. ESP SAs `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel mode. Next proxy header is `192.168.20.0/26`, then `--More--` | Branch IPsec SA for VLAN 10. Later proxies are not on this page | FILED |
| Fig. 9.26 | `evidence/phase9/Fig_9.26_BRANCH-RTR_ISAKMP_and_IPsec_VLAN10_decaps_144.png` | BRANCH-RTR | Enable prompt accepts a password (text not shown). IKE SA dst `203.0.113.1`, src `203.0.113.6`, `QM_IDLE`, conn-id 1084, `ACTIVE`. VLAN 10 proxy: encaps/encrypt 1, decaps/decrypt 144, verify 0, errors 0. Inbound SPI `0x17F6DDE3`, outbound SPI `0x96B26A37`. ESP `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel. Output paged | Earlier VLAN 10 snapshot. Counts and SPIs differ from Fig. 9.27 | FILED |
| Fig. 9.27 | `evidence/phase9/Fig_9.27_BRANCH-RTR_IPsec_SA_VLAN10_decaps_167.png` | BRANCH-RTR | Local `203.0.113.6`, peer `203.0.113.1`, map `FINANCE-VPN`. Proxy `192.168.70.0/27` to `192.168.10.0/26`: encaps/encrypt 1, decaps/decrypt 167. ESP `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel. Outbound SPI `0x947E8EB1`, inbound SPI `0xDF302513` | Later VLAN 10 proxy. Non-zero in both directions | FILED |
| Fig. 9.28 | `evidence/phase9/Fig_9.28_BRANCH-RTR_IPsec_SA_VLAN20_zero_VLAN30_encaps_58.png` | BRANCH-RTR | Proxy to `192.168.20.0/26`: encaps 0, decaps 0, ESP `ACTIVE`. Proxy to `192.168.30.0/28`: encaps 58, encrypt 58, decaps 0, decrypt 0, verify 0, errors 0 | VLAN 20 SA exists with no packets. Server-VLAN selector has encrypted packets | FILED |
| Fig. 9.29 | `evidence/phase9/Fig_9.29_BRANCH-RTR_IPsec_SA_VLAN30_ESP_VLAN40_encaps_168.png` | BRANCH-RTR | Server-VLAN ESP SA continues: `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel, same SPIs. Proxy to `192.168.40.0/28`: encaps/encrypt 168, decaps 0, decrypt 0, verify 0, errors 0 | Server SA is tunnel ESP. Management selector also has encrypted packets | FILED |
| Fig. 9.30 | `evidence/phase9/Fig_9.30_BRANCH-RTR_IPsec_SA_VLAN40_ESP_VLAN50_zero.png` | BRANCH-RTR | VLAN 40 ESP SA `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel. Proxy to `192.168.50.0/26`: encaps 0, decaps 0, decrypt 0, verify 0 | Staff-subnet selector is up with no packets on this page | FILED |
| Fig. 9.31 | `evidence/phase9/Fig_9.31_BRANCH-RTR_IPsec_SA_VLAN50_zero_ESP_active.png` | BRANCH-RTR | Same `192.168.70.0/27` to `192.168.50.0/26` proxy: encaps 0, encrypt 0, decaps 0. ESP `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel | Fuller crop of the zero-counter staff selector. Not evidence of staff traffic through the VPN | FILED |

VPN observations (not claimed beyond these images):

- Both 2911s were reloaded. `show version` uptimes are 1 minute 13 seconds (MAIN) and 33 seconds (BRANCH). securityk9 is Evaluation, and it is the current package as well as the next-reboot package.
- Fig. 9.1–9.12 do not show whether the earlier VLAN, NAT, ACL, or static-route configuration was saved before the reload.
- ISAKMP policies match. Peers use the implemented WAN addresses: MAIN → `203.0.113.6`, BRANCH → `203.0.113.1`.
- Interesting traffic is the five main subnets `192.168.10/20/30/40/50` and `192.168.70.0/27`, mirrored on both routers. Guest `192.168.60.0/26` is not in `VPN-TRAFFIC`.
- The BRANCH `crypto ipsec transform-set FINANCE-SET` configuration command was not captured. BRANCH's crypto map sets `FINANCE-SET`, and `show crypto map` lists it.
- IKE is `QM_IDLE` / `ACTIVE` (Fig. 9.19). MAIN `show crypto ipsec sa` is paged. The supplied pages show ACTIVE ESP tunnel SAs for `192.168.10.0/26`, `192.168.20.0/26`, `192.168.30.0/28`, and `192.168.40.0/28`, each to `192.168.70.0/27`. A VLAN 50 proxy is not on these pages.
- Packet counters on MAIN (Fig. 9.20–9.23): VLAN 10 decaps/decrypt 18 and encaps 0; VLAN 20 and 30 all zeros; VLAN 40 encaps/encrypt 19, decaps 0, send errors 1. `pkts verify` is 0 on every shown SA. Those counts are an earlier snapshot than Fig. 9.25.
- Fig. 9.24 shows the branch IKE SA `QM_IDLE` / `ACTIVE`. Fig. 9.25 and Fig. 9.26 are earlier BRANCH pages for the VLAN 10 proxy only (encaps 1, decaps 107 then 144).
- Fig. 9.27–9.31 are the later BRANCH `show crypto ipsec sa` pages. Local address `203.0.113.6`, peer `203.0.113.1`, map `FINANCE-VPN`, transform `esp-aes esp-sha-hmac`, tunnel, status `ACTIVE` on each shown proxy. Counters:
  - `192.168.10.0/26`: encaps/encrypt 1, decaps/decrypt 167
  - `192.168.20.0/26`: encaps 0, decaps 0
  - `192.168.30.0/28`: encaps/encrypt 58, decaps 0, decrypt 0
  - `192.168.40.0/28`: encaps/encrypt 168, decaps 0, decrypt 0
  - `192.168.50.0/26`: encaps 0, decaps 0
- Zero counters mean that selector's SA is up. They are not evidence that traffic used that selector.
- The server-VLAN count is 58, not 39. Fig. 9.25–9.26 remain the earlier VLAN 10 captures.
- BRANCH-PC1 ping `192.168.30.10` is Fig. 4.28, Fig. 5.12, and the later Fig. 4.29. `ping www.finance.local` is Fig. 4.28. Fig. 4.30 shows the browser loading `http://www.finance.local`. Together with Fig. 9.28–9.29, that is ICMP, HTTP, and an active encrypted SA for `192.168.70.0/27` to `192.168.30.0/28`. The 58 encrypted packets are not identified packet-for-packet with the browser session.

Phase 9 reconciliation: MAIN IPsec pages cover VLAN 10, 20, 30, and 40 proxies. BRANCH IPsec pages now cover proxies to `192.168.10.0/26`, `192.168.20.0/26`, `192.168.30.0/28`, `192.168.40.0/28`, and `192.168.50.0/26`. The server-VLAN proxy shows 58 encrypted packets.

## Phase 5 — WAN and inter-site routing

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 5.1 | `evidence/phase5/Fig_5.1_ISP-RTR_ip_brief_WAN_main_only.png` | ISP-RTR | Gi0/0 `203.0.113.2` up/up; Gi0/1 and Gi0/2 down | Mid-config WAN | FILED |
| Fig. 5.2 | `evidence/phase5/Fig_5.2_ISP-RTR_ping_203.0.113.1.png` | ISP-RTR | Ping `203.0.113.1`: 5/5 | Main WAN link | FILED |
| Fig. 5.3 | `evidence/phase5/Fig_5.3_MAIN-RTR_ping_203.0.113.2.png` | MAIN-RTR | Ping `203.0.113.2`: 5/5 | Main WAN link | FILED |
| Fig. 5.4 | `evidence/phase5/Fig_5.4_BRANCH-RTR_ip_brief.png` | BRANCH-RTR | Gi0/0 `192.168.70.1` up; Gi0/1 `203.0.113.6` up | Branch LAN + WAN | FILED |
| Fig. 5.5 | `evidence/phase5/Fig_5.5_BRANCH-RTR_ping_203.0.113.5.png` | BRANCH-RTR | Ping `203.0.113.5`: 5/5 | Branch WAN link | FILED |
| Fig. 5.6 | `evidence/phase5/Fig_5.6_ISP-RTR_ping_203.0.113.6.png` | ISP-RTR | Ping `203.0.113.6`: 5/5 | Branch WAN link | FILED |
| Fig. 5.7 | `evidence/phase5/Fig_5.7_ISP-RTR_ip_brief_all_links.png` | ISP-RTR | Gi0/0 `203.0.113.2`; Gi0/1 `203.0.113.5`; Gi0/2 `198.51.100.1` — all up | WAN + Internet LAN | FILED |
| Fig. 5.8 | `evidence/phase5/Fig_5.8_MAIN-RTR_show_ip_route.png` | MAIN-RTR | Connected VLANs 10–60; default `S 0.0.0.0/0` via `203.0.113.2` | Main-site routing | FILED |
| Fig. 5.9 | `evidence/phase5/Fig_5.9_BRANCH-RTR_show_ip_route.png` | BRANCH-RTR | Connected `192.168.70.0/27`; default via `203.0.113.5` | Branch routing | FILED |
| Fig. 5.10 | `evidence/phase5/Fig_5.10_ISP-RTR_show_ip_route_with_private_statics.png` | ISP-RTR | Static routes to all 192.168.10/20/30/40/50/60 via `203.0.113.1` and `192.168.70.0/27` via `203.0.113.6` | Return path for inter-site | FILED |
| Fig. 5.11 | `evidence/phase5/Fig_5.11_CS-PC1_interVLAN_server_external_branch_pings.png` | CS-PC1 | Ping FO-PC1, INT-SRV1, EXT-WEB, BRANCH-PC1 — all 4/4 | Inter-VLAN, inter-site, external | FILED |
| Fig. 5.12 | `evidence/phase5/Fig_5.12_BRANCH-PC1_ping_server_and_external.png` | BRANCH-PC1 | Ping `192.168.30.10` and `198.51.100.10` — both 4/4 | Branch to main services / Internet | FILED |
| Fig. 5.13 | `evidence/phase5/Fig_5.13_ISP-RTR_show_ip_route_without_private_statics.png` | ISP-RTR | Connected WAN/Internet only; no 192.168.x statics | Earlier/alternate ISP table | FILED |
| Fig. 5.13b | `evidence/phase5/Fig_5.13b_ISP-RTR_route_without_private_statics_duplicate.png` | ISP-RTR | Duplicate of Fig. 5.13 | Duplicate capture | FILED |
| Fig. 5.14 | `evidence/phase5/Fig_5.14_ISP-RTR_private_static_routes_restored.png` | ISP-RTR | Static routes re-entered: `192.168.10/20/50/60.0` mask `255.255.255.192` and `192.168.30/40.0` mask `255.255.255.240` via `203.0.113.1`. `show running-config \| include ip route` also still has `192.168.70.0 255.255.255.224` via `203.0.113.6`. `show ip route 192.168.40.0` = `S 192.168.40.0/28 [1/0] via 203.0.113.1` | Private statics present again after Fig. 5.13 | FILED |
| Fig. 5.15 | `evidence/phase5/Fig_5.15_MAIN-RTR_ip_brief_and_route.png` | MAIN-RTR | Enable password accepted (text not shown). Gi0/0 unassigned up; Gi0/0.10–.60 and Gi0/1 `203.0.113.1` up; Method NVRAM; Gi0/2 and Vlan1 administratively down. Connected `192.168.10/20/50/60.0/26`, `192.168.30/40.0/28`, `203.0.113.0/30`. Default `S 0.0.0.0/0` via `203.0.113.2`. No `192.168.70.0` route in this table | Current main routing table. Branch is reached only by the default route in this capture | FILED |

Addressing (implemented, two WAN segments):

- Main-site WAN `203.0.113.0/30`: MAIN-RTR Gi0/1 `203.0.113.1`, ISP-RTR Gi0/0 `203.0.113.2` (Fig. 5.2, 5.3, 5.7, 5.15).
- Branch-site WAN `203.0.113.4/30`: ISP-RTR Gi0/1 `203.0.113.5`, BRANCH-RTR Gi0/1 `203.0.113.6` (Fig. 5.4–5.7, 5.9).
- Simulated Internet `198.51.100.0/24`: ISP-RTR Gi0/2 `198.51.100.1`, EXT-WEB `198.51.100.10`.

The original written plan swapped the branch-side pair (`203.0.113.5` on BRANCH-RTR and `203.0.113.6` on ISP-RTR). The addresses above are the ones that were configured. The /30 pings work.

CS-PC1 Fig. 5.11 results (authorised, as displayed): `192.168.20.11` 4/4; `192.168.30.10` 4/4; `198.51.100.10` 4/4; `192.168.70.11` 4/4.

Fig. 5.10 and Fig. 5.13 disagree: private statics present vs absent. Fig. 5.14 shows those statics configured again and `192.168.40.0/28` installed via `203.0.113.1`. A full `show ip route` was not recaptured in Fig. 5.14.

## Phase 6 — NAT/PAT and simulated Internet (partial)

| Figure | File | Device(s) | Demonstrates | Assessment relevance | Status |
|---|---|---|---|---|---|
| Fig. 6.1 | `evidence/phase6/Fig_6.1_EXT-WEB_static_IPv4.png` | EXT-WEB | Static `198.51.100.10/24`, GW `198.51.100.1`, DNS `198.51.100.10` | External server addressing | FILED |
| Fig. 6.2 | `evidence/phase6/Fig_6.2_EXT-WEB_HTTP_index.png` | EXT-WEB | HTTP On; `index.html` “External Financial Service” | Simulated Internet service | FILED |
| Fig. 6.3 | `evidence/phase6/Fig_6.3_MAIN-RTR_NAT_inside_on_physical_Gi0-0.png` | MAIN-RTR | NAT inside = Gi0/0 (physical); 0 translations; ACL 1 omits VLAN 40 | Failed NAT / T5 | FILED |
| Fig. 6.4 | `evidence/phase6/Fig_6.4_BRANCH-RTR_NAT_stats_before_translations.png` | BRANCH-RTR | Inside Gi0/0, outside Gi0/1; ACL 1 `192.168.70.0/27`; 0 translations | Pre-traffic NAT config | FILED |
| Fig. 6.5 | `evidence/phase6/Fig_6.5_MAIN-RTR_NAT_misses_zero_translations.png` | MAIN-RTR | Misses 4, translations still 0 | NAT not creating mappings | FILED |
| Fig. 6.6 | `evidence/phase6/Fig_6.6_BRANCH-RTR_NAT_translations_success.png` | BRANCH-RTR | `192.168.70.11` → `203.0.113.6` for `198.51.100.10`; 4 dynamic | Branch PAT working | FILED |
| Fig. 6.7 | `evidence/phase6/Fig_6.7_MAIN-RTR_NAT_translations_success.png` | MAIN-RTR | `192.168.10.11` → `203.0.113.1` for `198.51.100.10`; inside = Gi0/0.10–.60 | Main PAT working after fix | FILED |
| Fig. 6.8 | `evidence/phase6/Fig_6.8_MAIN-RTR_NAT_ACL1_includes_VLAN40.png` | MAIN-RTR | Still `ip nat inside source list 1 interface GigabitEthernet0/1 overload`. Standard ACL 1 permits VLANs 10/20/30/40/50/60, including `192.168.40.0 0.0.0.15` (144 matches). Multiple `ip nat inside`, one `ip nat outside` | Pre-exemption PAT ACL now includes management | FILED |
| Fig. 6.9 | `evidence/phase6/Fig_6.9_BRANCH-RTR_PAT_of_traffic_to_203.0.113.1.png` | BRANCH-RTR | Translations: `192.168.70.11` → inside global `203.0.113.6` for outside local `203.0.113.1`. ACL 1 `permit 192.168.70.0 0.0.0.31` (112 matches). Overload on Gi0/1 | Branch PAT applied to traffic toward the main WAN address | FILED |
| Fig. 6.10 | `evidence/phase6/Fig_6.10_MAIN-RTR_NAT-MAIN_exemption_configuration.png` | MAIN-RTR | Removed list 1 overload. Extended `NAT-MAIN`: deny each main subnet to `192.168.70.0 0.0.0.31`, then permit each subnet to `any`. `ip nat inside source list NAT-MAIN interface GigabitEthernet0/1 overload` | Inter-site traffic excluded from PAT | FILED |
| Fig. 6.11 | `evidence/phase6/Fig_6.11_BRANCH-RTR_NAT-BRANCH_exemption_configuration.png` | BRANCH-RTR | Removed list 1 overload. Extended `NAT-BRANCH`: `deny ip 192.168.70.0 0.0.0.31 192.168.0.0 0.0.255.255`; `permit ip 192.168.70.0 0.0.0.31 any`. Overload on Gi0/1 using `NAT-BRANCH` | Branch PAT skips `192.168.0.0/16` | FILED |
| Fig. 6.12 | `evidence/phase6/Fig_6.12_BRANCH-RTR_NAT-BRANCH_cleared_stats.png` | BRANCH-RTR | `clear ip nat translation `; `NAT-BRANCH` deny-then-permit; 0 translations; outside Gi0/1; inside Gi0/0; hits 11, misses 106 | Table cleared after ACL swap | FILED |
| Fig. 6.13 | `evidence/phase6/Fig_6.13_MAIN-RTR_NAT-MAIN_cleared_stats.png` | MAIN-RTR | `clear ip nat translation `; full `NAT-MAIN` deny/permit list; 0 translations; outside Gi0/1; inside Gi0/0.10–.60; hits 62, misses 192 | Table cleared; inside still on subinterfaces | FILED |
| Fig. 6.14 | `evidence/phase6/Fig_6.14_MGMT-PC1_ping_198.51.100.10.png` | MGMT-PC1 | Ping `198.51.100.10`: 4/4 | Management external ICMP after NAT change | FILED |
| Fig. 6.15 | `evidence/phase6/Fig_6.15_MGMT-PC1_ping_192.168.70.11.png` | MGMT-PC1 | Ping `192.168.70.11`: 4/4 | Management to branch without relying on PAT | FILED |
| Fig. 6.16 | `evidence/phase6/Fig_6.16_NAT-MAIN_VLAN40_to_branch_deny_4_matches.png` | MAIN-RTR | `NAT-MAIN` deny `192.168.40.0 0.0.0.15` to `192.168.70.0 0.0.0.31` shows 4 matches; other ACEs show no counts in this crop | Branch-bound management packets matched the NAT deny | FILED |
| Fig. 6.17 | `evidence/phase6/Fig_6.17_MAIN-RTR_PAT_192.168.40.10_to_external.png` | MAIN-RTR | Translations only for `192.168.40.10` → `203.0.113.1` toward `198.51.100.10` (icmp identifiers 117–120). No translation entry for `192.168.70.11` | External PAT kept; branch ping not translated. Inside local identifies the management host as `192.168.40.10` | FILED |

NAT observations: MAIN-RTR initially had `ip nat inside` on physical Gi0/0 (wrong for ROAS) and 0 translations (Fig. 6.3, 6.5). Later inside was on subinterfaces and translations appeared (Fig. 6.7). BRANCH PAT shown working (Fig. 6.6). Client ICMP to `198.51.100.10` succeeded (Fig. 5.11, 5.12). No HTTP browser evidence to EXT-WEB yet.

Standard ACL 1 matched every inside packet, including traffic toward the branch, so PAT was applied before the destination was a private site (Fig. 6.8, 6.9). `NAT-MAIN` and `NAT-BRANCH` deny those private destinations first, so they are routed without translation, then permit everything else for overload (Fig. 6.10–6.13). After the change, MGMT-PC1 reached both `198.51.100.10` and `192.168.70.11` (Fig. 6.14, 6.15). The branch ping matched the VLAN 40 NAT deny (4 matches, Fig. 6.16) and does not appear in the translation table; only the external session from inside local `192.168.40.10` was translated (Fig. 6.17). No `ipconfig` for MGMT-PC1 was supplied.

## Addressing table (from evidence so far)

| Device | Method | IPv4 | Mask | Gateway | DNS |
|---|---|---|---|---|---|
| MAIN-RTR Gi0/0.10 | `show ip int brief` Fig. 3.2 | 192.168.10.1 | /26 | — | — |
| MAIN-RTR Gi0/0.20 | `show ip int brief` Fig. 3.2 | 192.168.20.1 | /26 | — | — |
| MAIN-RTR Gi0/0.30 | `show ip int brief` Fig. 3.2 | 192.168.30.1 | /28 | — | — |
| MAIN-RTR Gi0/0.40 | `show ip int brief` Fig. 3.2 | 192.168.40.1 | /28 | — | — |
| MAIN-RTR Gi0/0.50 | `show ip int brief` Fig. 3.2 | 192.168.50.1 | /26 | — | — |
| MAIN-RTR Gi0/0.60 | `show ip int brief` Fig. 3.2 | 192.168.60.1 | /26 | — | — |
| MAIN-RTR Gi0/1 | `show ip int brief` Fig. 3.2 | 203.0.113.1 | /30 | — | — |
| ISP-RTR Gi0/0 | Fig. 5.7 | 203.0.113.2 | /30 | — | — |
| ISP-RTR Gi0/1 | Fig. 5.7 (swapped vs plan) | 203.0.113.5 | /30 | — | — |
| ISP-RTR Gi0/2 | Fig. 5.7 | 198.51.100.1 | /24 | — | — |
| BRANCH-RTR Gi0/0 | Fig. 5.4 | 192.168.70.1 | /27 | — | — |
| BRANCH-RTR Gi0/1 | Fig. 5.4 (swapped vs plan) | 203.0.113.6 | /30 | — | — |
| EXT-WEB | static Fig. 6.1 | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 | 198.51.100.10 |
| MAIN-SW SVI VLAN 40 | static (Fig. 4.18, 4.19) | 192.168.40.2 | 255.255.255.240 | 192.168.40.1 | — |
| INT-SRV1 | static (Fig. 4.1) | 192.168.30.10 | 255.255.255.240 | 192.168.30.1 | 192.168.30.10 |
| CS-PC1 | DHCP (Fig. 4.8–4.10) | 192.168.10.11 | 255.255.255.192 | 192.168.10.1 | 192.168.30.10 |
| FO-PC1 | DHCP (Fig. 4.11–4.13) | 192.168.20.11 | 255.255.255.192 | 192.168.20.1 | 192.168.30.10 |
| BRANCH-PC1 | DHCP (Fig. 4.14–4.16) | 192.168.70.11 | 255.255.255.224 | 192.168.70.1 | 192.168.30.10 |
| MGMT-PC1 | NAT inside local after its external ping (Fig. 6.17); no `ipconfig` | 192.168.40.10 | /28 implied | not screenshot | not screenshot |
| STAFF-LT1 | DHCP (Fig. 7.3–7.5) | 192.168.50.11 | 255.255.255.192 | 192.168.50.1 | 192.168.30.10 |
| GUEST-LT1 | DHCP (Fig. 7.7–7.9) | 192.168.60.12 | 255.255.255.192 | 192.168.60.1 | 192.168.30.10 |

## Open items

Reconciled against the screenshots already filed. Nothing below was added from a description alone. The assessment brief requires DNS and HTTP, and a meaningful hostname such as `portal.finance.local`. That name is an example. The names that were configured are `www.finance.local` and `intranet.finance.local`.

### COMPLETED — evidence now filed

| Item | Evidence |
|---|---|
| CS-PC1 ACL: `192.168.40.10` blocked, `192.168.30.10` and `198.51.100.10` allowed | Fig. 8.29 |
| FO-PC1 ACL: same three results | Fig. 8.30 |
| MGMT-PC1 SSH to MAIN-RTR `192.168.40.1`, then `show access-lists SSH-MGMT` with `permit 192.168.40.0 0.0.0.15` and 6 matches | Fig. 8.31. Password text is not visible. CS-PC1 SSH to `192.168.10.1` refused: Fig. 8.22. MGMT-PC1 SSH to BRANCH-RTR `192.168.70.1`: Fig. 8.25 |
| MAIN-RTR `show ip interface brief` and `show ip route`: Gi0/0.10–.60 and Gi0/1 `203.0.113.1` up; default via `203.0.113.2` | Fig. 5.15 |
| MAIN-SW `show vlan brief` and `show interfaces trunk`: VLANs 10–60, Fa0/2–Fa0/7, Gi0/1 802.1Q trunking, those six VLANs allowed, active, and forwarding | Fig. 3.3 |
| DNS records and CS-PC1 resolution plus HTTP to `http://www.finance.local` | Fig. 4.25–4.27. The page is the default Packet Tracer welcome page |
| BRANCH-PC1 ping `192.168.30.10`, `ping www.finance.local`, and browser `http://www.finance.local` | Fig. 4.28, Fig. 4.29, Fig. 4.30, Fig. 5.12. The page is the default Packet Tracer welcome page |
| STAFF-LT1 final addressing: Wireless0 `192.168.50.11/26`, gateway and DHCP server `192.168.50.1`, DNS `192.168.30.10`, suffix `finance.local` | Fig. 7.10, consistent with Fig. 7.3–7.4 |
| STAFF-LT1: `192.168.30.10` allowed, `192.168.40.10` blocked, `198.51.100.10` allowed | Fig. 8.32 |
| BRANCH IPsec SA `192.168.70.0/27` to `192.168.30.0/28`, encaps/encrypt 58, ESP `ACTIVE`, `esp-aes esp-sha-hmac`, tunnel | Fig. 9.28 and Fig. 9.29. Fig. 9.27–9.31 also show the other four selectors. VLAN 20 and VLAN 50 counters are zero |
| Guest ACL behaviour: `192.168.30.10` and `192.168.40.10` blocked, `198.51.100.10` allowed; `GUEST-FILTER` inbound on Gi0/0.60; deny 12 / permit 8 | Fig. 8.28, Fig. 8.4, Fig. 8.6. The guest address shown by `ipconfig` is `192.168.60.12` |
| MAIN-RTR ROAS configuration: Gi0/0.10–.60 `encapsulation dot1Q` and gateway addresses | Fig. 3.1. Operational state: Fig. 3.2 and Fig. 5.15. Switch trunk: Fig. 3.3 |
| VTY `access-class SSH-MGMT in` in the running-config | Fig. 3.8. This was optional supporting configuration; it is now filed |

### REQUIRED — missing evidence

None.

### OPTIONAL — would strengthen the report

| Item | Note |
|---|---|
| Custom internal web page | HTTP by hostname is already shown. The returned page is the Packet Tracer default |
| Exact name `portal.finance.local` | The brief gives this as an example ("such as"), not as the only acceptable name |
| GUEST-AP Config tab | Guest SSID is seen from the client scan (Fig. 7.6). The AP configuration screen was not supplied |
| MGMT-PC1 `ipconfig` | Fig. 6.17 shows inside local `192.168.40.10` for the management PC's external ping. No `ipconfig` screenshot |
| Rest of MAIN `show crypto ipsec sa` (VLAN 50 proxy) | BRANCH pages now include proxies to VLAN 10, 20, 30, 40, and 50. MAIN still has no VLAN 50 page |
| BRANCH transform-set configuration command | The map on BRANCH references `FINANCE-SET` (Fig. 9.17–9.18) |
| Guest pings to VLAN 20, 50, or 70 | The ACL denies `192.168.0.0/16`. Tested destinations are `192.168.30.10`, `192.168.40.10`, and, earlier, `192.168.10.11` |
| A DHCP binding table that lists current leases | Fig. 4.23–4.24 show zero leases. Earlier client `ipconfig` captures show addresses. Fig. 3.5 shows the pool configuration, not current bindings |

### NOT REQUIRED by the current design

| Item | Note |
|---|---|
| An ACL applied on Gi0/0.40 | Management restriction is on the source VLANs (`CS-FILTER`, `FO-FILTER`) and on the VTY lines (`SSH-MGMT`). Those are the controls the tests exercise |
| GUEST-LT1 address `192.168.60.11` | The filed DHCP address is `192.168.60.12` (Fig. 7.7). That address is valid evidence |
| A `169.254` guest DHCP failure as a troubleshooting incident | No such screenshot is in the filed set, so no incident was opened |
