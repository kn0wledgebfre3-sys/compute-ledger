# Weekly pulls, 2026-12-21

Nothing in this pull request changes the ledger's tables. Each item needs a person to read it against its document (the two-reading rule in CONTRIBUTING.md) and then edit the transcription named below; CI rebuilds everything from there.

## EPA emissions inventory: datacenter facilities new to the ledger or changed: 0

File: `nei/nei_changes.csv`. Match each facility to a permit (site address, registration number in the name), then add it to sites/metered/va_nei_transcribed.csv (Virginia) or sites/metered/us_nei_transcribed.csv with a row in us_nei_facilities.csv (other states; see us_nei_notes.md).

## Irish annual environmental reports not yet read (first reading attached): 0

File: `ie_aer/ie_aer_first_reading.csv`. Open each PDF and check every value against Table 3 and Table 5 before adding the row to sites/metered/ireland_aer_transcribed.csv.

## Benchmarking rows new to the ledger or changed: 84

File: `benchmarking/benchmarking_changes.csv`. Drop telephone exchanges and mixed buildings unless named datacenters; append the rest to sites/metered/benchmarking_transcribed.csv.

## Watched pages: new items: 3

File: `watch/watch_new.csv`. Follow the action column for each item.

## Failures

- nei: 2020 IA: Could not reach https://data.epa.gov/dmapservice/nei.vw_facility_summaries_2020/state_abbr/equals/IA/naics_code/equals/518210/pollutant_type/equals/CAP/1:5000/CSV: HTTPSConnectionPool(host='data.epa.gov', port=443): Read timed out. (read timeout=180)
- ie_aer: P1170-01 7c16b775-a4ce-4414-bd47-4a08b151fb0e: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=7c16b775-a4ce-4414-bd47-4a08b151fb0e&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1171-01 1e877ac9-2ef5-429c-ba36-3fb97e8ab82f: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=1e877ac9-2ef5-429c-ba36-3fb97e8ab82f&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1172-01 90c9996d-35b3-4493-b219-e5a8553654c0: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=90c9996d-35b3-4493-b219-e5a8553654c0&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1173-01 ad7f1139-4faf-4214-933f-896c128d7656: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=ad7f1139-4faf-4214-933f-896c128d7656&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1177-01 4a651a23-4b4b-4165-a2dd-f95fab22e6fe: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=4a651a23-4b4b-4165-a2dd-f95fab22e6fe&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1181-01 f4b11d36-f066-4ce6-8590-6a7b9b44233c: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=f4b11d36-f066-4ce6-8590-6a7b9b44233c&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1181-01 c7e72b7d-25e2-4c1b-aee8-d93231192de4: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=c7e72b7d-25e2-4c1b-aee8-d93231192de4&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1182-01 58bf4842-5b97-43cd-8bc4-e1cdd5b3278d: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=58bf4842-5b97-43cd-8bc4-e1cdd5b3278d&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1184-01 795fae8d-59a0-4f01-b2f4-c5ccf35c0e79: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=795fae8d-59a0-4f01-b2f4-c5ccf35c0e79&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1186-01 6b561918-9d96-4826-aa76-2adeb9342b12: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=6b561918-9d96-4826-aa76-2adeb9342b12&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1186-01 db1ef714-1f26-40a7-ac33-0a5a6e56b340: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=db1ef714-1f26-40a7-ac33-0a5a6e56b340&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1187-01 981477df-4508-47ea-aa73-de913da42807: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=981477df-4508-47ea-aa73-de913da42807&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1168-01 1a296728-03f9-4ad6-8a08-852704311cc1: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=1a296728-03f9-4ad6-8a08-852704311cc1&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1190-01 de822cad-7db2-43f0-a81e-013998ba874b: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=de822cad-7db2-43f0-a81e-013998ba874b&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1191-01 c5f43f21-2cbc-4425-a4b8-e68fbeca31f1: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=c5f43f21-2cbc-4425-a4b8-e68fbeca31f1&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1189-01 b9f8c203-dc89-4295-8589-92167adcde6a: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=b9f8c203-dc89-4295-8589-92167adcde6a&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1192-01 0c626d48-c258-4ec8-85a8-f259c460efe0: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=0c626d48-c258-4ec8-85a8-f259c460efe0&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1143-01 4d5fefe0-c5a5-48ef-9900-247928221de3: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=4d5fefe0-c5a5-48ef-9900-247928221de3&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1204-01 6bada00e-8b66-4dde-bbee-0cad295d6f84: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=6bada00e-8b66-4dde-bbee-0cad295d6f84&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: P1113-02 747de7dc-958a-4257-9ff1-21d2f74ff3aa: https://data.epa.ie/leap/api/v1/Document/listbylicenceidfiltered?licence_id=747de7dc-958a-4257-9ff1-21d2f74ff3aa&classification=Annual%20Environmental%20Report returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Amazon Data Services: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Amazon%20Data%20Services returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Microsoft Ireland: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Microsoft%20Ireland returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Equinix: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Equinix returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Google Ireland: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Google%20Ireland returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Runways Information: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Runways%20Information returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Vantage Data Centers: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Vantage%20Data%20Centers returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search EdgeConneX: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=EdgeConneX returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search K2 Strategic: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=K2%20Strategic returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search CyrusOne: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=CyrusOne returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Digital Netherlands: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Digital%20Netherlands returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Echelon: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Echelon returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Data Centre: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Data%20Centre returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- ie_aer: search Data Center: https://data.epa.ie/leap/api/v1/LicenceProfile/licenceprofilesearchlist?search_term=Data%20Center returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.
- benchmarking: Philadelphia: Philadelphia: ArcGIS error {'code': 400, 'message': 'Invalid URL', 'details': ['Invalid URL']}
- watch: va_deq_datacenter_permits: https://www.deq.virginia.gov/news-info/shortcuts/permits/air/issued-air-permits-for-data-centers returned HTTP 403 (access denied). The endpoint may now need a key, or blocks scripted access.

## Notes (not failures)

- nei: 2020 GA: the query returned an empty file (no rows); check by hand if a datacenter facility is expected there
- nei: 2020 AZ: the query returned an empty file (no rows); check by hand if a datacenter facility is expected there
- nei: 2020 WA: the query returned an empty file (no rows); check by hand if a datacenter facility is expected there
- nei: 2023 AZ: the query returned an empty file (no rows); check by hand if a datacenter facility is expected there
- nei: 2023 WA: the query returned an empty file (no rows); check by hand if a datacenter facility is expected there
- nei: 2026: not released by EPA yet (the 2026 view does not exist); checked again next week
- nei: 2029: not released by EPA yet (the 2029 view does not exist); checked again next week
