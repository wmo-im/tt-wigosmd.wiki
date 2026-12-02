## Date/Time

- Tuesday 1 December 2026, 12h00 – 13h30 UTC
- Online (MS Teams)

## Agenda

- Open (Joerg) (10')
- Secretariat updates (Anna) (5')
- New proposals
   - [Correct unit typos in WIGOS codes 413–417 (μm → nm for hygroscopic growth factor diameters)](https://github.com/wmo-im/wmds/issues/708) (Gao)
   - [Fix CAS number issues in Observed variable - measurand (atmosphere)](https://github.com/wmo-im/wmds/issues/706) (Gao)
   - [2-02 Program/network affiliation: new addition to GOOS](https://github.com/wmo-im/wmds/issues/704) (Magali)
   - [add codelist for contact roles](https://github.com/wmo-im/wmds/issues/701) (Joerg)
   - [Inclusion of FM301 data profile in codes registry](https://github.com/wmo-im/wmds/issues/694) (Bibraj/Anna)
   - [Hydro proposals](https://github.com/wmo-im/wmds/issues?q=is%3Aissue+state%3Aopen+author%3Adisiiwash)
   - [5-02-x ObservingMethods - Remove duplicate entries for same label](https://github.com/wmo-im/wmds/issues/700) — not discussed
- Code architecture — not discussed
   - [Adding code to data quality/uncertainty of measurement](https://github.com/wmo-im/wmds/issues/698) (Gao) — not discussed
   - [Establish a general WIGOSTerminology vocabulary](https://github.com/wmo-im/wmds/issues/705) (Joerg) — not discussed
   - [WIGOS ObservedVariableAtmosphere to CF Standard Name crosswalk (I-ADOPT / SKOS)](https://github.com/wmo-im/wmds/issues/707) (Gao) — raised briefly under AOB
- Updates from other teams as relevant (15' max)
  - ET-WTR/TT-WOT (Thinesh) — not discussed
  - ET-EOSDE (Regina)
  - OceanOps (Magali) — not discussed
  - HMEI Observing Methods (Jitze/Aki) — not discussed
- AOB: next meeting 17 December

## Summary

Anna and Joerg reported back from INFCOM. The main outcome for the team is approval to shorten the NFP review period for fast-track amendments from two months to at least one month, subject to EC approval. Joerg reported that UMetNet has approved the OSCAR Surface renewal (MET Norway, with MeteoSwiss). He stressed that implementers need a complete, current WMDR2 model, and Gao added that the schema should not be designed for data discovery alone. Regina said ET-EOSDE has not yet discussed the WIGOS metadata transition.

On proposals, the team agreed to fix the hygroscopic growth factor unit ([#708](https://github.com/wmo-im/wmds/issues/708)) and the CAS number and chemistry corrections ([#706](https://github.com/wmo-im/wmds/issues/706)) in the next fast-track. It also opened a new WDQMS contact-role code list ([#701](https://github.com/wmo-im/wmds/issues/701)) for review. A first pass at the hydrology proposals found citation problems with references to WMO-No. 385. It also showed that "water level" and "water depth" need clearer definitions, since three distinct concepts are in play. Washington will take these questions back to the hydrology experts. Code architecture items were not reached. The next meeting stays on 17 December, moved one hour later to 13:00 UTC.

## Notes (DRAFT)

* https://github.com/wmo-im/wmds/issues/708
* https://github.com/wmo-im/wmds/issues/706
* https://github.com/wmo-im/wmds/issues/704
* https://github.com/wmo-im/wmds/issues/701
* https://github.com/wmo-im/wmds/issues/685
* [1-01-05 Water Depth - New](https://github.com/wmo-im/wmds/issues/684)



### Open and Secretariat updates

- Joerg and Anna reported on INFCOM:
  - INFCOM approved, with a slight revision, shortening the NFP review period for fast-track amendments from two months to at least one month, subject to EC approval. This will allow more fast-track cycles or quicker turnaround.
  - INFCOM received a status report on the OSCAR Surface renewal. A few members asked that the metadata stay robust, but the report was not amended.
- Joerg reported that UMetNet has approved the OSCAR Surface renewal, to be implemented by MET Norway with support from MeteoSwiss.
  - The implementers need a complete, current WMDR2 model to build against. The full model on the dev GitHub needs review by the team and should be carried over to the officially supported WMDR2 model as soon as possible.
  - Open points in the reduced dev-2 model include history (temporal dimension) and lossless migration.
  - Joerg and Tom agreed in principle that the WMDR2 work should be folded into TT-WIGOSMD.
- Gao stressed that the schema should be comprehensive and not designed for data discovery alone. Anna shared the circular letter on the OSCAR Surface renewal, which says step 1 covers "core" WIGOS metadata functions, apparently GBON stations. Joerg noted that other stations, such as centennial stations, also need full documentation for climate purposes.
  - Gao will provide Tom with more data-discovery use cases.

### New proposals

- [#708](https://github.com/wmo-im/wmds/issues/708) — hygroscopic growth factor units
- [#706](https://github.com/wmo-im/wmds/issues/706) — CAS numbers and chemistry corrections
- [#704](https://github.com/wmo-im/wmds/issues/704) — GOOS network affiliation addition
- [#701](https://github.com/wmo-im/wmds/issues/701) — code list for contact roles
- [#694](https://github.com/wmo-im/wmds/issues/694) — FM 301 data profile: a simple addition; not discussed further.
- [Hydro proposals](https://github.com/wmo-im/wmds/issues?q=is%3Aissue+state%3Aopen+author%3Adisiiwash) proposals with no comments have not yet been reviewed by the team.
  - *[Stream discharge](https://github.com/wmo-im/wmds/issues/685)* 
  - *[Water depth](https://github.com/wmo-im/wmds/issues/684)*

### Updates from other teams

- ET-EOSDE (Regina): as far as she knows, ET-EOSDE has not discussed the WIGOS metadata transition. Its work has focused on networks and the Statements of Guidance.
  - Joerg asked Regina to raise with ET-EOSDE how much richer the current metadata model is than the reduced model planned for the new system.
- ET-WTR/TT-WOT, OceanOps, HMEI Observing Methods: not discussed.

### AOB

- Next meeting: 17 December 2026, moved one hour later to 13:00 UTC. 
- Everyone is asked to review the open issues before then and leave at least a short comment.
- Gao asked the team to look at his CF–WIGOS crosswalk ([#707](https://github.com/wmo-im/wmds/issues/707)). His conclusion is that CF cannot replace WIGOS because the overlap is too small. Joerg will prioritise reviewing it.

## Invitees and attendance

### Team

| Name | Role / Affiliation | GitHub | Present |
|---|---|---|---|
| Joerg Klausen | Chair | | ✅ |
| Anna Milan | WMO Secretariat | | ✅ |
| Gao Chen | NASA LaRC | | ✅ |
| Shuli Han | | | ✅ |
| Magali Krieger | OceanOps | | ❌ (apologies) |
| Paolo | | | ❌ |

### Guests/contributors

| Name | Role / Affiliation | GitHub | Present |
|---|---|---|---|
| Regina Yasmin | ET-EOSDE | | ✅ |
| Washington Otieno | Hydrology | | ✅ (joined late) |
| Morgan Silverman | NASA LaRC | | ✅ |
| Francisca | | | ❌ |
