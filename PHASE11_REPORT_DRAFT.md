# Design and Critical Evaluation of a Segmented Two-Site Network for a Financial Services Organisation

## 1. Organisational context

A financial-services organisation, with about 40–60 users at the main site and 10–15 at the branch, must separate customer, finance, server, management, staff-wireless and guest-wireless traffic while authorised users still reach shared services (Figures 1.1 and 1.2). Segmentation, restricted administration and encrypted inter-site paths follow from the sensitivity of client data (Rekhter et al., 1996; Scarfone and Hoffman, 2009). The build was frozen in Cisco Packet Tracer. Only filed tests are claimed.

<!-- NOCOUNT-START -->
![Figure 1.1 Network topology](evidence/FinanceOrg_Network_Topology.png)

Figure 1.1. Labelled topology diagram of the two-site network, showing the main site, the branch, the simulated ISP and the departmental groups. Implemented addresses, filters and VPN selectors are those verified in the later figures.

![Figure 1.2 Logical topology](evidence/phase1/Fig_1.2_logical_topology.png)

Figure 1.2. Logical topology of the saved artefact, showing the main site, the branch, the simulated ISP and the internal and external servers.
<!-- NOCOUNT-END -->

## 2. Network design and addressing

Private addressing keeps internal hosts out of public space (Rekhter et al., 1996). A /26 yields 62 hosts, a /28 yields 14, and a /27 yields 30. User VLANs therefore have spare capacity for the stated headcount, while the server /28 is the first subnet that would fill. DHCP excludes .1 to .10 so gateways and servers are not leased (Table 1). The simulated WAN uses documentation prefixes (Arkko, Cotton and Vegoda, 2010): MAIN-RTR 203.0.113.1 with ISP next hop 203.0.113.2, and the implemented branch pair ISP 203.0.113.5 with BRANCH-RTR 203.0.113.6. That pair reverses the original proposal, and later NAT and VPN configuration follows it. The simulated external server is 198.51.100.10.

<!-- NOCOUNT-START -->
Table 1. Implemented addressing plan.

| Network | Prefix | Gateway | Role |
|---|---|---|---|
| VLAN 10 Customer Support | 192.168.10.0/26 | 192.168.10.1 | Department users |
| VLAN 20 Financial Operations | 192.168.20.0/26 | 192.168.20.1 | Department users |
| VLAN 30 Servers | 192.168.30.0/28 | 192.168.30.1 | DNS and HTTP |
| VLAN 40 Management | 192.168.40.0/28 | 192.168.40.1 | Infrastructure administration |
| VLAN 50 Staff Wi-Fi | 192.168.50.0/26 | 192.168.50.1 | Staff wireless |
| VLAN 60 Guest Wi-Fi | 192.168.60.0/26 | 192.168.60.1 | Guest wireless |
| Branch | 192.168.70.0/27 | 192.168.70.1 | Regional staff |
| Main WAN | 203.0.113.0/30 | 203.0.113.1 / 203.0.113.2 | Main site to ISP |
| Branch WAN | 203.0.113.4/30 | 203.0.113.5 / 203.0.113.6 | ISP to branch |
| Simulated external host | 198.51.100.10/24 | 198.51.100.1 | Simulated external service |
<!-- NOCOUNT-END -->

## 3. VLAN segmentation and router-on-a-stick

VLANs give each department its own broadcast domain (IEEE, 2018). Ports Fa0/2 to Fa0/7 place hosts and access points in VLANs 10 to 60, and 802.1Q carries them on one uplink. Figure 3.3 shows Gi0/1 trunking, with those VLANs allowed and forwarding.

<!-- NOCOUNT-START -->
![Figure 3.3 Trunk and VLAN verification](evidence/phase3/Fig_3.3_MAIN-SW_trunk_trunking_and_vlan_brief.png)

Figure 3.3. MAIN-SW VLAN membership and Gi0/1 operating as an 802.1Q trunk with VLANs 10–60 forwarding.
<!-- NOCOUNT-END -->

Router-on-a-stick was chosen so one interface can gateway every VLAN. Gi0/0 has no address. Figure 3.1 shows dot1Q 10 at 192.168.10.1/26, dot1Q 20 at 192.168.20.1/26, dot1Q 30 at 192.168.30.1/28, dot1Q 40 at 192.168.40.1/28, dot1Q 50 at 192.168.50.1/26 and dot1Q 60 at 192.168.60.1/26. Different VLANs cannot communicate at Layer 2. Layer 3 forwarding happens only if no access list denies the packet. Figure 5.15 shows the subinterfaces and Gi0/1 at 203.0.113.1 up, with the connected routes installed. Customer Support can reach Financial Operations. The branch uses access VLAN 70 and gateway 192.168.70.1/27, not subinterfaces.

<!-- NOCOUNT-START -->
![Figure 3.1 ROAS configuration](evidence/phase3/Fig_3.1_MAIN-RTR_ROAS_subinterfaces.png)

Figure 3.1. MAIN-RTR router-on-a-stick configuration: 802.1Q subinterfaces for VLANs 10–60, each with its own gateway.
<!-- NOCOUNT-END -->

<!-- NOCOUNT-START -->
![Figure 5.15 Main router state](evidence/phase5/Fig_5.15_MAIN-RTR_ip_brief_and_route.png)

Figure 5.15. Operational subinterfaces and the main-site default route via 203.0.113.2. No specific route to 192.168.70.0/27 is present.
<!-- NOCOUNT-END -->

## 4. DHCP, DNS and HTTP

DHCP supplies an address, mask, gateway .1, DNS 192.168.30.10 and domain finance.local (Droms, 1997). The server stays static at 192.168.30.10/28 and the switch management address at 192.168.40.2/28. Endpoint configuration, not the router binding table, is the lease evidence: the table later shows zero leases and is not a pass. Issued addresses are 192.168.10.11, 192.168.20.11, 192.168.70.11, 192.168.50.11 and guest 192.168.60.12. DNS aims www.finance.local and intranet.finance.local at 192.168.30.10 (Figure 4.25; Mockapetris, 1987). portal.finance.local was not configured. Customer Support resolves both names and the branch resolves www.finance.local. Both load http://www.finance.local and receive the default Packet Tracer page (Figures 4.27 and 4.30; Fielding, Nottingham and Reschke, 2022). No custom site was implemented.

<!-- NOCOUNT-START -->
![Figure 4.25 DNS records](evidence/phase4/Fig_4.25_INT-SRV1_DNS_records.png)

Figure 4.25. DNS records on INT-SRV1 for www.finance.local and intranet.finance.local.

![Figure 4.27 Customer Support HTTP](evidence/phase4/Fig_4.27_CS-PC1_browser_www.finance.local.png)

Figure 4.27. Customer Support loading http://www.finance.local. The page returned is the default Packet Tracer page.

![Figure 4.30 Branch HTTP](evidence/phase4/Fig_4.30_BRANCH-PC1_browser_www.finance.local.png)

Figure 4.30. The branch client loading the same URL and receiving the same default page.
<!-- NOCOUNT-END -->

## 5. Routing, NAT and the simulated external network

Static defaults suit three routers. MAIN-RTR uses 203.0.113.2 and has no route to 192.168.70.0/27 (Figure 5.15), so branch-bound traffic depends on ISP static routes. The branch default uses 203.0.113.5. Pings succeed both ways. The ISP routes appear, disappear and return across three captures, and the gap has no recorded cause.

Inside NAT is on the subinterfaces and outside NAT is on the WAN interface. NAT on the physical parent produced no translations, because packets arrive on the subinterfaces. Hosts using 198.51.100.10 were then translated to 203.0.113.1, and 192.168.70.11 to 203.0.113.6. Inter-site packets must stay untranslated or the VPN selectors will not match. The first lists translated them; the replacement lists deny private destinations first. A management ping to 192.168.70.11 then succeeded without a translation, while 192.168.40.10 stayed translated (Figure 6.17). Customer Support, the branch, staff and guests can ping 198.51.100.10. No client opened it in a browser.

<!-- NOCOUNT-START -->
![Figure 6.17 NAT translation and exemption](evidence/phase6/Fig_6.17_MAIN-RTR_PAT_192.168.40.10_to_external.png)

Figure 6.17. PAT of 192.168.40.10 to 203.0.113.1 for the simulated external host, with no translation of the branch destination.
<!-- NOCOUNT-END -->

## 6. Wireless access

Staff and guests use separate access points and subnets. FINANCE-STAFF uses WPA2-PSK and AES (Figure 7.1). That check proves knowledge of a shared secret, not the identity of a user, and 802.1X was not demonstrated. The staff laptop receives 192.168.50.11/26. The guest laptop sees FINANCE-GUEST and receives 192.168.60.12/26 (Figure 7.7, Appendix A). The guest access-point configuration page was not captured. Guest restriction is enforced by the Layer-3 filter below.

<!-- NOCOUNT-START -->
![Figure 7.1 Staff wireless security](evidence/phase7/Fig_7.1_STAFF-AP_WPA2-PSK_SSID.png)

Figure 7.1. Staff SSID FINANCE-STAFF secured with WPA2-PSK and AES.
<!-- NOCOUNT-END -->

## 7. Access control and secure management

Each filter is inbound on the source subinterface, and Gi0/0.40 has no access list. Least privilege means a role reaches only what it needs (Scarfone and Hoffman, 2009). From Customer Support, 192.168.40.10 is unreachable from 192.168.10.1, while the server and 198.51.100.10 reply (Figure 8.29). Financial Operations matches that pattern from 192.168.20.1 (Figure 8.30, Appendix A). The unreachable source is the department gateway, so this is an access-list denial, not a missing route.

<!-- NOCOUNT-START -->
![Figure 8.29 Customer Support access test](evidence/phase8/Fig_8.29_CS-PC1_deny_mgmt_permit_server_and_external.png)

Figure 8.29. Customer Support denied to the management host and still able to reach the internal server and the simulated external host.
<!-- NOCOUNT-END -->

Staff may reach the server subnet, then other 192.168.0.0/16 destinations are denied, and remaining traffic is permitted. Figure 8.32 shows the server and 198.51.100.10 reachable, and 192.168.40.10 unreachable from 192.168.50.1. Other internal staff destinations were not pinged. Guests are denied 192.168.0.0/16. The same internal pings succeeded before the filter and afterwards were unreachable from 192.168.60.1, while 198.51.100.10 still replied (Figure 8.28). The tested denials are the server, the management host and 192.168.10.11. VLAN 20, VLAN 50 and the branch were not pinged from the guest.

<!-- NOCOUNT-START -->
![Figure 8.32 Staff wireless access test](evidence/phase8/Fig_8.32_STAFF-LT1_permit_server_deny_mgmt_permit_external.png)

Figure 8.32. Staff Wi-Fi permitted to the internal server and the simulated external host, and denied to the management host.
<!-- NOCOUNT-END -->

<!-- NOCOUNT-START -->
![Figure 8.28 Guest access test](evidence/phase8/Fig_8.28_GUEST-LT1_deny_server_and_mgmt_permit_external.png)

Figure 8.28. Guest Wi-Fi denied to internal hosts by the guest gateway, with simulated external ICMP still available.
<!-- NOCOUNT-END -->

SSH version 2, local login and SSH-only virtual terminals admit only 192.168.40.0/28 (Ylonen and Lonvick, 2006). The management PC reaches a privileged prompt on MAIN-RTR, with six permit matches (Figure 8.31), and also on the branch router. SSH from Customer Support to 192.168.10.1 is refused (Figure 8.22, Appendix A). That test used the customer-support gateway, not the management address. Telnet was not tested and is not an allowed transport (Table 2).

<!-- NOCOUNT-START -->
![Figure 8.31 Management SSH](evidence/phase8/Fig_8.31_MGMT-PC1_SSH_SSH-MGMT_6_matches.png)

Figure 8.31. Management SSH to MAIN-RTR, with the management subnet permitted and six matches recorded.
<!-- NOCOUNT-END -->

<!-- NOCOUNT-START -->
Table 2. Security controls and the flows used to test them.

| Control | Intended effect | Tested result |
|---|---|---|
| Customer Support and Financial Operations filters | Block the management subnet; allow the server and simulated external host | Management host unreachable from the source gateway; server and 198.51.100.10 reply |
| Staff wireless filter | Allow the server subnet; block other internal networks; allow external traffic | Server and 198.51.100.10 reply; management host unreachable |
| Guest filter | Block 192.168.0.0/16; allow external traffic | Tested internal hosts unreachable; 198.51.100.10 replies |
| SSH access class | Permit SSH only from 192.168.40.0/28 | Management SSH succeeds; Customer Support SSH to 192.168.10.1 is refused |
| VPN interesting traffic | Protect VLANs 10–50 with the branch; omit guests | Server selector shows 58 encrypted packets |
<!-- NOCOUNT-END -->

## 8. Site-to-site IPsec

Both routers use IKEv1 with AES, SHA, a pre-shared key and Diffie–Hellman group 2 toward the implemented peers (Harkins and Carrel, 1998; Kent and Seo, 2005). ESP with AES and SHA-HMAC is applied by a crypto map on each WAN interface (Kent, 2005). Protected traffic is VLANs 10 to 50 with 192.168.70.0/27. Guests are excluded. Figure 9.19 shows the IKE association ACTIVE between 203.0.113.1 and 203.0.113.6.

<!-- NOCOUNT-START -->
![Figure 9.19 IKE security association](evidence/phase9/Fig_9.19_MAIN-RTR_ISAKMP_SA_QM_IDLE_ACTIVE.png)

Figure 9.19. Active IKE security association between the implemented WAN addresses.
<!-- NOCOUNT-END -->

The branch association from 192.168.70.0/27 to 192.168.30.0/28 has 58 encapsulated and 58 encrypted packets (Figure 9.28). Figure 9.29 shows it ACTIVE, esp-aes esp-sha-hmac, tunnel mode. The non-zero encapsulation and encryption counters provide evidence that traffic matching the Branch-to-Server-VLAN security association was processed by IPsec. They do not show that all 58 packets came from the browser. Separately, the branch PC pings 192.168.30.10, resolves www.finance.local and loads that URL. Those results are correlated, not one packet trace. The VLAN 20 and VLAN 50 selectors are ACTIVE with zero counters, so they are not traffic evidence (Figure 9.30, Appendix A). The VLAN 40 selector shows 168 encrypted packets, untied to one session. The branch transform-set command was not captured; the map names the same set.

<!-- NOCOUNT-START -->
![Figure 9.28 Server-VLAN IPsec counters](evidence/phase9/Fig_9.28_BRANCH-RTR_IPsec_SA_VLAN20_zero_VLAN30_encaps_58.png)

Figure 9.28. Branch IPsec counters: the VLAN 20 selector has zero packets, and the server-VLAN selector has 58 encapsulated and 58 encrypted packets.

![Figure 9.29 Server-VLAN ESP security association](evidence/phase9/Fig_9.29_BRANCH-RTR_IPsec_SA_VLAN30_ESP_VLAN40_encaps_168.png)

Figure 9.29. The server-VLAN ESP association is ACTIVE, uses esp-aes and esp-sha-hmac, and is in tunnel mode.
<!-- NOCOUNT-END -->

## 9. Testing

Forty-eight tests passed and none failed. The binding-table check is not evidenced and is not a pass. Negative tests matter because successful pings cannot show that a filter is enforcing a boundary. Guest pings to internal hosts succeeded before the filter and failed after it. Table 3 summarises the argument. Appendix B holds the full matrix.

<!-- NOCOUNT-START -->
Table 3. Selected tests. Denial is a pass where denial was the expected control.

| Flow | Expected | Observed | Evidence |
|---|---|---|---|
| Customer Support to server, peer department, branch and 198.51.100.10 | Allowed | 4/4 | Fig. 5.11, Fig. 8.29 |
| Branch to 192.168.30.10 and www.finance.local | Allowed | Ping, DNS and HTTP succeed | Fig. 4.28, Fig. 4.30 |
| Customer Support and Financial Operations to 192.168.40.10 | Blocked | Unreachable from the source gateway | Fig. 8.29, Fig. 8.30 |
| Staff Wi-Fi to server, management host and 198.51.100.10 | Allow, block, allow | Matches that pattern | Fig. 8.32 |
| Guest to tested internal hosts and 198.51.100.10 | Block, allow | Unreachable from 192.168.60.1; external replies | Fig. 8.28 |
| Management SSH; Customer Support SSH | Allow; refuse | Privileged prompt; connection refused | Fig. 8.31, Fig. 8.22 |
| Branch to server-VLAN IPsec selector | Encrypted traffic | 58 encapsulated and 58 encrypted; ACTIVE | Fig. 9.28, Fig. 9.29 |
| DHCP binding table | Current leases listed | Zero leases displayed | Fig. 4.23, Fig. 4.24 |
<!-- NOCOUNT-END -->

## 10. Troubleshooting

The trunk list first omitted VLAN 40. Adding VLANs 10 to 60 was later confirmed by forwarding. The port was also operationally down, and no capture shows the recovery, so that cause is not established. Gi0/0.50 was missing from one interface list and up in the next. Its creation command was not captured, so that cause is not established either. The final configuration contains it, and the staff client is addressed on VLAN 50. NAT on the physical parent created no mappings because packets arrive on the subinterfaces; moving it to Gi0/0.10 through Gi0/0.60 produced mappings to 203.0.113.1. Permitting whole inside subnets also translated inter-site traffic. Denying private destinations first left the tested branch flow untranslated and kept external translation. The security package became the running Evaluation licence only after reload. A pre-reload save was not captured.

## 11. Critical evaluation

Departmental separation, a management subnet, separate staff and guest wireless networks, SSH from 192.168.40.0/28 only, and an encrypted path to the shared server are the strengths. User subnets have spare addresses. Router-on-a-stick, the single trunk and the single ISP router are single points of failure, with no standby gateway. The server /28 will not hold many more servers. WPA2-PSK does not identify a person, the VPN key is visible in the captures, and the page has no evidenced login. Branch traffic follows only a default route, and the ISP static routes were missing in one capture. No throughput test was run, so performance and reliability are not numerical results.

A UK firm would have duties under the Data Protection Act 2018. This laboratory does not implement that regime, and the default page holds no client records. Segmentation and IPsec reduce exposure on the simulated WAN. They are not a privacy programme. Hostname access was not an accessibility test. Professional practice here is to disclose the missing guest access-point page, the missing management-PC address screen, the unresolved trunk and subinterface causes, the zero-counter selectors, and the 58 packets that cannot be tied one-for-one to the browser.

Centralised SDN policy, delivered as SD-WAN, could replace that single default route (Kreutz et al., 2015). Neither was built. Static routing remains proportionate for three routers.

## 12. Conclusion

The tested network shows VLAN separation, router-on-a-stick forwarding, user DHCP, DNS and HTTP by the implemented names, separate wireless addressing, source access lists, management SSH, translation to a simulated external host, and a branch-to-server IPsec association with 58 encrypted packets. Single points of failure and the evidence limits remain part of that result.

## References

Arkko, J., Cotton, M. and Vegoda, L. (2010) IPv4 Address Blocks Reserved for Documentation. RFC 5737. Fremont, CA: Internet Engineering Task Force.

Data Protection Act 2018, c. 12. London: The Stationery Office.

Droms, R. (1997) Dynamic Host Configuration Protocol. RFC 2131. Fremont, CA: Internet Engineering Task Force.

Fielding, R., Nottingham, M. and Reschke, J. (2022) HTTP Semantics. RFC 9110. Fremont, CA: Internet Engineering Task Force.

Harkins, D. and Carrel, D. (1998) The Internet Key Exchange (IKE). RFC 2409. Fremont, CA: Internet Engineering Task Force.

IEEE (2018) IEEE Standard for Local and Metropolitan Area Networks — Bridges and Bridged Networks. IEEE Std 802.1Q-2018. New York: IEEE.

Kent, S. (2005) IP Encapsulating Security Payload (ESP). RFC 4303. Fremont, CA: Internet Engineering Task Force.

Kent, S. and Seo, K. (2005) Security Architecture for the Internet Protocol. RFC 4301. Fremont, CA: Internet Engineering Task Force.

Kreutz, D., Ramos, F.M.V., Verissimo, P.E., Rothenberg, C.E., Azodolmolky, S. and Uhlig, S. (2015) ‘Software-defined networking: a comprehensive survey’, Proceedings of the IEEE, 103(1), pp. 14–76.

Mockapetris, P. (1987) Domain Names — Implementation and Specification. RFC 1035. Fremont, CA: Internet Engineering Task Force.

Rekhter, Y., Moskowitz, B., Karrenberg, D., de Groot, G.J. and Lear, E. (1996) Address Allocation for Private Internets. RFC 1918. Fremont, CA: Internet Engineering Task Force.

Scarfone, K. and Hoffman, P. (2009) Guidelines on Firewalls and Firewall Policy. NIST Special Publication 800-41 Revision 1. Gaithersburg, MD: National Institute of Standards and Technology.

Ylonen, T. and Lonvick, C. (2006) The Secure Shell (SSH) Protocol Architecture. RFC 4251. Fremont, CA: Internet Engineering Task Force.

## Appendix A. Further figures

<!-- NOCOUNT-START -->
Figure 7.7. Guest laptop DHCP address 192.168.60.12/26. File: `evidence/phase7/Fig_7.7_GUEST-LT1_DHCP_192.168.60.12.png`.

Figure 8.22. SSH from Customer Support to 192.168.10.1 refused. File: `evidence/phase8/Fig_8.22_CS-PC1_SSH_connection_refused.png`.

Figure 8.30. Financial Operations denied to the management host and still able to reach the server and the simulated external host. File: `evidence/phase8/Fig_8.30_FO-PC1_deny_mgmt_permit_server_and_external.png`.

Figure 9.30. Branch IPsec selector for VLAN 50, ACTIVE, with zero packet counters. File: `evidence/phase9/Fig_9.30_BRANCH-RTR_IPsec_SA_VLAN40_ESP_VLAN50_zero.png`.
<!-- NOCOUNT-END -->

## Appendix B. Test matrix

`FINAL_TEST_MATRIX.md`: 48 PASS, 0 FAIL, 1 NOT EVIDENCED.

## Appendix C. Troubleshooting log

`evidence/TROUBLESHOOTING_LOG.md`. T1 and T3 have no evidenced cause.
