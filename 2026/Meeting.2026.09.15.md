## Date/Time

- Thursday 15 September 2026 12h - 13h30 UTC
- online

## Agenda

- Open (Joerg) (10')
- Secretariat updates (Anna) (5')
- Updates from other teams as relevant (15' max)
  - ET-WTR/TT-WOT (Thinesh) 
  - ET-EOSDE (Regina)
  - OceanOps (Magali)
  - HMEI Observing Methods (Jitze/Aki)
- Proposals for hydrological codes
- Plan for a consolidated observed properties code list (from multiple observed variable code lists)
- AOB: next meeting
   - 21 October

## Notes
- Jörg opened by flagging continued concerns about ownership of the WIGOS Metadata Standard (WMDR2): the ad hoc team working on a JSON/MVP transition under the OSCAR Surface renewal has, in his view, produced a schema that is semantically too thin, and he is still trying to align this with Tom Kralidis. Gao walked through a use-case-by-use-case comparison (aided by a Gemini-based gap assessment) of how well the current schema handles real WDC records (e.g. WDCGG greenhouse-gas data, A-Gauge/OceanOps stations), concluding that neither schema fully covers all use cases and that this comparison work should continue and expand. 
- None of the invited team updates (ET-WTR/TT-WOT, ET-EOSDE, OceanOps, HMEI) were delivered — Regina and the hydrology/HMEI representatives were not present. 
- Anna gave a Secretariat update on two items in fast-track review (a WIGOS code territory-name alignment and a notation fix) and a proposed amendment shortening the Fast Track national-focal-point review period from two months to one. 
- Joerg explained the plan for a consolidated observed properties code list (from multiple observed variable code lists). Anna will create placeholders for WMDR2 codes in https://ci.codes.wmo.int (dev site), development is in the https://github.com/wmo-im/wmdr2-codes repository.
- The team then went through some of the submitted hydrology code proposals, with Jörg cautioning against duplicating observed properties (e.g. water temperature, water pH, water depth) that already exist under other code lists elsewhere, favoring instead using WMDR2's new observed-properties table as the consolidation point.See notes in the comments of the issues below. 
  - https://github.com/wmo-im/wmds/issues/675
  - https://github.com/wmo-im/wmds/issues/679
  - https://github.com/wmo-im/wmds/issues/676
  - https://github.com/wmo-im/wmds/issues/677

- The meeting closed with a call for volunteers to pick up open GitHub issues and confirmation of the next meeting date.

## Invitees and attendance

### Team

|Name | Country/Affiliation | GitHub handle | Attendance |
|---|---|---|---|
|Jörg KLAUSEN (Chair)|Switzerland|[@joergklausen](https://github.com/joergklausen)|X| 
|Lance BRAASCH|USA|[@lancebraasch](https://github.com/lancebraasch)||
|Gao CHEN|USA|[@gaochen-larc](https://github.com/gaochen-larc)|X|
|Shuli HAN|China|[@hansl2022](https://github.com/hansl2022)|X|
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
|Washington OTIENO|WMO Secretariat / Hydrology|||
|Thinesh SORNALINGAM|Canada / ET-WTR|||
|Franziska Stürzl|MeteoSwiss / Oscar Surface|[@fstuerzl](https://github.com/orgs/fstuerzl)||
|Jitze VAN DER MEULEN|KNMI / MINT editorial board|[@meulenvd](https://github.com/orgs/meulenvd)||
|Ran ZHANG|WMO Secretariat / Cryosphere|---||
|Kruno PREMEC|WMO Secretariat / ET-EOSDE|---||
|Belen Martin MIGUEZ|WMO / GCOS|||
|Champika GALLAGE|WMO / Ocean|@champikagallage||
|Narelle VAN DER WEL|WMO Secretariat / Cryosphere|||

