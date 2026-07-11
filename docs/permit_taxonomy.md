# SubCross Permit Intelligence — Agency Taxonomy v0.9.2

<!-- last updated: 2026-06-28 — do NOT use the version in FINAL_v3_REAL.xlsx, that thing has been wrong since February -->
<!-- Marcus said he'd review this before the client call. He did not review this before the client call. -->

**Status:** DRAFT (always draft, apparently)
**Maintainer:** me, unfortunately
**Ticket:** JIRA-4412 / also referenced in CR-889 which Elena closed without reading this

---

## Preamble

This document is the canonical source of truth for all 47 agency permit types required for pipeline river crossings in the SubCross system. It supersedes the tab labeled "AGENCIES REAL" in FINAL_v3_REAL.xlsx and also the one labeled "AGENCIES REAL (2)" which Marcus made a copy of and edited without telling anyone.

Jurisdictional hierarchy flows federal → state → local → railroad/private. In practice it flows however the project manager yells loudest. See §4 for actual hierarchy logic.

<!-- TODO: figure out if the Coast Guard ones count as 2 separate types or 1. Asked Dmitri on March 3. Still waiting. Counting as 2 for now. -->

---

## §1. Federal Agency Permits (24 types)

### 1.1 U.S. Army Corps of Engineers (USACE)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-001 | Section 404 (Dredge & Fill) | Any fill material in WOTUS | 5 years; reapply if scope changes |
| FED-002 | Section 10 (Navigable Waters) | Crossing navigable waterway | 5 years, tied to FED-001 where possible |
| FED-003 | Nationwide Permit 12 (NWP-12) | Utility line crossings ≤0.5 ac impact | 5 years from reissuance cycle; current expiration **March 14, 2027** |
| FED-004 | Individual Permit (IP) | Exceeds NWP-12 thresholds or contested | Project life + 5 yrs, renewal case-by-case |
| FED-005 | Section 408 Permission | Crossing Corps civil works project | No expiry, but modification requires re-review |

> **NOTE on FED-003:** NWP-12 was vacated in 2020, reinstated, then modified. The version in the spreadsheet from 2021 is out of date. Use the 2022 reissuance terms. I know, I know.

### 1.2 Environmental Protection Agency (EPA)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-006 | Section 401 Water Quality Certification | Any federal permit for discharge to WOTUS | Tied to underlying permit; usually 5 yrs |
| FED-007 | NPDES General Permit (Section 402) | Stormwater discharge during construction | Annual NOI renewal; CGP cycle 5 yrs |
| FED-008 | RCRA Hazardous Waste (if applicable) | Pipe coating waste, hydrostatic test water | Facility-specific; 10 yr cycles typical |

<!-- FED-008 almost never triggers for river crossings specifically. Kept it because Fatima said there's one project in TX where it did. C'est la vie. -->

### 1.3 Federal Energy Regulatory Commission (FERC)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-009 | Certificate of Public Convenience & Necessity | Interstate gas pipeline (NGA §7) | No fixed expiry; amendment for modifications |
| FED-010 | FERC Blanket Construction Certificate | Minor modifications to certificated system | Self-executing under conditions; report within 30 days |

### 1.4 Pipeline & Hazardous Materials Safety Administration (PHMSA)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-011 | Special Permit (49 CFR Part 190) | Deviation from federal pipeline safety regs | 2–5 yrs; PHMSA discretion |
| FED-012 | Facility Response Plan Approval | HDD crossings in High Consequence Areas | 5 yrs |

### 1.5 U.S. Fish & Wildlife Service (USFWS)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-013 | Section 7 Biological Opinion (BO) | Federal nexus + listed species present | Per project; re-initiation if new info |
| FED-014 | Incidental Take Permit (Section 10) | Non-federal projects with listed species | 5–50 yrs depending on HCP scope |
| FED-015 | Bald & Golden Eagle Act Permit | Eagle nesting within 660 ft of work area | 5 yrs standard; 30 yrs programmatic |

### 1.6 NOAA / National Marine Fisheries Service (NMFS)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-016 | Section 7 Biological Opinion (NMFS) | Anadromous fish in crossing reach | Per project; mandatory re-initiation triggers |
| FED-017 | Essential Fish Habitat (EFH) Consultation | EFH designated in waterway | Concurrent with BO; no separate expiry |

<!-- FED-016 vs FED-013 distinction matters a lot — NMFS does ocean + anadromous, FWS does everything else. The spreadsheet had these merged into one row for like 6 months. -->

### 1.7 Bureau of Land Management (BLM)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-018 | Right-of-Way Grant (43 CFR 2800) | Pipeline on BLM-administered land | 10–30 yrs; renewal 2 yrs before expiry |
| FED-019 | BLM Temporary Use Permit | Construction work areas on BLM land | Per project; typically 3 yrs max |

### 1.8 U.S. Forest Service (USFS)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-020 | Special Use Permit — Linear ROW | Crossing National Forest lands | 30 yrs standard for pipelines |
| FED-021 | USFS Road Use Agreement | Use of forest roads for HDD/construction access | Project duration + 1 yr reclamation period |

### 1.9 U.S. Coast Guard (USCG)

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-022 | Bridge Permit (33 CFR Part 115) | Submerged pipeline at bridge structure (**Dmitri please confirm this is right**) | No expiry; maintenance notifications required |
| FED-023 | Waterways Management Permit | Work in navigable channel affecting commerce | Per-project; typically 1–2 yrs |

### 1.10 National Park Service / Federal Historic Preservation

| ID | Permit Type | Trigger Condition | Renewal Cycle |
|----|-------------|-------------------|---------------|
| FED-024 | Section 106 Programmatic Agreement | Federal undertaking affecting historic properties | Project-specific; typically 3–5 yrs |

---

## §2. State Agency Permits (17 types)

<!-- 이거 진짜 힘들었음. 50 states × multiple agencies. We're only tracking the ones that have actually showed up in projects so far. -->
<!-- If you're a new state and you're reading this: file a ticket. -->

States vary wildly. These are the *type* slots in the taxonomy. Actual issuing agency mapped in `agency_registry.json` (or will be, once Marcus writes the importer — JIRA-4488).

| ID | Permit Type | Notes | Renewal Cycle |
|----|-------------|-------|---------------|
| ST-001 | State 401 Water Quality Certification | Parallel to FED-006; some states delegate to EPA | 5 yrs or tied to USACE permit |
| ST-002 | State NPDES / SPDES / AZPDES / etc. | Name varies by state. Same purpose. Annoying. | Annual to 5 yrs |
| ST-003 | Coastal Zone Management (CZM) Concurrence | Coastal states only; federal consistency review | Per project; no standard cycle |
| ST-004 | State Floodplain Development Permit | Most states require this independently of FEMA | 1–3 yrs; some are one-time |
| ST-005 | State Endangered Species / Wildlife Permit | Where state ESA broader than federal | Project-specific |
| ST-006 | State Historic Preservation Office (SHPO) Concurrence | Runs concurrent with Section 106 (FED-024) | Per project |
| ST-007 | State Environmental Impact Review | SEPA / CEQA / MEPA etc. — state analogs to NEPA | One-time; per project |
| ST-008 | State DOT Highway Encroachment Permit | Pipeline crossing state highway ROW | 10–25 yrs; varies enormously |
| ST-009 | State DNR / DEQ Stream Alteration Permit | Often duplicates USACE authority but states want it anyway | 1–5 yrs |
| ST-010 | State Navigation Permit | For commercial waterways managed at state level | Per project; some annual |
| ST-011 | State Dam Safety / Reservoir Permit | Crossings near dams or in impoundments | 5–10 yrs |
| ST-012 | State Air Quality Permit (construction) | Fugitive dust, generator emissions on large sites | Annual; project duration |
| ST-013 | State Stormwater / MS4 Permit | Separate from NPDES in some jurisdictions | Annual NOI |
| ST-014 | State Utility Commission Approval | Some states require PUC sign-off on routing | One-time per project |
| ST-015 | Tribal / THPO Consultation Agreement | Not a state agency per se but tracked here because taxonomy needed a home for it. Sorry. | Per project; government-to-government |
| ST-016 | State Land Board / Trust Land ROW | Crossing state trust lands | 10–25 yrs |
| ST-017 | State Dept. of Agriculture Permit | Irrigation district crossings; some ag waterways | Project-specific; often 5 yrs |

> **TODO (assigned to me, blocked since April 9):** Louisiana and Texas have split-authority situations where the COE district and state DNR overlap in the tidal zone. Need to document exception handling. See email thread "RE: RE: RE: Sabine River question" from Elena dated April 7.

---

## §3. Railroad Agency / Private Encroachment Agreements (6 types)

<!-- diese sechs haben mich fast umgebracht. Railroad lawyers respond on geological timescales. -->

Railroads are not government agencies but their encroachment agreements function like permits in every operational sense. They are tracked as permit types in this system because leaving them out was causing data integrity errors in the pipeline status board (see CR-1104, "why does project Allegheny show 100% permit complete when we haven't even talked to CSX").

| ID | Permit Type | Issuing Party | Renewal Cycle |
|----|-------------|---------------|---------------|
| RR-001 | Class I Railroad Encroachment Agreement | BNSF / UP / CSX / NS / CN / CP | 5–20 yrs; perpetual with maintenance provisions common |
| RR-002 | Railroad FRA Notification (49 CFR 213) | Filed with FRA; railroad cosigns | Notification only; no renewal but must refile if depth changes |
| RR-003 | Short Line / Regional Railroad License | Varies; negotiated directly | 5–10 yrs; highly negotiable |
| RR-004 | Transit Authority Encroachment Agreement | Metro/commuter rail systems (rare) | 10 yrs standard; often more restrictive than Class I |
| RR-005 | Horizontal Directional Drill Plan Approval | Railroad engineering dept approval of HDD design | Per crossing; resubmit if design changes |
| RR-006 | Railroad Flagging & Insurance Compliance | Ongoing compliance certificate | Annual; must be current at time of construction |

> **RR-001 note:** BNSF and UP have standardized agreement templates now (as of 2024). CSX still negotiates everything from scratch. Norfolk Southern will not answer your emails. This is a known issue and not a bug in our system.

---

## §4. Jurisdictional Hierarchy

```
FEDERAL (ceiling authority)
  └─ USACE / EPA / FERC / PHMSA / USFWS / NMFS
       └─ STATE (concurrent, must not conflict with federal)
            └─ LOCAL (subservient; usually floodplain admin)
                 └─ PRIVATE / RAILROAD (contractual; parallel track)
```

Where conflicts exist between federal and state requirements, federal preempts **except** where state law is *more* stringent on environmental protection (Clean Water Act §510, CAA §116). In those cases you need both. Fun.

Tribal consultation (ST-015) operates on a government-to-government basis entirely outside this hierarchy. Do not put tribes in the hierarchy diagram. I did this once and had to fix a presentation at 11pm.

<!-- 우선순위 진짜 헷갈림. FED-006 랑 ST-001 이 동시에 필요한데 주마다 달라서 아직도 정리 중 -->

---

## §5. Renewal Cycle Quick Reference

<!-- condensed version because scrolling up is too much to ask apparently -->

| Cycle Bucket | Permit IDs | Notes |
|---|---|---|
| Annual | FED-007, ST-002, ST-012, ST-013, RR-006 | NOI/renewal every year; calendar these |
| 1–3 years | ST-004, ST-009, ST-010 | High variability; check issuing state |
| 5 years | FED-001, FED-002, FED-003, FED-006, FED-011, FED-012, FED-014, FED-015, ST-001, ST-016, RR-001 (some) | The big cluster |
| 10–30 years | FED-018, FED-020, ST-008, ST-011, ST-016, RR-001 (some), RR-003 | Long tail; set a 2-yr pre-expiry alert |
| Project life / no expiry | FED-004, FED-005, FED-009, FED-022, FED-024 | Still need monitoring for amendment triggers |
| Per-project (one-time) | FED-008, FED-010, FED-013, FED-016, FED-017, FED-019, FED-021, FED-023, ST-003, ST-005, ST-006, ST-007, ST-010, ST-014, ST-015, ST-017, RR-002, RR-004, RR-005 | One-time issuance; re-initiation triggers documented in §6 |

---

## §6. Re-Initiation and Amendment Triggers

Any of the following force re-initiation of applicable permits regardless of expiry status:

- Change in pipeline diameter, operating pressure, or commodity type
- ROW expansion beyond permitted limits
- New species listing within project area (mandatory re-initiation for FED-013, FED-016)
- Modification to HDD entry/exit points
- Discovery of cultural resources during construction (stops clock; triggers FED-024 re-consultation)
- Acquisition by new company (especially relevant for FED-009, all RR agreements)
- Change in jurisdictional determination for affected water body

<!-- TODO: link this to the trigger_rules table in the DB once Marcus finishes the schema migration. He said Tuesday. It is Friday. -->

---

## §7. Open Issues / Known Gaps

- [ ] **JIRA-4512** — Verify FED-022 (Coast Guard bridge permit) actually applies to *submerged* pipelines vs. above-water bridges. Current implementation may be wrong. Dmitri? Anyone?
- [ ] **ST-015** scope needs Tribal Historic Preservation Office (THPO) vs. SHPO distinction documented. Currently collapsed into one row which is wrong.
- [ ] Need to add USFS Mineral Leasing Act ROW (separate from FED-020 Special Use) for commodity pipelines on NFS land. That's permit #48 I think? Or does it collapse into FED-018 semantics? ugh
- [ ] CA coastal zone — BCDC in San Francisco Bay is separate from CA Coastal Commission. Both can apply. Needs its own ST entry probably. Low priority until we have a CA bay crossing project but it will happen.
- [ ] The railroad renewal dates in the spreadsheet (column AJ in FINAL_v3_REAL.xlsx) are dates the *agreement was signed*, not dates it *expires*. These are different. This has caused problems. Tracking in CR-2291.

---

*— last edited around midnight, you're welcome*