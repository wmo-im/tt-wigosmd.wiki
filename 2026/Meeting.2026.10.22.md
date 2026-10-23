## Date/Time

- Thursday 22 October 2026, 12h00 – 13h30 UTC
- Online (MS Teams)

## Agenda

- Open (Joerg) (10')
- Secretariat updates (Anna) (5')
- Discuss hydro proposals (as time permits while Washington is attending)
  - [1-01-01 Duration of precipitation- request for description](https://github.com/wmo-im/wmds/issues/675)
  - [1-01-01 intensity of precipitation - add description](https://github.com/wmo-im/wmds/issues/676)
  - [1-01-05 Water equivalent of snow cover - update definition](https://github.com/wmo-im/wmds/issues/677)
  - [1-01-05 Water Temperature - New](https://github.com/wmo-im/wmds/issues/678)
  - [1-01-05 Water pH - new](https://github.com/wmo-im/wmds/issues/679)
  - [1-01-01 actual evaporation - amendment](https://github.com/wmo-im/wmds/issues/680)
  - [1-01-05 Soil moisture - update definition](https://github.com/wmo-im/wmds/issues/681)
  - [1-01-05 Water Level - update definition](https://github.com/wmo-im/wmds/issues/682)
  - [1-01-05 Stream level - update definition](https://github.com/wmo-im/wmds/issues/683)
  - [1-01-05 Water Depth - New](https://github.com/wmo-im/wmds/issues/684)
  - [1-01-05 Stream Discharge - update definition](https://github.com/wmo-im/wmds/issues/685)
- Review new proposals
  - [Adding code to data quality/uncertainty of measurement](https://github.com/wmo-im/wmds/issues/698) (Gao)
  - [Inclusion of FM301 data profile in codes registry](https://github.com/wmo-im/wmds/issues/694)
  - [5-04 Instrument Operating Status](https://github.com/wmo-im/wmds/issues)
- Other issues
  - [consider changing numerical notations to human readable](https://github.com/wmo-im/wmds/issues/687)
  - [Clean up master branch](https://github.com/wmo-im/wmds/issues/660)
  - [fix repository cloning errors](https://github.com/wmo-im/wmds/issues/695)
- Updates from other teams as relevant (15' max)
  - ET-WTR/TT-WOT (Thinesh)
  - ET-EOSDE (Regina)
  - OceanOps (Magali)
  - HMEI Observing Methods (Jitze/Aki)
- AOB: next meeting — 19 November (TBC)

## Notes (DRAFT)

### TECO Amsterdam Update

<Jörg Klausen> reported on participation in the TECO conference in Amsterdam, held alongside the WMO exhibition and private-sector engagement activities.

Key points:

- TECO provided opportunities for discussions with instrument manufacturers and the wider meteorological technology community.
- A WMDR2 poster was presented.
- Interest in WMDR2 was expressed by a representative from Sweden, who asked when WMDR2 would be finalized so that it could be adopted operationally.
- Discussions were held with <Albert Fischer> regarding climate metadata and the potential for greater support of metadata standardization activities.
- Discussions were also held regarding the First Mile Standard and its relationship to WIGOS metadata.

### First Mile Standard and CF Naming Conventions

A discussion was held regarding the WMO First Mile Standard.

Key points:

- The First Mile Standard currently proposes to use CF naming conventions to describe observed properties.
- Concern was expressed that this creates a separate metadata approach within WMO rather than building upon existing WIGOS metadata standards.
- The group agreed that alignment between the First Mile team and the TT-WIGOSMD team would be beneficial.
- Members were encouraged to discuss the issue with their Permanent Representatives (PRs) ahead of INFCOM-4.
- The group agreed that WMO should seek a consistent approach for describing observed properties across standards wherever practical.

### Fast Track 2026-2
- The focal point review period for Fast Track 2026-2 ends on **6 November 2026**.
- Assuming no requests for further changes are received, the release should be completed before the next TT-WIGOSMD meeting.

### Repository Cleanup Activities

<Anna Milan> highlighted a pull request opened by Tom to simplify and clean up the repository structure.

Key points:

- Duplicate table structures currently exist in both `tables` and `tables_EN`.
- The unused and obsolete content is being removed.
- Scripts are being updated as part of the cleanup effort.
- Following the merge, the `tables` directory will become the authoritative location for table maintenance.
- Team members were encouraged to review the pull request before it is merged.

### The team reviewed the folloowing hydrological variable proposals
(see notes in issue comments)
 - [1-01-01 Duration of precipitation- request for description (675)](https://github.com/wmo-im/wmds/issues/675)
 - [1-01-01 intensity of precipitation - add description](https://github.com/wmo-im/wmds/issues/676)
 - [1-01-05 Water equivalent of snow cover - update definition](https://github.com/wmo-im/wmds/issues/677)
 - [1-01-05 Water Temperature - New](https://github.com/wmo-im/wmds/issues/678)
 
 ### COB
 - The next meeting will be on 1 December 2026 12 UTC

## Invitees and attendance

### Team
* Jörg Klausen
* Gao Chen
* Shuli Han

### Guests/contributors
* Jitze van der Meulen
* Washington Otieno
* Morgan Silverman
