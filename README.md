# Neoterix Labs — Series 02: Transatlantic Carrier Backbone & MPLS-TE (40 Phases)

A continuous, 24-node dual-carrier Service Provider & MPLS Traffic Engineering architecture spanning **AS 100 (Toronto)** across the Atlantic to **AS 200 (Frankfurt)** inside EVE-NG.

![24-Node Transatlantic Carrier Topology](topology.png)

## Architecture Scope (40 Cumulative Phases)
- **Core & Fast Convergence:** Multi-Level IS-IS (Level-2 Wide Metrics), OSPFv2/v3, MPLS LDP & Sub-Second BFD
- **Traffic Engineering & Protection:** Explicit/Dynamic RSVP-TE Tunnels, Sub-50ms Fast Reroute (FRR) Link/Node Protection & SR-MPLS
- **Inter-AS & Carrier VPNs:** Multi-Tenant MPLS L3VPN, Inter-AS Option B & Option C (RFC 3107 BGP-LU with RR-to-RR MP-eBGP), Carrier-Supporting-Carrier (CsC) & IPv6 `6VPE`
- **Security, QoS & Automation:** Dual-Hub Dual-Cloud AES-256 DMVPN Phase 3, BGP RTBH, uRPF, CoPP, DiffServ EXP QoS, Flexible NetFlow & EEM Self-Healing

## Included Free Resources in This Repository
- `Neoterix_Labs_Series02_Sample_Empty.unl` — Ready-to-import 24-node blank EVE-NG starter topology
- `samples/Series_02_Sample_Preview.pdf` — Free multi-chapter preview from the 280-page Master Workbook
- `samples/phase-05-rsvp-te-frr.md` — Complete walkthrough & CLI proofs for MPLS-TE Fast Reroute
- `samples/phase-11-option-c-bgp-lu.md` — Complete walkthrough & CLI proofs for Inter-AS MPLS VPN Option C (`BGP-LU`)

## Full Workbook, Web Portal & Complete EVE-NG Kit
- **Official Portal & 12 Free Unlocked Phases:** https://neoterixlabs.com/labs?series=series-02
- **Series 01 (Enterprise Backbone — 51 Phases):** https://github.com/neoterixlabs/ccie-enterprise-backbone-eveng
