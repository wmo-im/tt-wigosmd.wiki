## Date/Time

- Thursday 15 September 2026, 12h00 – 13h30 UTC
- Online (MS Teams)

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
- AOB: next meeting — 21 October

## Summary

Jörg opened with an update on WMDR2 and the ongoing discussion around standard ownership and the role of TT-WIGOSMD. Gao walked through a use-case-by-use-case comparison of how well the current schema handles real WDC records (e.g. WDCGG greenhouse-gas data, A-Gauge/OceanOps stations), concluding that gaps remain on both sides and that this comparison work should continue and expand. Team updates from ET-WTR/TT-WOT, ET-EOSDE, OceanOps, and HMEI were not discussed. Anna gave a Secretariat update on two items in fast-track review (a WIGOS code territory-name alignment and a notation fix) and a proposed amendment shortening the fast-track national-focal-point review period from two months to one. The team then went through submitted hydrology code proposals, with Jörg cautioning against duplicating observed properties (e.g. water temperature, water pH, water depth) that already exist under other code lists elsewhere, favoring instead using WMDR2's new observed-properties table as the consolidation point. A proposal to add "snow water equivalent" as a synonym for an existing term ([Issue 675](https://github.com/wmo-im/wmds/issues/675)) was also discussed. The meeting closed with a call for volunteers to pick up open GitHub issues and confirmation of the next meeting date.

## Notes (DRAFT)

- Joerg opened the meeting with an update on the status of WMDR2 and expressed concerns about ownership of the standard, the role of TT-WIGOSMD, and how the current model doesn't cover many use cases.
  - Discussions with Tom Kralidis on alignment are ongoing.
  - Open question raised to the group: who owns the WIGOS metadata model and standard, and who else should have a say and with what authority?
- Gao presented a working comparison of use cases against the current schema (via GitHub issues, with a Gemini-generated gap assessment for each), including real WDC examples (Cape Grim/OSCAR Surface, WDCGG greenhouse-gas data, an A-Gauge case). Conclusion: gaps exist on both sides (old and new schema), not just one; he plans to add more use cases and real-record examples to this analysis.
- Updates from other teams (ET-WTR/TT-WOT, ET-EOSDE, OceanOps, HMEI Observing Methods): not discussed.
- Anna explained there is an INFCOM/EC proposal to shorten the duration of NFP review for fast-track approval — from two months to at least one month — to allow more/faster amendment cycles (up to two–three per cycle).
  - Two WIGOS code amendments are currently out for NFP fast-track review (until early/mid-November): a territory-name alignment with the UN database, and a notation fix.
- Plan for a consolidated observed properties code list (from multiple observed variable code lists):
  - Anna will create placeholders for WMDR2 codes in ci.codes.wmo.int (experimental tag), development tracked at https://github.com/wmo-im/wmdr2-codes.
  - Approach agreed: start consolidating low-hanging fruit first, strike items off the old lists as they're migrated, to show visible progress.
  - Jörg flagged that some hydrology proposals (water temperature, water pH, water depth) risk duplicating properties that already exist in other code lists under different contexts, and urged using these as test cases for defining observed properties in WMDR2 rather than adding them to WMDR1 lists.
  - Snow water equivalent ([Issue 675](https://github.com/wmo-im/wmds/issues/675)): proposal to add "also known as SWE" to the existing definition; discussion on whether this needs a broader synonym note.
- Next meeting confirmed for 21 October (Wednesday afternoon).
- The team reviewed the following new proposals:
  - https://github.com/wmo-im/wmds/issues/679
  - https://github.com/wmo-im/wmds/issues/676
  - https://github.com/wmo-im/wmds/issues/677
  - https://github.com/wmo-im/wmds/issues/675
- Jörg asked Han Shuli and Magali to self-assign to one or two open issues each, review them, and propose solutions to bring back to the next meeting.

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