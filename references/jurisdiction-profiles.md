# Jurisdiction Profiles & 6-Region Hierarchy Guide

## Core Methodology Rules

1. **Historical-time jurisdiction first:** Always map where a record was created and filed under the political, judicial, and ecclesiastical boundaries in force on the date of the event—never rely solely on modern borders.
2. **Separate civil and ecclesiastical/community tracks:** In many jurisdictions (Ireland, Quebec, Ontario, India, Scotland), religious parishes, dioceses, clans, or community registers do not align cleanly with civil registration districts, counties, or townships.
3. **Preserve literal strings:** Record `place_as_recorded` verbatim before normalizing into the 11 Master Jurisdiction fields (`assets/templates/jurisdiction-profile-template.md`).

## 11-Field Master Jurisdiction Schema

| Field | Purpose |
|---|---|
| `place_as_recorded` | Exact place string quoted from the consulted source |
| `date_range` | Span of years during which that jurisdiction mapping held |
| `country_or_sovereign_nation` | Sovereign nation, colony, or tribal confederacy at event date |
| `top_level_division` | State, Territory, Province, Presidency, or Nation |
| `intermediate_division` | County, Parish (LA), Borough (AK), District, Poor Law Union (PLU), Superintendent Registrar's District (SRD), Collectorate, or BIA Agency |
| `local_civil_unit` | Township, Civil Parish, Barony, District Electoral Division (DED), Municipality, Tehsil/Taluk/Mandal, or Reservation |
| `ecclesiastical_or_community_unit` | Catholic Parish (`Paroisse`), Church of Ireland / Scotland / England Parish, Temple/Pilgrimage Register, Band, or Clan |
| `micro_land_description` | Townland, Lot & Concession, Section-Township-Range, Metes & Bounds, Survey/Plot No. |
| `modern` | Present-day country, state/province, county, and municipality |
| `boundary_changes_noted` | Parent county/state splits, straddling Poor Law Unions, renamed towns |
| `primary_repositories` | Exact custodian archives, local offices, and online digital portals |

## Six-Region Hierarchy Mapping

| Region | Top-Level & Intermediate Units | Local Civil & Land Units | Ecclesiastical / Community Units |
|---|---|---|---|
| **United States** | State or Territory; County (Parish in LA, Borough/Census Area in AK) | Township, Town, City, Ward; Section-Township-Range or Metes & Bounds | Church Parish, Denominational Archive, Cemetery District |
| **Canada** | Province/Territory or former colony (Lower/Upper Canada); County, District, Census Division | Township, Parish (NB/QC), Municipality; Lot & Concession (ON), Sec-Twp-Rng (West) | Catholic Parish (`Paroisse`), Anglican/Presbyterian Parish, Registration District |
| **Ireland** | Province (Ulster, Munster, Leinster, Connacht); County, Poor Law Union (PLU), SRD (from 1864 civil) | Civil Parish, Barony, District Electoral Division (DED); Townland (smallest territorial unit) | Catholic Parish, Church of Ireland Parish, Presbyterian Congregation |
| **Scotland** | Historic County (Shire); Registration District (statutory from 1855), Sheriff Court District | Civil Parish, Burgh, Island, Estate | Church of Scotland (`Quoad Omnia` / `Quoad Sacra`), Free Church, Catholic Parish |
| **India** | Modern State/UT or pre-1947 Presidency / Princely State; District (Zila), Collectorate, Cantonment | Tehsil, Taluk, Mandal, Municipality, Revenue Village (`Mauza`), Survey/Plot No. | Colonial Diocese/Parish, Temple/Pilgrimage Register (`Panda`/`Bhat`), Mosque, Gurdwara, Gotra/Kula |
| **Native American (U.S.)** | Sovereign Tribal Nation / Confederacy & U.S. State/Territory; BIA Regional Office & BIA Agency | Reservation, Allotment District, Land Cession Area, Indian School/Hospital | Band, Clan, Township/Village, Tribal Enrollment Jurisdiction |

## Worked Irish Example (Fictional Illustrative Case)

**Case scenario:** Tracing *Patrick Brennan* and *Mary Brennan* (fictional research example) from an 1866 baptismal clue mentioning `"Ballymore, Co. Galway"`.

- `place_as_recorded`: `"Ballymore, Co. Galway"`
- `date_range`: `1840-1880`
- `country_or_sovereign_nation`: `Ireland (United Kingdom of Great Britain and Ireland)`
- `top_level_division`: `Province of Connacht`
- `intermediate_division`: `County Galway; Poor Law Union / SRD: Mountbellew or Ballinasloe (verify exact townland PLU)`
- `local_civil_unit`: `Ballymore Civil Parish; Barony of Killian / Ballymoe (disambiguate candidate townlands)`
- `ecclesiastical_or_community_unit`: `Catholic Parish of Ballygar / Killeroran & Ballymore (verify NLI parish map vs civil parish)`
- `micro_land_description`: `Townland of Ballymore`
- `modern`: `Ballymore, County Galway, Republic of Ireland`
- `boundary_changes_noted`: `Irish Catholic parishes frequently cross civil parish and county lines; Poor Law Unions regularly straddle county borders.`
- `primary_repositories`: `National Library of Ireland Catholic Parish Registers (registers.nli.ie), IrishGenealogy civil registration (from 1864), Griffith's Valuation (AskAboutIreland), National Archives of Ireland census (1901/1911)`
