title: Phase 11: Inter-AS MPLS VPN Option C (BGP-LU RFC 3107 & Transatlantic RR-to-RR MP-eBGP)
track: CCIE-SP, WORKBOOK
level: Cumulative Backbone • Phase 11
summary: Step-by-step architecture, Cisco IOS configuration, and live CLI verification proofs for Phase 11: Inter-AS MPLS VPN Option C (BGP-LU RFC 3107 & Transatlantic RR-to-RR MP-eBGP).
topology: /static/img/series/series-02/phase-11-topology.png
---

## 00 | CORE TECHNOLOGY PRIMER: INTER-AS MPLS VPN OPTION C & BGP-LU (RFC 3107)
1. **What Is It? (Real-World Analogy & Plain-English Mechanics):**
   In Option B, customs officers (`ASBR` border routers) had to track every single customer shipment label across the border. **Inter-AS Option C** separates the transport highway from the customer cargo completely: the border routers (`NXL-CA-ASBR1/2` and `NXL-CB-ASBR1/2`) exchange *only* the loopback IP addresses of remote PE and Route Reflector routers along with MPLS transport labels using **BGP Labeled Unicast (`BGP-LU`, RFC 3107 `send-label`)**. Once end-to-end MPLS label-switched paths connect Toronto and Frankfurt loopbacks, the two Route Reflectors (`NXL-CA-P1` and `NXL-CB-P1`) form a **direct multi-hop MP-eBGP VPNv4 session** across the ocean with **`next-hop-unchanged`**, leaving ASBRs with **zero** customer VPNv4 routes.
2. **Why Is It Used in Production Service Provider Networks?**
   Option C is the gold standard for hyperscale cloud providers and Tier-1 global carriers because border routers scale effortlessly without holding millions of customer VPN prefixes in BGP memory.
3. **Why & How Did We Use It Here in Neoterix Labs (Phase 11)?**
   We enabled `BGP-LU` (`send-label`) across all PE, RR, and ASBR routers in both carriers, deactivated default IPv4 unicast peering between `NXL-CA-P1` and `NXL-CB-P1` so loopback reachability strictly uses labeled BGP-LU paths, and established direct transatlantic VPNv4 peering with `next-hop-unchanged`.

## 01 | THE STORY & CORE CONCEPTS IN PLAIN ENGLISH
- **Zero Customer State on Border Routers:** When `NXL-CE1` (`172.16.1.1`) in Toronto pings `NXL-CE3` (`172.16.3.1`) in Frankfurt, `CA-PE1` pushes the remote `CB-PE1` VPN label (`Label 29`) at the bottom of the stack and an outer BGP-LU/LDP transport label on top (`Labels 27/29`). As the packet crosses the Atlantic (`CA-ASBR1` -> `CB-ASBR1`), the border routers swap only the outer transport label (`30` -> `21`) while preserving inner `Label 29` untouched until `CB-PE1` pops the transport label and delivers the packet directly into `VRF-CLOUD`.



## 02 | CISCO IOS PRODUCTION CONFIGURATION (NXL-CA-P1 & NXL-CA-ASBR1 & NXL-CB-P1)
### Device Configuration: `NXL-CA-P1`
```ios
! === NXL-CA-P1 — Phase-Specific Verified Cisco IOS Configuration ===
NXL-CA-P1(config-router)# router bgp 65101
NXL-CA-P1(config-router)# bgp router-id 10.100.0.11
NXL-CA-P1(config-router)# bgp log-neighbor-changes
NXL-CA-P1(config-router)# bgp confederation identifier 100
NXL-CA-P1(config-router)# bgp confederation peers 65102
NXL-CA-P1(config-router)# no bgp default route-target filter
NXL-CA-P1(config-router)# neighbor 10.100.0.1 remote-as 65101
NXL-CA-P1(config-router)# neighbor 10.100.0.1 update-source Loopback0
NXL-CA-P1(config-router)# neighbor 10.100.0.2 remote-as 65101
NXL-CA-P1(config-router)# neighbor 10.100.0.2 update-source Loopback0
NXL-CA-P1(config-router)# neighbor 10.100.0.12 remote-as 65102
NXL-CA-P1(config-router)# neighbor 10.100.0.12 ebgp-multihop 2
NXL-CA-P1(config-router)# neighbor 10.100.0.12 update-source Loopback0
NXL-CA-P1(config-router)# neighbor 10.200.0.11 remote-as 200
NXL-CA-P1(config-router)# neighbor 10.200.0.11 ebgp-multihop 10
NXL-CA-P1(config-router)# neighbor 10.200.0.11 update-source Loopback0
!
NXL-CA-P1(config-router-af)# address-family ipv4
NXL-CA-P1(config-router-af)# redistribute static route-map RM-TRIGGER-RTBH
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 route-reflector-client
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 next-hop-self
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 send-label
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 route-reflector-client
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 next-hop-self
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 send-label
NXL-CA-P1(config-router-af)# neighbor 10.100.0.12 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.12 send-community both
NXL-CA-P1(config-router-af)# neighbor 10.100.0.12 send-label
NXL-CA-P1(config-router-af)# no neighbor 10.200.0.11 activate
NXL-CA-P1(config-router-af)# maximum-paths ibgp 2
NXL-CA-P1(config-router-af)# exit-address-family
!
NXL-CA-P1(config-router-af)# address-family vpnv4
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 send-community extended
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 route-reflector-client
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 send-community extended
NXL-CA-P1(config-router-af)# neighbor 10.100.0.2 route-reflector-client
NXL-CA-P1(config-router-af)# neighbor 10.100.0.12 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.12 send-community extended
NXL-CA-P1(config-router-af)# neighbor 10.200.0.11 activate
NXL-CA-P1(config-router-af)# neighbor 10.200.0.11 send-community extended
NXL-CA-P1(config-router-af)# neighbor 10.200.0.11 next-hop-unchanged
NXL-CA-P1(config-router-af)# exit-address-family
!
NXL-CA-P1(config-router-af)# address-family vpnv6
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 activate
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 send-community extended
NXL-CA-P1(config-router-af)# neighbor 10.100.0.1 route-reflector-client
NXL-CA-P1(config-router-af)# neighbor 10.200.0.11 activate
NXL-CA-P1(config-router-af)# neighbor 10.200.0.11 send-community extended
NXL-CA-P1(config-router-af)# exit-address-family
!
NXL-CA-P1(config-route-map)# route-map RM-TRIGGER-RTBH permit 10
NXL-CA-P1(config-route-map)# match tag 666
NXL-CA-P1(config-route-map)# set local-preference 500
NXL-CA-P1(config-route-map)# set community 100:666
```

### Device Configuration: `NXL-CA-ASBR1`
```ios
! === NXL-CA-ASBR1 — Phase-Specific Verified Cisco IOS Configuration ===
NXL-CA-ASBR1(config-router)# router bgp 65102
NXL-CA-ASBR1(config-router)# bgp router-id 10.100.0.21
NXL-CA-ASBR1(config-router)# bgp log-neighbor-changes
NXL-CA-ASBR1(config-router)# bgp confederation identifier 100
NXL-CA-ASBR1(config-router)# no bgp default route-target filter
NXL-CA-ASBR1(config-router)# neighbor 10.100.0.12 remote-as 65102
NXL-CA-ASBR1(config-router)# neighbor 10.100.0.12 update-source Loopback0
NXL-CA-ASBR1(config-router)# neighbor 10.250.0.1 remote-as 200
NXL-CA-ASBR1(config-router)# neighbor 10.250.0.1 fall-over bfd
NXL-CA-ASBR1(config-router)# neighbor 198.51.100.0 remote-as 174
NXL-CA-ASBR1(config-router)# neighbor 198.51.100.0 ttl-security hops 1
!
NXL-CA-ASBR1(config-router-af)# address-family ipv4
NXL-CA-ASBR1(config-router-af)# network 10.100.0.1 mask 255.255.255.255
NXL-CA-ASBR1(config-router-af)# network 10.100.0.11 mask 255.255.255.255
NXL-CA-ASBR1(config-router-af)# network 198.51.100.0 mask 255.255.255.254
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 activate
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 send-community both
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 next-hop-self
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 default-originate
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 route-map RM-RTBH-INGRESS in
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 send-label
NXL-CA-ASBR1(config-router-af)# neighbor 10.250.0.1 activate
NXL-CA-ASBR1(config-router-af)# neighbor 10.250.0.1 send-community both
NXL-CA-ASBR1(config-router-af)# neighbor 10.250.0.1 send-label
NXL-CA-ASBR1(config-router-af)# neighbor 198.51.100.0 activate
NXL-CA-ASBR1(config-router-af)# neighbor 198.51.100.0 route-map RM-ISP1-IN in
NXL-CA-ASBR1(config-router-af)# neighbor 198.51.100.0 route-map RM-ISP1-OUT out
NXL-CA-ASBR1(config-router-af)# neighbor 198.51.100.0 maximum-prefix 500 80 warning-only
NXL-CA-ASBR1(config-router-af)# exit-address-family
!
NXL-CA-ASBR1(config-router-af)# address-family vpnv4
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 activate
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 send-community extended
NXL-CA-ASBR1(config-router-af)# neighbor 10.100.0.12 next-hop-self
NXL-CA-ASBR1(config-router-af)# exit-address-family
!
NXL-CA-ASBR1(config)# ip prefix-list PL-BOGON-FILTER seq 10 deny 10.0.0.0/8 le 32
!
NXL-CA-ASBR1(config)# ip prefix-list PL-BOGON-FILTER seq 20 deny 172.16.0.0/12 le 32
!
NXL-CA-ASBR1(config)# ip prefix-list PL-BOGON-FILTER seq 30 deny 192.168.0.0/16 le 32
!
NXL-CA-ASBR1(config)# ip prefix-list PL-BOGON-FILTER seq 40 deny 127.0.0.0/8 le 32
!
NXL-CA-ASBR1(config)# ip prefix-list PL-BOGON-FILTER seq 100 permit 0.0.0.0/0 le 24
```

### Device Configuration: `NXL-CB-P1`
```ios
! === NXL-CB-P1 — Phase-Specific Verified Cisco IOS Configuration ===
NXL-CB-P1(config-router)# router bgp 200
NXL-CB-P1(config-router)# bgp router-id 10.200.0.11
NXL-CB-P1(config-router)# bgp cluster-id 200
NXL-CB-P1(config-router)# bgp log-neighbor-changes
NXL-CB-P1(config-router)# no bgp default route-target filter
NXL-CB-P1(config-router)# neighbor 10.100.0.11 remote-as 100
NXL-CB-P1(config-router)# neighbor 10.100.0.11 ebgp-multihop 10
NXL-CB-P1(config-router)# neighbor 10.100.0.11 update-source Loopback0
NXL-CB-P1(config-router)# neighbor 10.200.0.1 remote-as 200
NXL-CB-P1(config-router)# neighbor 10.200.0.1 update-source Loopback0
NXL-CB-P1(config-router)# neighbor 10.200.0.2 remote-as 200
NXL-CB-P1(config-router)# neighbor 10.200.0.2 update-source Loopback0
NXL-CB-P1(config-router)# neighbor 10.200.0.12 remote-as 200
NXL-CB-P1(config-router)# neighbor 10.200.0.12 update-source Loopback0
NXL-CB-P1(config-router)# neighbor 10.200.0.21 remote-as 200
NXL-CB-P1(config-router)# neighbor 10.200.0.21 update-source Loopback0
NXL-CB-P1(config-router)# neighbor 10.200.0.22 remote-as 200
NXL-CB-P1(config-router)# neighbor 10.200.0.22 update-source Loopback0
!
NXL-CB-P1(config-router-af)# address-family ipv4
NXL-CB-P1(config-router-af)# no neighbor 10.100.0.11 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 next-hop-self all
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 send-label
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 next-hop-self all
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 send-label
NXL-CB-P1(config-router-af)# neighbor 10.200.0.12 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 send-community both
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 send-label
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 send-community both
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 send-label
NXL-CB-P1(config-router-af)# maximum-paths ibgp 2
NXL-CB-P1(config-router-af)# exit-address-family
!
NXL-CB-P1(config-router-af)# address-family vpnv4
NXL-CB-P1(config-router-af)# neighbor 10.100.0.11 activate
NXL-CB-P1(config-router-af)# neighbor 10.100.0.11 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.100.0.11 next-hop-unchanged
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.2 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.12 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.12 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.21 route-reflector-client
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.22 route-reflector-client
NXL-CB-P1(config-router-af)# exit-address-family
!
NXL-CB-P1(config-router-af)# address-family vpnv6
NXL-CB-P1(config-router-af)# neighbor 10.100.0.11 activate
NXL-CB-P1(config-router-af)# neighbor 10.100.0.11 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 activate
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 send-community extended
NXL-CB-P1(config-router-af)# neighbor 10.200.0.1 route-reflector-client
NXL-CB-P1(config-router-af)# exit-address-family
```

## 02 | LIVE VERIFICATION & HOW TO READ THE OUTPUTS
<img src="/static/img/series/series-02/phase-11-NXL-CA-P1-verify-01-option-c-rr-peering.png" alt="Verification 11.1">
<div class="fig-box"><span class="fig-title">Verification 11.1 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> `NXL-CA-P1#show bgp vpnv4 unicast all summary` — Confirm direct transatlantic `ebgp-multihop 10` VPNv4 peering with `10.200.0.11` (`AS 200`).</p></div>
<img src="/static/img/series/series-02/phase-11-NXL-CA-ASBR1-verify-02-bgp-lu-labels.png" alt="Verification 11.2">
<div class="fig-box"><span class="fig-title">Verification 11.2 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> `NXL-CA-ASBR1#show ip bgp labels` — Confirm `In label/Out label` bindings for remote `10.200.0.1/32`, `.2/32`, and `.11/32` loopbacks while `show bgp vpnv4 unicast all` on ASBRs holds zero customer routes.</p></div>
<img src="/static/img/series/series-02/phase-11-NXL-CA-PE1-verify-03-cef-option-c-labels.png" alt="Verification 11.3">
<div class="fig-box"><span class="fig-title">Verification 11.3 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> `NXL-CA-PE1#show ip cef vrf VRF-CLOUD 172.16.3.0` — Confirm end-to-end MPLS label stack (`label 27 29`) pointing toward `10.100.1.1`.</p></div>
<img src="/static/img/series/series-02/phase-11-NXL-CE1-verify-04-option-c-traceroute.png" alt="Verification 11.4">
<div class="fig-box"><span class="fig-title">Verification 11.4 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> `NXL-CE1#traceroute 172.16.3.1 source lo1` — Confirm 100% (`5/5`) end-to-end transatlantic reachability preserving inner VPN `Label 29` across all 8 hops.</p></div>
## 03 | REAL-WORLD FIELD LESSON & PHASE 11 CHECKLIST
- **Field Lesson:** When configuring multi-hop MP-eBGP VPNv4 peering between Route Reflectors in Option C, always explicitly disable `neighbor <IP> activate` under `address-family ipv4` (unless `no bgp default ipv4-unicast` is enabled); otherwise, the RRs will learn each other's loopback via unlabeled IPv4 eBGP, breaking the end-to-end MPLS LSP.
- [x] `BGP-LU (RFC 3107)` labeled loopback distribution operational across `AS 100` and `AS 200`.
- [x] Direct transatlantic RR-to-RR MP-eBGP VPNv4 (`next-hop-unchanged`) verified with zero VPNv4 state on ASBRs.

## 04 | TRANSPARENT FIELD TROUBLESHOOTING: 3 REAL PITFALLS WE SOLVED IN THIS LAB
In real-world Service Provider deployments, Inter-AS Option C rarely comes up without subtle control-plane traps. Below are the exact three edge cases encountered and resolved while building this live lab:

1. **Pitfall 1 — Unlabeled IPv4 eBGP Overriding BGP-LU (`MPLS label: none`):**
   - **Symptom:** `NXL-CA-P1` and `NXL-CB-P1` establish VPNv4 peering, yet `show ip route 10.200.0.1` shows `MPLS label: none` and CE-to-CE traffic fails (`0%`).
   - **Root Cause:** Cisco IOS activates `address-family ipv4` by default whenever `neighbor <IP> remote-as <ASN>` is entered, causing the RRs to learn remote loopbacks over unlabeled IPv4 eBGP instead of labeled `BGP-LU` paths.
   - **Fix:** Explicitly run `no neighbor <REMOTE-RR-IP> activate` under `address-family ipv4` on both `NXL-CA-P1` and `NXL-CB-P1`.
2. **Pitfall 2 — Confederation Sub-AS Next-Hop & Route-Reflection Propagation:**
   - **Symptom:** Remote `PE` loopbacks appear in `show ip bgp labels` on `ASBR`s, but do not propagate across Confederation Sub-AS boundaries (`65102` -> `65101`) or fail best-path selection on the RR.
   - **Root Cause:** Route Reflectors require `route-reflector-client` under `address-family ipv4` for `ASBR` peers and `next-hop-self all` across Confederation eBGP boundaries so reflected labeled routes maintain valid next-hop label bindings.
   - **Fix:** Configure `neighbor <ASBR-IP> route-reflector-client` and `next-hop-self all` under `address-family ipv4` on the Route Reflectors.
3. **Pitfall 3 — Cached VPNv4 Prefixes After Modifying Route-Target Filtering:**
   - **Symptom:** VPNv4 prefixes show valid (`*`) without best-path (`>`) or fail to reflect immediately after adding multi-hop RR peers.
   - **Fix:** Trigger a non-disruptive soft reset (`clear bgp vpnv4 unicast * soft`) on both Route Reflectors (`NXL-CA-P1` and `NXL-CB-P1`) so updated next-hop reachability immediately installs the 3-label CEF stack (`show ip cef vrf VRF-CLOUD 172.16.3.0`).


---
