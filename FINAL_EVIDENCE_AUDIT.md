# Final evidence audit

The Packet Tracer implementation and the screenshot set are frozen. This audit uses `evidence/EVIDENCE_REGISTER.md`, the 160 screenshots under `evidence/phase1` through `evidence/phase9`, and `evidence/TROUBLESHOOTING_LOG.md`. No test, counter, address, or requirement was added beyond those files.

## 1. Executive evidence summary

The filed evidence supports a two-site financial-services network in Cisco Packet Tracer. The main site has six VLANs on a router-on-a-stick, DHCP for the user and wireless subnets, DNS and HTTP on `192.168.30.10`, WPA2-PSK staff wireless, a separate guest subnet, inbound ACLs, SSH restricted to the management subnet, PAT to a simulated Internet host, and a site-to-site IPsec tunnel. The branch LAN is `192.168.70.0/27`.

Fifteen requirements in `REQUIREMENTS_TRACEABILITY_MATRIX.md` are verified. The functional test matrix has 48 PASS results and 0 FAIL results. One DHCP binding-table check is NOT EVIDENCED and is not used as a lease proof. Required evidence gaps are none.

The strongest single VPN result is the branch security association from `192.168.70.0/27` to `192.168.30.0/28`: 58 packets encapsulated and 58 packets encrypted, ESP `esp-aes esp-sha-hmac`, tunnel mode, status ACTIVE (Fig. 9.28, Fig. 9.29). BRANCH-PC1 can ping that server, resolve `www.finance.local`, and load its HTTP page (Fig. 4.28, Fig. 4.29, Fig. 4.30). Those are separate network-layer, name-service, application-layer, and encryption results. The 58 packets are not identified one-for-one with the browser session.

## 2. Architecture verification

| Item | Evidenced value |
|---|---|
| VLAN 10 CUSTOMER_SUPPORT | 192.168.10.0/26, gateway 192.168.10.1 |
| VLAN 20 FINANCIAL_OPERATIONS | 192.168.20.0/26, gateway 192.168.20.1 |
| VLAN 30 SERVERS | 192.168.30.0/28, gateway 192.168.30.1 |
| VLAN 40 MANAGEMENT | 192.168.40.0/28, gateway 192.168.40.1 |
| VLAN 50 STAFF_WIFI | 192.168.50.0/26, gateway 192.168.50.1 |
| VLAN 60 GUEST_WIFI | 192.168.60.0/26, gateway 192.168.60.1 |
| Branch | 192.168.70.0/27, gateway 192.168.70.1 |
| Main WAN | MAIN-RTR 203.0.113.1, ISP 203.0.113.2 |
| Branch WAN | ISP 203.0.113.5, BRANCH-RTR 203.0.113.6 |
| Simulated external server | 198.51.100.10 |
| Internal server | 192.168.30.10 |

MAIN-RTR has no specific route to `192.168.70.0/27` in Fig. 5.15. Branch destinations from the main site use the default route via `203.0.113.2`. Pings to `192.168.70.11` still succeed (Fig. 5.11, Fig. 6.15). The branch WAN pair is the implemented pair, which is swapped relative to the original written plan (T4). Later NAT and VPN configuration uses these implemented addresses.

`198.51.100.10` is a simulated server on the ISP LAN inside Packet Tracer. Successful pings to it are not evidence of access to the public Internet.

## 3. Requirement-by-requirement evidence review

Scalable addressing is verified by the masks in Fig. 3.1 and the connected routes in Fig. 5.15. Departmental VLANs and access ports are configured in Fig. 2.1 and Fig. 2.2 and operationally confirmed in Fig. 3.3. Branch VLAN 70 is Fig. 2.7 and Fig. 2.9.

Inter-VLAN routing is verified by Fig. 3.1, Fig. 3.3, and Fig. 5.15 together. Fig. 3.1 directly shows:

- Gi0/0.10, dot1Q 10, 192.168.10.1/26
- Gi0/0.20, dot1Q 20, 192.168.20.1/26
- Gi0/0.30, dot1Q 30, 192.168.30.1/28
- Gi0/0.40, dot1Q 40, 192.168.40.1/28
- Gi0/0.50, dot1Q 50, 192.168.50.1/26
- Gi0/0.60, dot1Q 60, 192.168.60.1/26

The parent Gi0/0 has no IP address. Fig. 3.3 shows MAIN-SW Gi0/1 trunking with VLANs 10–60 allowed and forwarding. Fig. 5.15 shows those subinterfaces up/up. This set is complete ROAS configuration and operational evidence.

DHCP configuration is Fig. 3.5 and Fig. 4.4. Endpoint proof is Fig. 4.9, Fig. 4.12, Fig. 4.15, Fig. 7.10, and Fig. 7.7. VLAN 30 and VLAN 40 have no DHCP pool on the running-config page. INT-SRV1 is static. GUEST-LT1 at `.12` is valid.

DNS and HTTP are verified for `www.finance.local` and, from CS-PC1, also for `intranet.finance.local`. Both HTTP captures return the default Packet Tracer page. `portal.finance.local` is not configured.

Staff and guest wireless addressing are verified. Guest AP configuration was not captured. Simulated Internet ICMP is verified from CS-PC1, BRANCH-PC1, STAFF-LT1, and GUEST-LT1. NAT/PAT and the inter-site exemption are verified. ACL results for CS, FO, staff, and guest match the intended permit and deny outcomes. SSH from the management PC succeeds to both routers, and SSH from CS-PC1 is refused. Two-site host pings succeed, and the branch-to-server IPsec selector has non-zero encryption counters.

## 4. Security-control verification

The denials below are ACL results. Each internal denial is an unreachable message from the source gateway: `192.168.10.1`, `192.168.20.1`, `192.168.50.1`, or `192.168.60.1`. That is different from a silent timeout or an unreachable ISP.

| Source | Management host 192.168.40.10 | Internal server 192.168.30.10 | 198.51.100.10 | Evidence |
|---|---|---|---|---|
| CS-PC1 | BLOCKED | ALLOWED | ALLOWED | Fig. 8.29 |
| FO-PC1 | BLOCKED | ALLOWED | ALLOWED | Fig. 8.30 |
| STAFF-LT1 | BLOCKED | ALLOWED | ALLOWED | Fig. 8.32 |
| GUEST-LT1 | BLOCKED | BLOCKED | ALLOWED | Fig. 8.28 |

Guest denial is also evidenced for `192.168.10.11` in the earlier test (Fig. 8.5). The guest ACL denies `192.168.0.0/16`. The screenshots do not include guest pings to VLAN 20, VLAN 50, or VLAN 70. Before the ACL, the guest could reach the server, `192.168.40.10`, `192.168.10.11`, and the simulated host (Fig. 8.1), so the later denial is a change caused by the filter.

`CS-FILTER` and `FO-FILTER` deny only the management subnet. They still allow the server, the other department, and the simulated host. `STAFF-WIFI-FILTER` permits the server subnet first, then denies other internal destinations. Fig. 8.26 and Fig. 8.27 show no hit counts on the staff ACL; those captures predate Fig. 8.32. The staff result rests on the pings, not on a counter. Guest counters are deny 12 and permit 8 (Fig. 8.6).

No ACL is applied to Gi0/0.40. Management protection is on the source subinterfaces and on the VTY lines. That matches the tests that were run.

SSH version is 2.0 (Fig. 8.19). The local account is `netadmin`, privilege 15, stored as a type-5 secret. Fig. 3.8 shows `line vty 0 4` with `access-class SSH-MGMT in`, `login local`, and `transport input ssh`. `SSH-MGMT` permits `192.168.40.0 0.0.0.15`. MGMT-PC1 reaches `MAIN-RTR#` and the permit counter is 6 (Fig. 8.31). The same PC reaches `BRANCH-RTR#` (Fig. 8.25). CS-PC1 is refused when it attempts SSH to `192.168.10.1` (Fig. 8.22). No Telnet session is shown, and the VTY transport line permits SSH only. The screenshots do not include a Telnet attempt.

## 5. VPN verification

ISAKMP policy 10 matches on both routers: AES, SHA, pre-shared authentication, Diffie-Hellman group 2, lifetime 86400 (Fig. 9.7, Fig. 9.10). Each router has a pre-shared key toward the implemented peer, MAIN toward `203.0.113.6` and BRANCH toward `203.0.113.1` (Fig. 9.6, Fig. 9.9). MAIN creates transform set `FINANCE-SET` as `esp-aes esp-sha-hmac` (Fig. 9.12). The branch create command was not captured. Both crypto maps name `FINANCE-SET` and are applied to Gi0/1 (Fig. 9.16, Fig. 9.18).

`VPN-TRAFFIC` covers `192.168.10.0/26`, `192.168.20.0/26`, `192.168.30.0/28`, `192.168.40.0/28`, and `192.168.50.0/26` with `192.168.70.0/27` (Fig. 9.13, Fig. 9.14). The guest subnet is not in the ACL.

IKE is `QM_IDLE` and `ACTIVE` on both sides (Fig. 9.19, Fig. 9.24).

The later BRANCH `show crypto ipsec sa` pages show these selectors, all ESP ACTIVE, `esp-aes esp-sha-hmac`, tunnel:

| Remote selector | Encaps / encrypt | Decaps / decrypt | Traffic evidenced |
|---|---|---|---|
| 192.168.10.0/26 | 1 / 1 | 167 / 167 | Yes, both directions |
| 192.168.20.0/26 | 0 / 0 | 0 / 0 | No. The SA is up only |
| 192.168.30.0/28 | 58 / 58 | 0 / 0 | Yes, branch-to-server direction |
| 192.168.40.0/28 | 168 / 168 | 0 / 0 | Yes, branch-to-management direction |
| 192.168.50.0/26 | 0 / 0 | 0 / 0 | No. The SA is up only |

The server-VLAN local identity is `192.168.70.0/255.255.255.224` and the remote identity is `192.168.30.0/255.255.255.240`. Those masks are the branch /27 and the server /28. The 58 encrypted packets are direct evidence that traffic matching that selector was processed by IPsec. Correlated user tests are the BRANCH-PC1 ping to `192.168.30.10`, the DNS resolution of `www.finance.local`, and the HTTP load of that name. MAIN's earlier pages show VLAN 30 with zero counters and do not include a VLAN 50 page. Those earlier MAIN counters are a different snapshot, not a contradiction of the later branch count of 58.

Fig. 9.25 and Fig. 9.26 remain earlier VLAN 10 snapshots, with decaps 107 and then 144.

## 6. Wireless verification

Association evidence and ACL evidence are separate.

Staff association: SSID `FINANCE-STAFF`, WPA2-PSK, AES, channel 6 (Fig. 7.1). The client scan shows that SSID and WPA2-PSK (Fig. 7.2). Wireless0 then receives `192.168.50.11/26` (Fig. 7.10). That places the client on VLAN 50. The staff ACL result is Fig. 8.32, which is a Layer-3 test after the client already has an address.

Guest association: the client scan shows SSID `FINANCE-GUEST` as well as the staff SSID (Fig. 7.6). The guest AP Config tab was not supplied, so WPA2 on the guest SSID is not taken from an AP configuration screen. The client receives `192.168.60.12/26` (Fig. 7.7), which places it on VLAN 60. Guest isolation is the Layer-3 result in Fig. 8.28, not the wireless scan.

The logical topology does not draw a cable from the laptops to the access points. Addressing and the scans are the association evidence.

## 7. Service verification

INT-SRV1 is `192.168.30.10/28` (Fig. 4.1). DNS is on, with both configured names aimed at that address (Fig. 4.25). CS-PC1 resolves both names and loads `http://www.finance.local` (Fig. 4.26, Fig. 4.27). BRANCH-PC1 resolves `www.finance.local`, pings the address, and loads the same URL (Fig. 4.28, Fig. 4.29, Fig. 4.30). The page is the default Packet Tracer welcome page.

EXT-WEB is `198.51.100.10`, HTTP is on, and the index text is “External Financial Service” (Fig. 6.1, Fig. 6.2). Clients reach it by ICMP. No client browser capture of the external page is filed.

Staff Wi-Fi reaches the server by address (Fig. 8.32). No staff name-resolution or staff HTTP capture is filed.

## 8. Troubleshooting evidence quality

Seven incidents are retained. T1, T3, and the disappearance of the ISP static routes in Fig. 5.13 do not have an evidenced root cause. T2, T4, T5, T6, and T7 do.

| Incident | Quality |
|---|---|
| T1 trunk operationally down | Symptom and final trunking state are evidenced. The recovery action is not |
| T2 VLAN 40 missing from the allowed list | Command, correction, and retest are evidenced |
| T3 Gi0/0.50 missing from one brief | Before and after briefs are evidenced. The creation command is not |
| T4 branch WAN addresses swapped versus the written plan | Both addresses and working pings are evidenced. The implemented pair was accepted |
| T5 NAT inside on physical Gi0/0 | Zero translations, then translations after inside moved to the subinterfaces |
| T6 inter-site traffic translated by ACL 1 | Translation, replacement NAT ACLs, deny counter, and a translation table that omits the branch destination |
| T7 securityk9 inactive until reload | Next-reboot statement, then Evaluation licence current on both routers. A save before the reload is not shown |

Staff connectivity, guest connectivity, SSH restriction, and VPN establishment were verification tests. They are not additional faults. No `169.254` capture exists.

## 9. Evidence weaknesses and limitations

- The router DHCP binding table shows zero leases after clients had already received addresses. Endpoint `ipconfig` is the lease evidence.
- Fig. 4.23 reports 4 excluded addresses per pool, while the running-config excludes `.1` through `.10`.
- Fig. 5.10, Fig. 5.13, and Fig. 5.14 disagree about whether the ISP private static routes were installed. Fig. 5.14 restores them. A full routing table was not recaptured after that restoration. Later host pings still succeed.
- MAIN has no specific `192.168.70.0/27` route in Fig. 5.15.
- The branch /30 endpoints differ from the original written plan and match the implemented plan.
- IPsec counters differ across capture times. The final branch server-VLAN count to use is 58, not an earlier target of 39.
- VLAN 20 and VLAN 50 branch selectors have zero counters. MAIN's `show crypto ipsec sa` pages do not show a VLAN 50 proxy.
- The branch transform-set create command was not captured.
- The running-config crops leave a gap between `no ipv6 cef` in Fig. 3.5 and the username line in Fig. 3.6.
- Numbered ACL 1 remains in the configuration after NAT was moved to `NAT-MAIN`.
- MGMT-PC1 has no `ipconfig`. Its address is the NAT inside local `192.168.40.10`.
- CS SSH was aimed at `192.168.10.1`, not at `192.168.40.1`.
- No client browser test of EXT-WEB is filed.
- No staff DNS or staff HTTP test is filed.
- Guest WPA2 is not shown on an AP configuration screen.
- The HTTP page is the Packet Tracer default, not a custom portal, and `portal.finance.local` was not configured.
- securityk9 is an Evaluation licence. The pre-shared key is visible in clear text in the crypto configuration captures.
- Fig. 8.26 still shows no hit counts on `STAFF-WIFI-FILTER`.

## 10. Report-readiness assessment

The evidence set is sufficient to draft the university report. The body should use the 27 main-report figures. The troubleshooting section should use T2, T5, and T6 as the incidents with a demonstrated cause and a demonstrated correction, and it should keep T1 and T3 explicitly unresolved. The report must describe simulated Internet access, the default HTTP page, guest address `.12`, and IPsec counters of 58. It must not treat zero-counter selectors as traversed traffic, and it must not treat the empty DHCP binding table as the client lease record.

Phase 11 drafting can begin. This audit does not assign a mark.

IMPLEMENTATION STATUS: Implemented in Cisco Packet Tracer and frozen. The filed evidence supports the architecture, services, segmentation, management access, and site-to-site IPsec behaviour described above.

REQUIRED EVIDENCE GAPS: NONE

OPTIONAL EVIDENCE NOT CAPTURED: Custom internal web page; the example name portal.finance.local; GUEST-AP Config tab; MGMT-PC1 ipconfig; MAIN show crypto ipsec sa VLAN 50 proxy; BRANCH transform-set create command; guest pings to VLAN 20, VLAN 50, or VLAN 70; a DHCP binding table that lists the current leases.

EVIDENCE INCONSISTENCIES: DHCP pool output reports 0 leases and 4 excluded addresses while running-config excludes .1–.10 and endpoint ipconfig shows leases. ISP private static routes are present in Fig. 5.10, absent in Fig. 5.13, and configured again in Fig. 5.14. Branch WAN addresses are swapped relative to the original written plan and are consistent with every later implemented capture. MAIN Fig. 5.15 has no specific 192.168.70.0/27 route. IPsec counters differ between earlier MAIN pages and later BRANCH pages because they are different captures; the branch server-VLAN figure to cite is 58. Gi0/1 is down/down in Fig. 4.19 and trunking in the later Fig. 3.3.

REPORT READINESS: Ready for Phase 11 drafting, using the 27 main-report figures and the limitations in section 9. No university mark is assigned.
