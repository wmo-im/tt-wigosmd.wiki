## Date/Time

- Thursday 19 February 2026 12h - 13h30 UTC
- online

## Agenda

- Open (Joerg) (10')
  - WMDR2 status
- Secretariat updates (Anna) (5')
- Updates from other teams as relevant (15' max)
  - ET-WTR/TT-WOT (Thinesh) 
  - ET-EOSDE (Regina)
  - OceanOps (Magali)
- Review the status of issues on the [project board](https://github.com/orgs/wmo-im/projects/55)
   - New
      - #667 [1-01-04 Observed variable - measurand (outer space) -- Ionosonde ontology from GION](https://github.com/wmo-im/wmds/issues/667)
   - Finalize FT2026-1 proposals 
      - #650 [retire WV profile (256), provide guidance](https://github.com/wmo-im/wmds/issues/650)
      - #550 [ Parent issue: water vapour related proposals (1-01-01)](https://github.com/wmo-im/wmds/issues/550)
   - In progress
      - #565  [Table 1-01-03 New variable - Sea level](https://github.com/wmo-im/wmds/issues/565)
      - #666 [5-02-1 Methods of Observation | update of table](https://github.com/wmo-im/wmds/issues/666)
   - ready for FT2026-1 
      - #640 [Addition of Potential Vorticity Unit](https://github.com/wmo-im/wmds/issues/640)
      - #549 [Add accumulated/amount precipitation definition](https://github.com/wmo-im/wmds/issues/549)
      - #641 [Addition of dBZ unit](https://github.com/wmo-im/wmds/issues/641)
      - #642 [add GOOS program](https://github.com/wmo-im/wmds/issues/642) (and listed already in codes.wmo.int/wmdr as experimental)
      - #645 [Add Water vapour amount fraction, then verify use of water vapour mixing ratio in OSCAR/Requirements](https://github.com/wmo-im/wmds/issues/645)
      - #646 1-01-01 Add definition for Integrated water vapour https://github.com/wmo-im/wmds/pull/663 add integrated WV definition
      - #647 https://github.com/wmo-im/wmds/pull/665 add WV pressure definition 
      - #648 [correct mass mixing ratio and add definition](https://github.com/wmo-im/wmds/issues/648)
      - #649 https://github.com/wmo-im/wmds/pull/661 retire water vapour (12165)
      - #653 [Add air temperature definition](https://github.com/wmo-im/wmds/issues/653)- follow up from https://github.com/wmo-im/wmds/issues/583 (air temperature)
- AOB: next meeting

## Notes (DRAFT)
### 1. WMDR2 Status Update

Jörg provided an update on WMDR2 development. The team is working under significant time pressure to deliver a tangible proposal to INFCOM-4 by June 2026. A small ad-hoc task team meets every two weeks, with deep-dive sessions between Jörg and Tom in between. Interested parties were invited to join these sessions by reaching out to either Jörg or Tom.

#### 1.1 Proposed Architectural Change: Instrument-First Hierarchy

A major architectural question has emerged from recent prototyping work. The current WMDR1 model treats the facility and observed quantity as mandatory elements, with equipment (instrument) as optional. This has resulted in many anonymous or undocumented instruments in the OSCAR/Surface database.

Tom's prototype proposed reversing this hierarchy, with two primary feature types: **facility** (station / platform) and **instrument** (deployed at the facility). Observations and observed quantities would then be linked to instruments via deployments. The argument is that instruments serve as a "wrapper of capabilities," and that much metadata can be inferred or generated automatically once an instrument type is identified.

#### 1.2 Discussion

**Gao Chen (USA/LARC)**
- Expressed concern about many-to-many relationships between instruments and variables (e.g. one instrument measuring many variables, or multiple instruments contributing to a single variable).
- Noted that from a data-search perspective, users typically search by variable first, not by instrument.
- Raised examples of complex measurement systems (e.g. whole air samplers with multiple GC columns, SIMS, LIDAR configurations) where a single instrument label is insufficient to fully characterise the measurement.
- Suggested that clear guidelines would be needed to help users determine how much instrument detail to document, and that in some cases referencing a published paper may be more practical than documenting every sub-component.
- Agreed to prepare an example metadata record following Tom's instrument-first approach to test how many-to-many relationships can be represented.

**Jitze van der Meulen (KNMI)**
- Agreed the direction is logically sound, but expressed concern about complexity discouraging member uptake.
- Highlighted that members have historically struggled to identify the correct methods of observation in OSCAR/Surface, which is a mandatory field.
- Emphasised the need to improve usability to achieve even a 50% fill rate for instrument metadata.

**Champika Gallage (WMO/Ocean)**
- Asked whether the approach applies cleanly to ocean domain use cases, e.g. surface velocity derived from drifting buoy trajectories where there is no fixed sensor.
- Jörg clarified that the drifting buoy itself is the sensor, with displacement over time as the observed quantity.
- Champika indicated she needed more time to evaluate all ocean domain scenarios, but noted the direction seems positive given climate community feedback about insufficient metadata for data reuse.

**Franziska Stürzl (MeteoSwiss)**
- Raised the question of motivation: is this change addressing something broken and member-requested, or primarily a theoretical improvement?
- Expressed concern that making instrument a mandatory element would complicate documentation of historical data where instrument details are unknown.
- Requested that the GBON evaluation tool use case (via OSCAR/Surface) be considered.
- Jörg responded that for historical observations, a generic label (e.g. "thermometer") is sufficient and feasible.

**Washington Otieno (WMO/Hydrology)**
- Agreed that having instrument metadata is critical for modelling.
- Noted that for historical discharge measurements the instrument type is often unknown; suggested default values or placeholder assumptions could address this.
- Mentioned cases where measurements are a mix of instruments (e.g. ADCP combined with innovative solutions).

**Magali Krieger (OceanOPS)**
- OceanOPS already manages station/platform and sensor model relationships in a manner similar to the proposed model.
- Found the approach logically consistent and noted it could help improve their own system.

**Anna Milan (WMO Secretariat)**
- Asked the group to reflect on whether WMDR2 is fixing something genuinely broken and member-requested, or simply adopting a "better" theoretical approach.
- Jörg responded that OSCAR/Surface is relatively poorly used and that the current model has made metadata contribution unnecessarily difficult. The intent is to lower the barrier.

#### 1.3 WMO-No. 1192 Implications

Champika asked whether WMO-No. 1192 would need to be updated to reflect instruments becoming mandatory. Jörg outlined two options:

1. Update 1192 to reflect the new model prior to INFCOM-4.
2. Retire 1192 and replace it with a WMDR2 Technical Specification.

Anna noted that revising a publication and developing a new standard are very different processes, and that this has not yet been formally discussed within the team.

#### 1.4 Next Steps for WMDR2

- The ad-hoc task team will continue working toward a proposal ready for INFCOM-4 by June 2026.
- Gao Chen to prepare an example metadata record following Tom's instrument-first approach to test how many-to-many relationships can be represented.
- The group is invited to continue providing feedback, particularly on historical data and edge cases in their domains.
- Anna will capture shared views from this discussion in the minutes for circulation to the ad-hoc task team.

---

### 2. Issues Review

#### 2.1 Issue #[650](https://github.com/wmo-im/wmds/issues/650) — Retire WV Profile (256), Provide Guidance

Anna summarised the situation. Water vapour profile (code 256) was previously superseded by "water vapour." In the current fast-track cycle (FT2026-1), "water vapour" is being retired. However, the WMO codes registry does not permit a direct transition from "superseded" to "retired," meaning water vapour profile cannot be re-actioned.

The practical implication is that a user navigating directly to the water vapour profile URL in the registry will see it superseded by a code that is itself now retired — a dead end. However, within the active stable codes view, only relative humidity will be visible.

Gao Chen noted that "relative humidity with respect to ice" may be missing from the registry. Jörg confirmed it is absent. Gao agreed to open a separate new issue to propose this addition, given its relevance for airborne measurements.

> **Decision:** Close issue #650. No registry change required. Gao Chen to open a new issue for "relative humidity with respect to ice."

#### 2.2 Issue #[550](https://github.com/wmo-im/wmds/issues/550) — Parent Issue: Water Vapour Related Proposals

Anna confirmed that all sub-issues under this parent have been addressed and agreed. The group was reminded not to reopen discussions on codes already finalised in the fast-track. The only outstanding item was the water vapour profile situation, addressed under #650 above.

> **Decision:** All sub-issues resolved. Close parent issue #550.

#### 2.3 Issue #[666](https://github.com/wmo-im/wmds/issues/666) — Methods of Observation: Update of Table (5-02-1)

Jitze provided an update. A proposal will be submitted to the next SC-MINT meeting and INFCOM for updating the methods of observation table. Key concerns raised:

- Methods of observation is a mandatory field in OSCAR/Surface. When the correct method is missing from the table, members either cannot register a new station or must select an incorrect entry, degrading data quality.
- The table contains many outdated methods and is missing newly used observation types.
- The HMEI representative (Aki) on the SC-MINT editorial board has been engaged to request that industry members supply additional methods and instrument types.
- OSCAR/Surface's UI does not allow "unknown" to be entered manually for this mandatory field; this is considered both a UI/architecture limitation and a data quality issue.

Jitze also proposed that each parameter chapter of WMO-No. 8 (CIMO Guide) include a small table of applicable methods of observation, making it easier for members to identify the correct code.

Jörg suggested breaking the work into sub-issues to make progress manageable.

> **Actions:** Jitze to refine or create sub-issues under #666 to define discrete tasks. Anna to coordinate with HMEI/SC-MINT (via Aki) to solicit new method proposals via the GitHub issue tracker.

#### 2.4 FT2026-1 Ready Items

The following issues were noted as ready for the FT2026-1 release but were not reviewed in detail due to time constraints:

- #640 — Addition of Potential Vorticity unit
- #549 — Add accumulated/amount precipitation definition
- #641 — Addition of dBZ unit
- #642 — Add GOOS programme (already listed in codes.wmo.int/wmdr as experimental)
- #645 — Add water vapour amount fraction; verify use in OSCAR/Requirements
- #646 — Add integrated water vapour definition (PR #663)
- #647 — Add water vapour pressure definition (PR #665)
- #648 — Correct mass mixing ratio and add definition
- #649 — Retire water vapour (12165) (PR #661)
- #653 — Add air temperature definition (follow-up from #583)

Anna confirmed she is satisfied with the status of the fast-track document and will follow up with Jörg if needed before his leave.

---

### 3. Any Other Business

No items were raised.

## Next meeting
* March 19, 2026 

## Invitees and attendance

### Team

|Name | Country/Affiliation | GitHub handle | Attendance |
|---|---|---|---|
|Jörg KLAUSEN (Chair)|Switzerland|[@joergklausen](https://github.com/joergklausen)|X| 
|Lance BRAASCH|USA|[@lancebraasch](https://github.com/lancebraasch)||
|Gao CHEN|USA|[@gaochen-larc](https://github.com/gaochen-larc)|X|
|Shuli HAN|China|[@hansl2022](https://github.com/hansl2022)||
|Anne KAMAU|Kenya|[@kamauanne-cpu](https://github.com/kamauanne-cpu)||
|Paolo LEONI|Italy|[@PaoloLeoniIT](https://github.com/PaoloLeoniIT)||
|Sivashni NAICKER|South Africa|[@TBA](https://github.com/TBA)||
|---|---|---|---|
|Magali KRIEGER|OceanOPS/WMO|[@MKrieger29](https://github.com/orgs/MKrieger29)|X|
|Anna MILAN|WMO Secretariat|[@amilan17](https://github.com/orgs/amilan17)|X|
|Martin KRAMP|OceanOPS/WMO|||

### Guests/contributors

|Name | Country/Affiliation | GitHub handle | Attendance |
|---|---|---|---|
|Regina Yasmin|ET-EOSDE coordinator| [@reginayasmin](https://github.com/orgs/reginayasmin)||
|Mathieu BELBEOCH|OceanOPS / WMO|||
|Dave BERRY|WMO Secretariat/climate/information management/NetCDF|||
|Johanna KORHONEN|WMO Secretariat / Hydrology|||
|Samantha LINNERTS|South Africa / ET-WTR|||
|Luis NUNES|WMO Secretariat / ET-WTR|||
|Washington OTIENO|WMO Secretariat / Hydrology||X|
|Thinesh SORNALINGAM|Canada / ET-WTR|||
|Franziska Stürzl|MeteoSwiss / Oscar Surface|[@fstuerzl](https://github.com/orgs/fstuerzl)|X|
|Jitze VAN DER MEULEN|KNMI / MINT editorial board|[@meulenvd](https://github.com/orgs/meulenvd)|X|
|Ran ZHANG|WMO Secretariat / Cryosphere|---||
|Kruno PREMEC|WMO Secretariat / ET-EOSDE|---||
|Belen Martin MIGUEZ|WMO / GCOS|||
|Champika GALLAGE|WMO / Ocean|@champikagallage|X|
|Narelle VAN DER WEL|WMO Secretariat / Cryosphere|||

