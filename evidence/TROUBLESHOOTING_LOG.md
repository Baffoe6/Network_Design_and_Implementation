# Troubleshooting log

Genuine issues only. Each incident below is supported by a filed screenshot or by an existing project note that itself cites a filed screenshot. No root cause is stated unless the evidence establishes it.

Staff Wi-Fi, guest Wi-Fi, and SSH were tested as security controls. Those tests are in the evidence register. They are not logged here as faults. No screenshot shows a `169.254` address.

## T1 — MAIN-SW trunk operationally down

| Field | Record |
|---|---|
| Problem | The router-facing trunk was not operational while it was administratively a trunk |
| Observed symptom | `show interfaces gigabitethernet0/1 switchport` shows Administrative Mode `trunk` and Operational Mode `down` (Fig. 2.4, Fig. 2.6). `show ip interface brief` shows Gi0/1 down/down (Fig. 4.19) |
| Investigation | Compared the switchport output before and after the allowed-VLAN change. Later compared it with `show interfaces trunk` |
| Root cause | Not established. No screenshot shows the change that brought the link up |
| Corrective action | Not documented in a screenshot |
| Verification | Fig. 3.3: Gi0/1 status trunking, 802.1Q, native VLAN 1, VLANs 10, 20, 30, 40, 50, and 60 allowed, active, and forwarding. This is not a repeat of the switchport Operational Mode field |
| Evidence | Fig. 2.4, Fig. 2.6, Fig. 4.19, Fig. 3.3 |
| Outcome | Latest evidenced state is trunking. The earlier down state remains unexplained |

## T2 — VLAN 40 omitted from the trunk allowed list

| Field | Record |
|---|---|
| Problem | MANAGEMENT was missing from the trunk allowed list |
| Observed symptom | Allowed and pruning VLANs were `10,20,30,50,60` (Fig. 2.4) |
| Investigation | Compared `show interfaces gi0/1 switchport` with the six-VLAN plan |
| Root cause | `switchport trunk allowed vlan` was applied without VLAN 40 |
| Corrective action | `switchport trunk allowed vlan 10,20,30,40,50,60` (Fig. 2.5) |
| Verification | Fig. 2.6 shows `10,20,30,40,50,60` in the allowed list. Operational Mode was still `down` at that time. Fig. 3.3 later shows the same list while the port is trunking |
| Evidence | Fig. 2.4, Fig. 2.5, Fig. 2.6, Fig. 3.3 |
| Outcome | The VLAN list was corrected. The operational-down condition is T1, not this incident |

## T3 — VLAN 50 subinterface missing, then present

| Field | Record |
|---|---|
| Problem | The staff-Wi-Fi gateway subinterface was absent from an early interface brief |
| Observed symptom | Fig. 3.2a lists Gi0/0.10, .20, .30, .40, and .60, and does not list Gi0/0.50. Gi0/1 is down in that capture |
| Investigation | Compared that brief with the next `show ip interface brief` |
| Root cause | Not established beyond the subinterface being absent from that capture. The command that created it was not screenshotted |
| Corrective action | Not documented as CLI. The later configuration contains Gi0/0.50 |
| Verification | Fig. 3.2 shows Gi0/0.50 `192.168.50.1` up/up. Fig. 3.1 shows `encapsulation dot1Q 50` and `192.168.50.1 255.255.255.192`. STAFF-LT1 received `192.168.50.11` (Fig. 7.3, Fig. 7.10) |
| Evidence | Fig. 3.2a, Fig. 3.2, Fig. 3.1, Fig. 7.10 |
| Outcome | Corrected in later captures. Both briefs are retained |

## T4 — Branch WAN addresses differ from the original written plan

| Field | Record |
|---|---|
| Problem | The branch /30 endpoints were configured opposite to the original plan |
| Observed symptom | BRANCH-RTR Gi0/1 is `203.0.113.6`. ISP-RTR Gi0/1 is `203.0.113.5` (Fig. 5.4, Fig. 5.7) |
| Investigation | `show ip interface brief` on both routers, then pings across the link |
| Root cause | The addresses were assigned opposite to the written plan. The link itself came up |
| Corrective action | None on the addresses. Later NAT, VPN, and static routes use `203.0.113.6` as BRANCH-RTR and `203.0.113.5` as ISP-RTR |
| Verification | Fig. 5.5 and Fig. 5.6: pings 5/5 in both directions |
| Evidence | Fig. 5.4, Fig. 5.5, Fig. 5.6, Fig. 5.7 |
| Outcome | Accepted as the implemented addressing. Not a failed link |

## T5 — NAT inside applied to the physical ROAS interface

| Field | Record |
|---|---|
| Problem | Main-site PAT created no translations |
| Observed symptom | `show ip nat statistics` lists inside interface GigabitEthernet0/0, 0 translations. A later capture shows 4 misses and still 0 translations (Fig. 6.3, Fig. 6.5). Fig. 6.3 also shows ACL 1 without VLAN 40 |
| Investigation | Compared NAT statistics with the ROAS design. User traffic arrives on subinterfaces |
| Root cause | `ip nat inside` on the physical parent does not match traffic that arrives on the subinterfaces |
| Corrective action | The configuration commands were not captured. Fig. 6.7 shows inside interfaces Gi0/0.10 through Gi0/0.60 |
| Verification | Fig. 6.7: `192.168.10.11` translated to `203.0.113.1` for `198.51.100.10`. Fig. 3.1 shows `ip nat inside` on each subinterface and `ip nat outside` on Gi0/1 |
| Evidence | Fig. 6.3, Fig. 6.5, Fig. 6.7, Fig. 3.1 |
| Outcome | Corrected. The fault captures and the later translation are both retained |

## T6 — Inter-site traffic matched the original PAT ACL

| Field | Record |
|---|---|
| Problem | Traffic between the private sites was translated |
| Observed symptom | Fig. 6.9 shows `192.168.70.11` translated to `203.0.113.6` with outside local `203.0.113.1`. ACL 1 permit `192.168.70.0 0.0.0.31` has 112 matches. Fig. 6.8 shows MAIN still using `ip nat inside source list 1` |
| Investigation | ACL 1 permits whole inside subnets with no destination exception |
| Root cause | A standard permit of the inside subnet matches packets toward the other site as well as packets toward the simulated Internet, so overload translated both |
| Corrective action | List 1 was removed from the NAT statements. `NAT-MAIN` denies each main subnet to `192.168.70.0 0.0.0.31` before permitting those subnets to any (Fig. 6.10). `NAT-BRANCH` denies `192.168.70.0/27` to `192.168.0.0/16` before permitting any (Fig. 6.11) |
| Verification | After the tables were cleared, MGMT-PC1 ping `192.168.70.11` succeeded (Fig. 6.15). The VLAN 40-to-branch deny ACE shows 4 matches (Fig. 6.16). The translation table contains the external session from `192.168.40.10` and no entry for `192.168.70.11` (Fig. 6.17) |
| Evidence | Fig. 6.8, Fig. 6.9, Fig. 6.10, Fig. 6.11, Fig. 6.15, Fig. 6.16, Fig. 6.17 |
| Outcome | Corrected for the tested management-to-branch flow |

## T7 — securityk9 not active until reload

| Field | Record |
|---|---|
| Problem | The security technology package was accepted but was not yet the running package |
| Observed symptom | Fig. 9.1: `license boot module c2900 technology-package securityk9` accepted, and the next reboot security level is securityk9 |
| Investigation | Both routers were reloaded. `show version` was captured immediately afterwards |
| Root cause | The boot statement takes effect at the next reload. That is what Fig. 9.1 states |
| Corrective action | Reload of MAIN-RTR and BRANCH-RTR. Fig. 9.1–9.4 do not show whether the running configuration was saved before the reload |
| Verification | Fig. 9.2: MAIN uptime 1 minute 13 seconds, securityk9 Evaluation is the current package and the next-reboot package. Fig. 9.4: BRANCH uptime 33 seconds, same license state. Later `show ip interface brief` reports Method NVRAM (Fig. 8.21, Fig. 5.15), so the addressing in those later captures was loaded from startup configuration |
| Evidence | Fig. 9.1, Fig. 9.2, Fig. 9.4, Fig. 5.15 |
| Outcome | securityk9 is running as an Evaluation licence. The pre-reload save was not captured |

## Observed state that is not a separate incident

- Fig. 5.13 shows the ISP routing table without the private static routes. Fig. 5.10 shows them present, and Fig. 5.14 shows them configured again. No screenshot identifies why they were absent in Fig. 5.13, so no root cause is assigned.
- Fig. 4.23 reports 0 leased addresses and 4 excluded addresses per pool. Fig. 4.24 excludes `.1` through `.10` and shows an empty binding table. Client `ipconfig` captures show addresses. The binding display is not treated as a DHCP failure, and it is not treated as proof of active leases.
- Fig. 9.27–9.31 show the branch server-VLAN proxy with encaps/encrypt 58. An earlier note that looked for encaps 39 is superseded. Those pages are verification, not a fault.
