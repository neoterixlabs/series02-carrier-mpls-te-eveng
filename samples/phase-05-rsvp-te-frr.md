title: Phase 05: Carrier-Alpha (AS 100) MPLS-TE Fast Reroute (FRR — Sub-50ms Link Protection)
track: CCIE-SP, WORKBOOK
level: Cumulative Backbone • Phase 05
summary: Step-by-step architecture, Cisco IOS configuration, and live CLI verification proofs for Phase 05: Carrier-Alpha (AS 100) MPLS-TE Fast Reroute (FRR — Sub-50ms Link Protection).
topology: /static/img/series/series-02/phase-05-topology.png
---

## 00 | CORE TECHNOLOGY PRIMER: MPLS-TE FAST REROUTE (FRR) & LOCAL REPAIR
1. **What Is It? (Real-World Analogy & Plain-English Mechanics):**
   Imagine a commercial airliner flying at cruising altitude with a standby auxiliary jet engine already spun up and ready to engage the instant the primary engine loses thrust—passengers never feel a drop in altitude. **MPLS-TE Fast Reroute (FRR)** works identically inside a Service Provider backbone: before a fiber cut ever happens, the midpoint router directly upstream of a protected link (the **Point of Local Repair — PLR**) pre-computes and signals a standby **Bypass Tunnel (`Tunnel50`)** around the protected link to the downstream **Merge Point (MP)**. The moment a fiber cut occurs, hardware switches labeled packets onto the bypass tunnel in **under 50 milliseconds (`<50ms`)** without waiting for the head-end router to recompute a new path.
2. **Why Is It Used in Production Service Provider Networks?**
   Standard IGP or head-end TE rerouting requires failure notifications to travel back to the ingress router, taking hundreds of milliseconds to several seconds—long enough to drop VoIP calls, live video, and financial trading sessions. FRR delivers SONET/SDH-grade `<50ms` resilience over packet-switched IP/MPLS networks.
3. **Why & How Did We Use It Here in Neoterix Labs (Phase 05)?**
   We enabled FRR protection request on head-end `Tunnel100` (`NXL-CA-PE1`) and engineered a pre-signaled explicit bypass tunnel (`Tunnel50` via `NXL-CA-ASBR1`) on midpoint router `NXL-CA-P1` to protect the `P1–P2` (`Ethernet0/2`) core link.

## 01 | THE STORY & CORE CONCEPTS IN PLAIN ENGLISH
- **The Highway Viaduct Detour Analogy:** If an accident blocks the main bridge between `NXL-CA-P1` and `NXL-CA-P2`, waiting for city headquarters (`NXL-CA-PE1`) to issue new maps causes a massive traffic jam. Instead, traffic engineers build a dedicated emergency viaduct (`Tunnel50` via `NXL-CA-ASBR1`) right next to the bridge. The instant the main bridge closes, traffic barriers swing open automatically (`ready` -> `active`), and cars keep moving at full speed without stopping.
- **Key FRR Roles in Our Topology:**
  - **Head-End Router (`NXL-CA-PE1`):** Requests FRR protection on `Tunnel100`.
  - **Point of Local Repair — PLR (`NXL-CA-P1`):** Detects the `Ethernet0/2` link failure locally and pushes packets into `Tunnel50`.
  - **Merge Point — MP (`NXL-CA-P2`):** Receives bypassed packets from `NXL-CA-ASBR1` and merges them seamlessly back onto the original `Tunnel100` path toward `NXL-CA-ASBR2`.



## 02 | CISCO IOS PRODUCTION CONFIGURATION (NXL-CA-P1 & NXL-CA-P2 & NXL-CA-ASBR1)
### Device Configuration: `NXL-CA-P1`
```ios
! === NXL-CA-P1 — Phase-Specific Verified Cisco IOS Configuration ===
NXL-CA-P1(config)# mpls traffic-eng tunnels
!
NXL-CA-P1(config-if)# interface Tunnel50
NXL-CA-P1(config-if)# tunnel mode mpls traffic-eng
NXL-CA-P1(config-if)# tunnel destination 10.100.0.12
NXL-CA-P1(config-if)# tunnel mpls traffic-eng priority 2 2
NXL-CA-P1(config-if)# tunnel mpls traffic-eng path-option 1 explicit name BYPASS-P1-P2
!
NXL-CA-P1(config-if)# interface Ethernet0/0
NXL-CA-P1(config-if)# mpls traffic-eng tunnels
NXL-CA-P1(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-P1(config-if)# interface Ethernet0/1
NXL-CA-P1(config-if)# mpls traffic-eng tunnels
NXL-CA-P1(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-P1(config-if)# interface Ethernet0/2
NXL-CA-P1(config-if)# mpls traffic-eng tunnels
NXL-CA-P1(config-if)# mpls traffic-eng backup-path Tunnel50
NXL-CA-P1(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-P1(config)# ip explicit-path name BYPASS-P1-P2 enable
```

### Device Configuration: `NXL-CA-P2`
```ios
! === NXL-CA-P2 — Phase-Specific Verified Cisco IOS Configuration ===
NXL-CA-P2(config)# mpls traffic-eng tunnels
!
NXL-CA-P2(config-if)# interface Ethernet0/0
NXL-CA-P2(config-if)# mpls traffic-eng tunnels
NXL-CA-P2(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-P2(config-if)# interface Ethernet0/1
NXL-CA-P2(config-if)# mpls traffic-eng tunnels
NXL-CA-P2(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-P2(config-if)# interface Ethernet0/2
NXL-CA-P2(config-if)# mpls traffic-eng tunnels
NXL-CA-P2(config-if)# ip rsvp bandwidth 100000
```

### Device Configuration: `NXL-CA-ASBR1`
```ios
! === NXL-CA-ASBR1 — Phase-Specific Verified Cisco IOS Configuration ===
NXL-CA-ASBR1(config)# mpls traffic-eng tunnels
!
NXL-CA-ASBR1(config-if)# interface Ethernet0/0
NXL-CA-ASBR1(config-if)# mpls traffic-eng tunnels
NXL-CA-ASBR1(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-ASBR1(config-if)# interface Ethernet0/1
NXL-CA-ASBR1(config-if)# mpls traffic-eng tunnels
NXL-CA-ASBR1(config-if)# ip rsvp bandwidth 100000
!
NXL-CA-ASBR1(config-if)# interface Ethernet0/2
```

## 02 | LIVE VERIFICATION & HOW TO READ THE OUTPUTS
<img src="/static/img/series/series-02/phase-05-NXL-CA-P1-verify-01-frr-database.png" alt="Verification 5.1">
<div class="fig-box"><span class="fig-title">Verification 5.1 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> `NXL-CA-P1#show mpls traffic-eng fast-reroute database` — Confirm `Tu50:25` reports `Status: ready`.</p></div>
<img src="/static/img/series/series-02/phase-05-NXL-CA-PE1-verify-02-frr-tunnel-status.png" alt="Verification 5.2">
<div class="fig-box"><span class="fig-title">Verification 5.2 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> `NXL-CA-PE1#show mpls traffic-eng tunnels brief` — Confirm `STATE/PROT: up/up`.</p></div>
<img src="/static/img/series/series-02/phase-05-NXL-CA-P1-verify-03-frr-active-failover.png" alt="Verification 5.3">
<div class="fig-box"><span class="fig-title">Verification 5.3 — Live CLI Proof</span><p><strong>How to Read This Output:</strong> Shut down `Ethernet0/2` on `NXL-CA-P1` and confirm `Status: active` on `Tu50:25`, then restore `no shutdown`.</p></div>
## 03 | REAL-WORLD FIELD LESSON & PHASE 05 CHECKLIST
- **Field Lesson:** Always verify that your bypass tunnel's explicit path never traverses the same physical interface or shared fiber conduit (SRLG) as the primary link it protects.
- [x] `Tunnel100` configured with `tunnel mpls traffic-eng fast-reroute` on `NXL-CA-PE1`.
- [x] `Tunnel50` bypass path (`BYPASS-P1-P2`) bound to `Ethernet0/2` on `NXL-CA-P1` (`Status: ready` -> `active` tested).


---
