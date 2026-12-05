# Phase 11A academic and compliance review

Reviewed file: PHASE11_REPORT_DRAFT.md.
Corrected file, where the frozen evidence supports a change: PHASE11_REPORT_REVISED.md.
No Packet Tracer file, screenshot, evidence register, test result, figure number, or measured counter was changed.
No DOCX was created. The existing FinanceOrg_Network_Report_2416509.docx is the earlier draft and is not this revision.

## 1. Executive review

The project folder contains the assignment specification used from the start of the work. It requires a 1,500-word report, plus or minus 10 percent, excluding references, figures, tables and code snippets, and it lists 25 topics. It also requires authorised and unauthorised evidence, at least one genuine troubleshooting incident, and sources that are not invented. It says the report should critically evaluate design decisions rather than only describe Packet Tracer configuration.

No separate university marking rubric, and no Pass, Merit or Distinction descriptors, are in the project. This review therefore does not award a grade. The 25 required topics, plus three cross-cutting conditions from the same specification, are the criteria. Topics 15 to 25, and the instruction to explain why a control was chosen, are treated as the distinction-associated material because that is where the specification asks for evaluation rather than description.

The draft is technically careful. VLAN addresses, the router-on-a-stick subinterfaces, the trunk, DHCP, DNS, HTTP, NAT, the WAN pair, and the IPsec counters match the frozen evidence. The 58-packet claim does not attribute those packets to the browser. VLAN 20 and VLAN 50 zero counters are not treated as successful traffic tests. The test result is stated as 48 PASS, 0 FAIL, and 1 NOT EVIDENCED.

The draft is weaker where a distinction marker would look for explanation. Security controls are evidenced, but several are described more than justified. Accessibility is one sentence. SD-WAN is one sentence. The critical evaluation lists limits without separating limits of the design from limits of the evidence. Two local wording problems can be misread: Table 2 can be read as if the Customer Support SSH refusal proved the management access class, and the sentence “Pings succeed both ways” does not name the tested hosts. Figure 1.1 is a design drawing whose own labels are not all tested facts.

Those points are corrected in PHASE11_REPORT_REVISED.md from evidence already on file. No new test, address, or counter was added.

## 2. Rubric compliance matrix

Classification applies to the draft. The revision column states whether PHASE11_REPORT_REVISED.md changes that position.

| Criterion | Draft evidence | Support | Draft class | Weakness | Revision |
|---|---|---|---|---|---|
| 1. Organisational context | 40–60 and 10–15 users, separation, sensitivity of client data | Figures 1.1 and 1.2; Rekhter et al.; Scarfone and Hoffman | ADEQUATE | Short. The financial consequence is cited rather than developed | Unchanged. Further expansion would be generic |
| 2. Network design | Two sites, ROAS, swapped branch WAN pair | Table 1; Figures 1.2, 3.1, 3.3 | STRONG | Figure 1.1 labels are not all tested facts | Caption now says the drawing is not a test record |
| 3. Addressing and subnet justification | /26 = 62, /28 = 14, /27 = 30; server prefix fills first; exclusions .1–.10 | Table 1; Figures 3.1 and 5.15 | STRONG | Pool output that reports 4 excluded addresses is not discussed | Left in the audit. The running-config claim is correct |
| 4. VLAN design | Broadcast domain, Fa0/2–Fa0/7, 802.1Q trunk | Figure 3.3; IEEE 2018 | STRONG | Why the broadcast domain matters was thin | Revision states that Customer Support does not share Layer 2 with servers or management |
| 5. Network services | DHCP, DNS, HTTP, static server | Figures 4.25, 4.27, 4.30 | ADEQUATE | Default page and missing portal name are disclosed. External access is ICMP, not a browser | Unchanged, and correctly limited |
| 6. Routing | Static defaults, no specific branch route, ISP route gap | Figure 5.15; Figures 5.10, 5.13, 5.14 | STRONG | “Pings succeed both ways” did not name the hosts | Revision names CS-PC1 to 192.168.70.11 and BRANCH-PC1 to 192.168.30.10 |
| 7. DHCP | Options, static server and switch, endpoint leases, empty binding table | Figures 4.9, 4.12, 4.15, 7.7, 7.10, 4.23, 4.24 | STRONG | Table 3 did not print the status NOT EVIDENCED | Table 3 now does |
| 8. DNS | www and intranet names; portal name absent; both tested resolvers | Figures 4.25, 4.26, 4.28 | STRONG | Staff DNS was not tested, and the draft does not claim it | Unchanged |
| 9. NAT/PAT | Subinterface inside, WAN outside, exemption, translations | Figure 6.17; Figures 6.6 and 6.7 | STRONG | Why private addresses stay off the WAN was implicit | Revision states that reason |
| 10. Wireless | Separate APs and subnets; staff WPA2-PSK; guest .12; guest AP page absent | Figures 7.1 and 7.7 | ADEQUATE | Trust separation was stated more than explained | Revision ties the passphrase to VLAN 50 and the staff filter |
| 11. ACL and access control | Inbound source filters; Gi0/0.40 has none; tested permit and deny | Figures 8.28, 8.29, 8.32; Table 2 | ADEQUATE | Least privilege was one sentence. Denials were correctly not called network failures | Revision explains that the filter acts before routing |
| 12. Secure inter-site communication | IKEv1, ESP, selectors, 58 encrypted packets, zero counters excluded | Figures 9.19, 9.28, 9.29, 9.30 | STRONG | Confidentiality and integrity were cited more than explained | Revision ties AES and SHA-HMAC to concealment and alteration checking, scoped to matching packets |
| 13. Testing evidence | 48 passed, none failed, binding table not a pass; negative tests explained | Table 3; Appendix B | ADEQUATE | The binding row could be misread inside a denial-is-a-pass table | Observed cell now says NOT EVIDENCED |
| 14. Troubleshooting | T2, T5, T6 and T7 with causes; T1 and T3 causes withheld | Troubleshooting log | STRONG | Dense, but it does not invent causes | Slightly tightened. Causes still withheld where absent |
| 15. Network evaluation | Strengths and limits in section 11 | Sections 2–10 | ADEQUATE | Limits were mixed together | Revision separates implementation limits from evidence limits |
| 16. Performance | No throughput test, so no numerical claim | Absence of a throughput capture | ADEQUATE | Honest, and short | Unchanged. A number would be invented |
| 17. Reliability | Single trunk, single ISP, missing ISP routes in one capture | Figures 3.3, 5.13, 5.15 | ADEQUATE | Discussed with the single points of failure | Kept there |
| 18. Security | Controls listed; WPA2 and VPN key limits stated | Sections 6–8 and 11 | NEEDS IMPROVEMENT | Why the controls matter was thinner than the test narrative | Revision connects each control to the risk it reduces, without widening the claim |
| 19. Scalability | Spare user space; server /28 fills first | Table 1; section 2 | ADEQUATE | More sites are not discussed | Server /28 remains the stated binding constraint |
| 20. Single points of failure | ROAS, trunk, ISP, no standby gateway | Sections 3 and 11 | STRONG | None material | Unchanged in substance |
| 21. Privacy and data protection | Data Protection Act 2018; laboratory is not that regime; default page holds no client records | Section 11 | ADEQUATE | Correctly bounded | Unchanged |
| 22. Accessibility | Hostname access was not an accessibility test | One sentence | NEEDS IMPROVEMENT | Did not say what was absent | Revision states that no alternative input, output or assisted path was tested |
| 23. Professional responsibilities | Missing pages, unresolved causes, zero counters, and the 58-packet limit are disclosed | Section 11 | STRONG | None material | Kept, and split into evidence limits |
| 24. Emerging technology | SD-WAN named, not built | Kreutz et al. 2015 | NEEDS IMPROVEMENT | The brief’s branch-connectivity point was only the default route | Revision also ties SD-WAN to the single ISP dependency. Cost and migration are not added, because that would be generic theory |
| 25. Critical evaluation | Honest limits and a proportionate static-routing judgement | Section 11 | ADEQUATE | See criteria 15, 18, 22 and 24 | Revision is the evaluation pass |
| 26. Authorised and unauthorised evidence | Permits and expected denials, including guest before and after the filter | Figures 8.28, 8.29, 8.32; Table 3 | STRONG | Guest was not tested to VLAN 20, VLAN 50 or the branch, and the draft says so | Unchanged |
| 27. Word limit | Draft narrative 1,604; with title and appendix prose, 1,650 | PHASE11_WORD_COUNT.md | STRONG | Inside the band | Revised narrative 1,603; conservative total 1,649 |
| 28. Sources | 13 references, each cited, none cited without an entry | Reference list | ADEQUATE | Four bibliographic points need handbook or spelling confirmation | Veríssimo accent corrected after verification. Other points remain VERIFY |

Draft totals: STRONG 13, ADEQUATE 12, NEEDS IMPROVEMENT 3, MISSING 0. Criteria reviewed: 28.

## 3. Technical accuracy findings

Checked against FINAL_EVIDENCE_AUDIT.md, FINAL_TEST_MATRIX.md, and the traceability matrix. These are findings. They were not silently rewritten in the draft.

1. Table 2, SSH row. The configuration permits 192.168.40.0/28. Figure 8.31 shows management SSH to MAIN-RTR. Figure 8.22 shows SSH from CS-PC1 to 192.168.10.1 refused. The draft prose already says that destination is not the management address. The table placed the refusal in the result cell for the access class, which can be read as proof of that class. That reading is not supported. Corrected in the revision: the result cell says the destination is not 192.168.40.1.

2. “Pings succeed both ways.” The evidenced host tests are CS-PC1 to 192.168.70.11 and BRANCH-PC1 to 192.168.30.10, plus the WAN adjacency pings. The sentence is broader than those pairs. Corrected by naming the two host tests. No new pair was added.

3. Figure 1.1, the FinanceOrg topology drawing. The prose does not adopt the drawing’s labels. The drawing itself shows a guest prefix inside the VPN interest list, guest WPA2-PSK, a branch port that is not the evidenced Fa0/2 and Gi0/1, the name BRANCH_LAN, and a 192.168.10.0/22 aggregate. None of those is the tested record. The evidenced branch VLAN is VLAN 70 BRANCH_STAFF. Guest traffic is not in VPN-TRAFFIC. The guest access-point security page was not captured. The caption in the revision says the drawing is not a test record and states those limits. The image file was not edited.

No inaccurate VLAN ID, mask, gateway, ROAS subinterface, trunk VLAN list, DHCP lease, DNS name, HTTP result, ACL direction, NAT address, WAN address, or IPsec counter was found in the prose. Gi0/0.40 is correctly described as having no access list. Telnet is not claimed as tested. 198.51.100.10 is not described as the public Internet. The running-config exclusion .1 to .10 is correct. The separate pool display that reports 4 excluded addresses remains an audit inconsistency and is not denied or “corrected” into a new number.

## 4. Security-analysis findings

The draft showed that the controls exist and what the tests did. The distinction-associated gap was the reason.

| Control | Draft | What the revision adds, still inside the evidence |
|---|---|---|
| VLANs | Own broadcast domain | Customer Support does not share Layer 2 with the servers or the management PC |
| ACLs | Least privilege, one citation | The inbound filter judges the packet before it is routed |
| Staff and guest wireless | Separate APs and subnets | A guest association is kept off the staff VLAN. The staff passphrase admits a holder to VLAN 50; the filter, not the passphrase, limits that address |
| Management VLAN and SSH class | Access class and successful management SSH | The class limits who may open the session. The CS refusal is not treated as proof of the class |
| SSH | Version 2, local login, SSH-only transport | The session is encrypted |
| NAT/PAT | Translation and the inter-site exemption | Private hosts are not placed on the WAN. The presented addresses are 203.0.113.1 and, from the branch, 203.0.113.6 |
| IPsec | Counters and transform name | AES and SHA-HMAC are described as concealment and alteration checking for a packet that matches a selector. Zero-counter selectors stay excluded |
| WPA2-PSK | Shared secret, not 802.1X | Same limit, now joined to the staff ACL |

The revision does not say NAT is a firewall, does not say WPA2-PSK identifies a user, and does not say every inter-site packet was encrypted.

## 5. Evidence and claim audit

IPsec. The draft and the revision both say the branch association is 192.168.70.0/27 to 192.168.30.0/28, with 58 encapsulated and 58 encrypted packets, esp-aes esp-sha-hmac, and ACTIVE. Both say the non-zero counters show that matching traffic was processed by IPsec, and that they do not show that all 58 packets came from the browser. VLAN 20 and VLAN 50 remain ACTIVE with zero counters and are called not traffic evidence. The VLAN 40 count of 168 stays untied to one session. This part is compliant.

Testing. The narrative says 48 tests passed, none failed, and the binding-table check is not a pass. That matches FINAL_TEST_MATRIX.md. Denial tests are described as the expected control. Guest pings that failed after the filter are not described as network failures. The draft table omitted the words NOT EVIDENCED on that row. The revision adds them. The row is still not counted as a pass.

Limitations in the draft were present but mixed. The revision separates them.

Implementation limits: router-on-a-stick, the single trunk and the single ISP router have no standby; the branch is reached by a default route only; WPA2-PSK does not identify a person; the VPN key is visible; the page has no evidenced login; there is no throughput number; the laboratory does not implement the Data Protection Act 2018 regime; hostname access was not an accessibility test; SD-WAN was not built.

Evidence and documentation limits: empty DHCP binding table, with leases taken from endpoint configuration; guest address 192.168.60.12, stated in section 4; default Packet Tracer page; portal.finance.local not configured; no client browser session to 198.51.100.10; guest access-point page not captured; management-PC address screen not captured; ISP private routes missing in one capture; no evidenced cause for the trunk recovery or for creation of Gi0/0.50; zero-counter selectors; the 58 packets are not a browser count.

The pool display that reports 4 excluded addresses, against a running-config exclusion of .1 to .10, is still only in the audit. It was not added to the narrative, because the word budget is tight and the running-config statement is already accurate. It remains an optional disclosure.

## 6. Figure audit

Seventeen figures are embedded in the body. The specification’s earlier “16” became 17 when Figure 1.1 was added. None was removed or renumbered.

| Figure | Role | Narrative reference | Caption | Decision |
|---|---|---|---|---|
| 1.1 | Design drawing | Section 1 | Corrected so the drawing is not a test record | Retain. It orients the reader. It does not replace Figure 1.2 |
| 1.2 | Saved logical topology | Section 1 | Meaningful | Retain. Stronger as artefact evidence than Figure 1.1 |
| 3.3 | Trunk and VLAN membership | Section 3 | Meaningful | Retain |
| 3.1 | ROAS subinterfaces | Section 3 | Meaningful | Retain. Does not duplicate Figure 3.3 or Figure 5.15 |
| 5.15 | Interfaces and default route | Sections 3 and 5 | Meaningful, including the missing branch route | Retain |
| 4.25 | DNS records | Section 4 | Meaningful | Retain |
| 4.27 | Customer Support HTTP | Section 4 | States the default page | Retain. Different source from Figure 4.30 |
| 4.30 | Branch HTTP | Section 4 | States the same default page from the branch | Retain |
| 6.17 | PAT and exemption | Section 5 | Meaningful | Retain |
| 7.1 | Staff WPA2-PSK | Section 6 | Meaningful | Retain |
| 8.29 | Customer Support ACL | Section 7 | Meaningful | Retain |
| 8.32 | Staff ACL | Section 7 | Meaningful | Retain |
| 8.28 | Guest ACL | Section 7 | Meaningful | Retain. The three ACL figures are different sources |
| 8.31 | Management SSH | Section 7 | Meaningful | Retain |
| 9.19 | IKE ACTIVE | Section 8 | Meaningful | Retain. Phase 1, not the packet counters |
| 9.28 | 58 and the VLAN 20 zero | Section 8 | Meaningful | Retain |
| 9.29 | ESP, tunnel, ACTIVE | Section 8 | Meaningful | Retain. Not the same crop as Figure 9.28 |

Appendix A still cites Figures 7.7, 8.22, 8.30 and 9.30 without embedding them in the markdown. They support guest addressing, the SSH refusal, the Financial Operations test, and the VLAN 50 zero counters. They stay in the appendix. No further body figure is needed.

## 7. Table audit

Table 1. All prefixes and gateways match the frozen architecture, including 198.51.100.10/24 with gateway 198.51.100.1, and the implemented branch pair 203.0.113.5 and 203.0.113.6. The table carries the plan so the narrative can discuss capacity and the WAN reversal. Retained unchanged.

Table 2. The four filter rows match the tests. The VPN row correctly says the server selector shows 58 encrypted packets and does not mention the browser. The SSH row was the weak cell and is corrected. The table is excluded from the word count and avoids repeating every ACE in prose.

Table 3. Flows match the matrix. Denial is labelled a pass where denial was expected. The binding row now says NOT EVIDENCED, so it is not absorbed into that rule. Figure 5.11 is cited for the four Customer Support successes and is not embedded, which is appropriate.

## 8. Reference audit

Every in-text citation has an entry. Every entry is cited. Author and year match. Article titles are in sentence case and quotation marks. RFC and standard titles are in title case. IEEE is a corporate author. The Data Protection Act is cited as a statute. Kent 2005 and Kent and Seo 2005 are distinguished.

| Item | Result |
|---|---|
| IEEE Std 802.1Q-2018, Bridges and Bridged Networks, year 2018 | Verified against the IEEE listing for 802.1Q-2018, published 2018. New York is consistent with the IEEE place of publication. A later edition exists. Citing the 2018 edition named in the entry is not an error |
| Kreutz et al. 2015, Proceedings of the IEEE, 103(1), pp. 14–76 | Verified against the IEEE record and the author manuscript. Page range and journal details match |
| Veríssimo | The IEEE and arXiv forms use Veríssimo, Paulo Esteves Veríssimo. The draft spelled Verissimo without the accent. The revised reference uses Veríssimo. The DOI was not added |
| RFC place “Fremont, CA: Internet Engineering Task Force” | VERIFY against the module handbook. The RFC numbers and titles were not re-fetched one by one. The place line is a house style, not a tested network fact |
| Ylonen | VERIFY. The entry omits the ö in Ylönen. It was not changed, because this review did not open a bibliographic source for that name |
| Data Protection Act 2018, c. 12, London: The Stationery Office | VERIFY for the publisher line. The Act and chapter are the statute cited in the text |
| Remaining RFC, NIST and HTTP entries | Author–year pairing is consistent. Full publisher lines were not re-fetched in this review and stay VERIFY for handbook formatting only |

No DOI, URL, page or date was invented.

## 9. Word-count audit

Method: the same token count as PHASE11_WORD_COUNT.md. Figure and table blocks marked NOCOUNT are excluded. References are excluded. An address containing a slash counts as more than one token. Headings are included. Appendix prose is included in the conservative total because the brief does not exclude it.

| Part | Draft | Revised |
|---|---:|---:|
| Title | 14 | 14 |
| Narrative, including the twelve section headings | 1,604 | 1,603 |
| Title plus narrative | 1,618 | 1,617 |
| Appendix prose | 32 | 32 |
| Title plus narrative plus appendix prose | 1,650 | 1,649 |
| Reference list | 257 | 258 |

The revised narrative is inside 1,350–1,650 and at the top of the requested 1,500–1,600 band, three tokens over 1,600 because a slash-split address counts high. The conservative total, 1,649, is inside the band. Captions and the three tables remain excluded. No technical limit listed in section 5 of this review was removed in order to make the count.

## 10. Required corrections

All of the following are in PHASE11_REPORT_REVISED.md.

1. Figure 1.1 caption states that the drawing is not a test record, that guest traffic is outside the tested VPN selectors, that the guest access-point security page was not captured, and that the branch VLAN on the switch is VLAN 70 BRANCH_STAFF.
2. The inter-site ping sentence names CS-PC1 to 192.168.70.11 and BRANCH-PC1 to 192.168.30.10.
3. Table 2 no longer presents the SSH refusal to 192.168.10.1 as proof of the access class.
4. Table 3 marks the binding-table row NOT EVIDENCED and not a pass.
5. VLAN, ACL, wireless, SSH, NAT and IPsec sentences state the limited reason for each control.
6. Section 11 separates implementation limits from evidence limits, states what accessibility was not tested, and ties SD-WAN to the single default route and the single ISP dependency.
7. The Kreutz reference uses the verified spelling Veríssimo.

## 11. Optional improvements

1. One sentence on the pool display that reports 4 excluded addresses while the running-config excludes .1 to .10. This needs a compensating cut of about twenty words.
2. A short restatement, in section 11, that guest 192.168.60.12 is an endpoint lease. It is already in section 4. The evaluation discusses the empty binding table instead.
3. Handbook confirmation of the RFC place line and of Ylönen.
4. Do not add the Kreutz DOI unless the handbook requires DOIs.
5. Do not embed more body figures. Figures 4.27 and 4.30, and Figures 9.28 and 9.29, earn their places because the sources or the counter fields differ.

## 12. Final readiness assessment

The revised report is ready for final DOCX production when that is requested. It should be built from PHASE11_REPORT_REVISED.md, not from the existing DOCX.

Remaining items that are not writing defects: there is still no client browser capture of 198.51.100.10; the guest access-point page and the management-PC address screen remain uncaptured; T1 and T3 still have no evidenced cause. Those are disclosed. They cannot be repaired without new evidence, which this phase does not allow.

Reference-style items marked VERIFY should be checked against the module handbook before submission. They are not a reason to withhold the DOCX. No grade is awarded.
