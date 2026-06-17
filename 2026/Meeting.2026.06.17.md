## Date/Time

- Thursday 17 June 2026 12h - 13h30 UTC
- online

## Agenda (draft)

- Open (Joerg) (10')
- Secretariat updates (Anna) (5') (fast-track status)
- Updates from other teams as relevant (15' max)
  - ET-WTR/TT-WOT (Thinesh) 
  - ET-EOSDE (Regina)
  - OceanOps (Magali)
- Review the fast-track 2026-2 issues on the [project board](https://github.com/orgs/wmo-im/projects/55)
   - #667 [1-01-04 Observed variable - measurand (outer space) -- Ionosonde ontology from GION](https://github.com/wmo-im/wmds/issues/667)
   - #672 [Cardinality of GeopositioningMethodType](https://github.com/wmo-im/wmds/issues/672)
- New hydro proposals for potential inclusion FT2026-2
   - [1-01-05 Water Depth - New](https://github.com/wmo-im/wmds/issues/684)
   - [1-01-05 Water pH - new](https://github.com/wmo-im/wmds/issues/679)
   - [1-01-05 Water Temperature - New](https://github.com/wmo-im/wmds/issues/678)
- Other hydro amendments proposed (if there is time to review)
  - [1-01-01 Duration of precipitation - request for description](https://github.com/wmo-im/wmds/issues/675)
  - [1-01-01 intensity of precipitation - add description](https://github.com/wmo-im/wmds/issues/676)
  - [1-01-05 Water equivalent of snow cover -  update definition](https://github.com/wmo-im/wmds/issues/677)
  - [1-01-01 actual evaporation - amendment](https://github.com/wmo-im/wmds/issues/680)
  - [1-01-05 Soil moisture - update definition](https://github.com/wmo-im/wmds/issues/681)
  - [1-01-05 Water Level - update definition](https://github.com/wmo-im/wmds/issues/682)
  - [1-01-05 Stream level - update definition](https://github.com/wmo-im/wmds/issues/683)
  - [1-01-05 Stream Discharge - update definition](https://github.com/wmo-im/wmds/issues/685)

- WMDR2 (Joerg)
  - WMDR2 plan
  - UML model overview
  - [Element 3-02 "Territory of origin of data" should be re-considered](https://github.com/wmo-im/wmdr2/issues/11)

- AOB: next meeting
   - 16 July - cancelled
   - 20 August - tenatively keep

https://github.com/wmo-im/tt-wigosmd/wiki/Meeting.2026.06.17 notes:

## Notes

- Joerg opened the meeting with a welcome to all. 
- Anna explained that the FT2026-1 was approved and released. The team decided to cancel the July meeting.
- Joerg explained that there are duplicate notations across different registries (~ about 10 codes) - Anna will research
- Updates from other teams
  - (Luis) ET-WTR met recently in May and they touched upon the territory issue and were informed of the WMDR2 progress
  - (Washington) Nothing new to report from TT-WOT (?)
  - (Regina) - ET-EOSDE met on 7th of June and they expressed interest in WMDR2 and the potential impact on observational equipment (Joerg) the webinar was really useful, especially regarding the RRR process
  - (Magali) happy that the new programs are approved and added to OSCAR/Surface
  - (Gao) trying to push ET-ACQM (atmospheric composition quality measurement - a GAW team) to use WIGOS Codes in the data quality documentation
- The team discussed the following FT2026-2 proposals (see notes in issue comments)
   - #667 [1-01-04 Observed variable - measurand (outer space) -- Ionosonde ontology from GION](https://github.com/wmo-im/wmds/issues/667)
   - #672 [Cardinality of GeopositioningMethodType](https://github.com/wmo-im/wmds/issues/672)
- Washington briefly introduced the Hydro proposals 

- Joerg talked about the progress of WMDR2 and demonstrated the UML, some bullets below 
  - it will be JSON, OGC API records
  - starts with facility, can be a part of facility set; a facility hosts observations as a time series/collection; a collection has deployments; reporting (for shared data) is attached to the observation collection; 
  - in observation class, there is observedGeometry, observedProperty and observedDomain (may change)
  - schedule has a new aggregation 
  - all are invited to review: https://github.com/wmo-im/wmdr2-devt
- Joerg briefly introduced this issue on [Element 3-02 "Territory of origin of data" should be re-considered](https://github.com/wmo-im/wmdr2/issues/11)
  - Joerg believes that this team is technical and cannot solve political problems, furthermore, searching and filtering by Territory is a primary use case. 
  - (Luis) This comes from last Congress and INFOM-3 requested SC-IMT to address this issue, one non-controversial area is Antartica. (Joerg) This should be addressed in the application level, not the metadata standard and TT-WOT should address it. But the team has not had a chance to weigh in their opinions. (Luis) TT-WOT recommends removing the element from the standard. 
  - Anna/Joerg to write an email to the team to solicit for responses. 


## Invitees and attendance

### Team

|Name | Country/Affiliation | GitHub handle | Attendance |
|---|---|---|---|
|Jörg KLAUSEN (Chair)|Switzerland|[@joergklausen](https://github.com/joergklausen)|X| 
|Lance BRAASCH|USA|[@lancebraasch](https://github.com/lancebraasch)||
|Gao CHEN|USA|[@gaochen-larc](https://github.com/gaochen-larc)|X|
|Shuli HAN|China|[@hansl2022](https://github.com/hansl2022)|X|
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
|Regina Yasmin|ET-EOSDE coordinator| [@reginayasmin](https://github.com/orgs/reginayasmin)|X|
|Mathieu BELBEOCH|OceanOPS / WMO|||
|Dave BERRY|WMO Secretariat/climate/information management/NetCDF|||
|Johanna KORHONEN|WMO Secretariat / Hydrology|||
|Samantha LINNERTS|South Africa / ET-WTR|||
|Luis NUNES|WMO Secretariat / ET-WTR||X|
|Washington OTIENO|WMO Secretariat / Hydrology||X|
|Thinesh SORNALINGAM|Canada / ET-WTR|||
|Franziska Stürzl|MeteoSwiss / Oscar Surface|[@fstuerzl](https://github.com/orgs/fstuerzl)||
|Jitze VAN DER MEULEN|KNMI / MINT editorial board|[@meulenvd](https://github.com/orgs/meulenvd)||
|Ran ZHANG|WMO Secretariat / Cryosphere|---||
|Kruno PREMEC|WMO Secretariat / ET-EOSDE|---||
|Belen Martin MIGUEZ|WMO / GCOS|||
|Champika GALLAGE|WMO / Ocean|@champikagallage||
|Narelle VAN DER WEL|WMO Secretariat / Cryosphere|||

