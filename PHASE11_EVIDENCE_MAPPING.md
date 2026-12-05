# Phase 11 evidence mapping

Every substantive technical claim in `PHASE11_REPORT_DRAFT.md` is listed against the filed figure or log entry that supports it. Claims about design intent are marked as argument, not as a test result.

| Claim in the draft | Evidence |
|---|---|
| The saved network contains the main site, branch, ISP and both servers | Fig. 1.2 |
| VLAN 10 is 192.168.10.0/26, gateway 192.168.10.1 | Fig. 3.1, Fig. 5.15, Table 1 |
| VLAN 20 is 192.168.20.0/26, gateway 192.168.20.1 | Fig. 3.1, Fig. 5.15 |
| VLAN 30 is 192.168.30.0/28, gateway 192.168.30.1 | Fig. 3.1, Fig. 5.15 |
| VLAN 40 is 192.168.40.0/28, gateway 192.168.40.1 | Fig. 3.1, Fig. 5.15 |
| VLAN 50 is 192.168.50.0/26, gateway 192.168.50.1 | Fig. 3.1, Fig. 5.15 |
| VLAN 60 is 192.168.60.0/26, gateway 192.168.60.1 | Fig. 3.1, Fig. 5.15 |
| Branch LAN is 192.168.70.0/27, gateway 192.168.70.1 | Fig. 5.4, Fig. 4.15; stated in sections 2 and 3 |
| MAIN-RTR is 203.0.113.1 and the ISP next hop is 203.0.113.2 | Fig. 5.7, Fig. 5.15 |
| Implemented branch WAN pair is ISP 203.0.113.5 and BRANCH-RTR 203.0.113.6 | Fig. 5.4, Fig. 5.7; T4 |
| That pair reverses the original written proposal | T4 and the project brief. Not a new test |
| Simulated external server is 198.51.100.10 | Fig. 6.1 |
| DHCP excludes .1 to .10 | Fig. 3.5, Fig. 4.24 |
| A /26 has 62 usable addresses, a /28 has 14, a /27 has 30 | Subnet arithmetic from the implemented masks. Not a Packet Tracer output |
| Fa0/2 to Fa0/7 are in VLANs 10 to 60 | Fig. 3.3, Fig. 2.2 |
| Gi0/1 is an 802.1Q trunk forwarding VLANs 10 to 60 | Fig. 3.3 |
| Gi0/0 has no IP address | Fig. 3.1, Fig. 3.6 |
| The six dot1Q subinterfaces and gateways match the design | Fig. 3.1 |
| Those subinterfaces and Gi0/1 are up | Fig. 5.15 |
| Customer Support can reach Financial Operations | Fig. 5.11, Fig. 8.10 |
| Branch VLAN 70 is an access VLAN | Fig. 2.7, Fig. 2.9 |
| DHCP options are gateway .1, DNS 192.168.30.10 and finance.local | Fig. 3.5, Fig. 4.9, Fig. 7.10 |
| INT-SRV1 is static at 192.168.30.10/28 | Fig. 4.1 |
| Switch management address is 192.168.40.2/28 | Fig. 4.18 |
| Issued addresses are .11 for CS, FO, branch and staff, and guest .12 | Fig. 4.9, Fig. 4.12, Fig. 4.15, Fig. 7.10, Fig. 7.7 |
| The binding table shows zero leases and is not a pass | Fig. 4.23, Fig. 4.24; test T-49 |
| DNS names www.finance.local and intranet.finance.local point at 192.168.30.10 | Fig. 4.25 |
| portal.finance.local was not configured | Fig. 4.25 shows only the two implemented names |
| Customer Support resolves both names | Fig. 4.26 |
| The branch resolves www.finance.local | Fig. 4.28 |
| Both sites load http://www.finance.local and receive the default Packet Tracer page | Fig. 4.27, Fig. 4.30 |
| MAIN-RTR has no specific route to 192.168.70.0/27 and uses 203.0.113.2 | Fig. 5.15 |
| Branch default route uses 203.0.113.5 | Fig. 5.9, Fig. 9.24 |
| ISP private routes appear, disappear and return | Fig. 5.10, Fig. 5.13, Fig. 5.14. Cause not recorded |
| NAT on the physical parent produced no translations | Fig. 6.3, Fig. 6.5; T5 |
| Later translations use 203.0.113.1 and, on the branch, 203.0.113.6 | Fig. 6.7, Fig. 6.6 |
| Inter-site traffic was translated, then exempted | Fig. 6.9, Fig. 6.10, Fig. 6.16, Fig. 6.17; T6 |
| Management ping to 192.168.70.11 succeeded and was not translated | Fig. 6.15, Fig. 6.16, Fig. 6.17 |
| CS, branch, staff and guest can ping 198.51.100.10 | Fig. 5.11, Fig. 5.12, Fig. 8.32, Fig. 8.28 |
| No client browser session to the external server was captured | Absence in the evidence register. Fig. 6.2 is the server index only |
| FINANCE-STAFF uses WPA2-PSK and AES | Fig. 7.1, Fig. 7.2 |
| 802.1X was not demonstrated | Fig. 7.1 shows PSK. No 802.1X capture exists |
| Guest sees FINANCE-GUEST and receives 192.168.60.12/26 | Fig. 7.6, Fig. 7.7 |
| Guest access-point configuration page was not captured | Recorded absence. Fig. 7.6 is the client scan |
| No access list is applied to Gi0/0.40 | Fig. 3.1 |
| Customer Support: management blocked, server and external allowed | Fig. 8.29 |
| Financial Operations: same pattern | Fig. 8.30 |
| Unreachable replies come from the source gateway | Fig. 8.29, Fig. 8.30, Fig. 8.32, Fig. 8.28 |
| Staff: server and external allowed, management host blocked | Fig. 8.32 |
| Other internal staff destinations were not pinged | No such capture is filed |
| Guest internal tests failed after previously succeeding; external ICMP remained | Fig. 8.1, Fig. 8.5, Fig. 8.28 |
| Guest was not tested to VLAN 20, VLAN 50 or the branch | No such capture is filed |
| SSH version 2, local login, SSH-only transport, access class for 192.168.40.0/28 | Fig. 8.19, Fig. 3.8, Fig. 8.20 |
| Management SSH to MAIN-RTR succeeds and the permit counter is 6 | Fig. 8.31 |
| Management SSH to the branch router succeeds | Fig. 8.25 |
| Customer Support SSH to 192.168.10.1 is refused | Fig. 8.22 |
| That SSH test did not target 192.168.40.1 | Fig. 8.22 |
| Telnet was not tested | No Telnet capture. Fig. 3.8 shows `transport input ssh` |
| IKEv1 policy is AES, SHA, pre-shared key, Diffie–Hellman group 2 | Fig. 9.6, Fig. 9.7, Fig. 9.9, Fig. 9.10 |
| ESP transform is esp-aes esp-sha-hmac on the WAN crypto map | Fig. 9.12, Fig. 9.16, Fig. 9.18, Fig. 9.29 |
| Interesting traffic is VLANs 10–50 with 192.168.70.0/27; guests are excluded | Fig. 9.13, Fig. 9.14, Fig. 3.8 |
| IKE association between 203.0.113.1 and 203.0.113.6 is ACTIVE | Fig. 9.19, Fig. 9.24 |
| Server selector has 58 encapsulated and 58 encrypted packets and is ACTIVE in tunnel mode | Fig. 9.28, Fig. 9.29 |
| Those 58 packets are not identified as the browser session | Interpretation required by the audit. Fig. 4.30 is a separate HTTP result |
| Branch PC pings 192.168.30.10, resolves the name and loads the page | Fig. 4.28, Fig. 4.29, Fig. 4.30, Fig. 5.12 |
| VLAN 20 and VLAN 50 selectors are ACTIVE with zero counters | Fig. 9.28, Fig. 9.30 |
| VLAN 40 selector shows 168 encrypted packets, not tied to one session | Fig. 9.29 |
| Branch transform-set create command was not captured | The map names FINANCE-SET in Fig. 9.17 and Fig. 9.18. The create command is absent |
| 48 tests passed, none failed, binding table not evidenced | `FINAL_TEST_MATRIX.md` |
| VLAN 40 was missing from the trunk list and was later forwarding | Fig. 2.4, Fig. 2.5, Fig. 3.3; T2 |
| The trunk was operationally down and the recovery action was not captured | Fig. 2.4, Fig. 2.6, Fig. 4.19, Fig. 3.3; T1 |
| Gi0/0.50 was absent, then present; the create command was not captured | Fig. 3.2a, Fig. 3.2, Fig. 3.1; T3 |
| Security licence became current only after reload and is Evaluation | Fig. 9.1, Fig. 9.2, Fig. 9.4; T7 |
| A save immediately before that reload was not captured | T7 |
| No standby gateway, no throughput test, no custom page, no SDN or SD-WAN implementation | These are absences in the filed evidence, stated as limits |
| Management PC address screen was not captured | Fig. 6.17 identifies 192.168.40.10 as the inside local address. No ipconfig |
