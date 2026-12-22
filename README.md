# New Caledonia — OpenStreetMap places and cities

The named places and the cities of **New Caledonia** (NC), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 20,699 places in 2 part(s) of this repository
- 615 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 1,140 transport stops and 40 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **23 towns** and 590 smaller settlements, 615 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Koné | city | -21.0608 | 164.8619 |
| Nouméa | city | -22.2745 | 166.4424 |
| Boulouparis | town | -21.8630 | 166.0510 |
| Canala | town | -21.5204 | 165.9650 |
| Dumbéa | town | -22.1677 | 166.4580 |
| Fayaoué | town | -20.6507 | 166.5358 |
| Heo (St. Joseph) | town | -20.4509 | 166.5961 |
| Hienghène | town | -20.6894 | 164.9440 |
| Houaïlou | town | -21.2787 | 165.6270 |
| Hunete | town | -20.7630 | 167.0939 |
| Kaala-Gomen | town | -20.6679 | 164.3960 |
| Kouaoua | town | -21.3962 | 165.8285 |
| Koumac | town | -20.5614 | 164.2812 |
| La Foa | town | -21.7097 | 165.8259 |
| Mont-Dore | town | -22.2265 | 166.5255 |
| Ouégoa | town | -20.3450 | 164.4388 |
| Païta | town | -22.1312 | 166.3679 |
| Poindimié | town | -20.9369 | 165.3343 |
| Poro | town | -21.3010 | 165.7098 |
| Pouembout | town | -21.1217 | 164.8966 |
| Poum | town | -20.2316 | 164.0299 |
| Pouébo | town | -20.3908 | 164.5779 |
| Poya | town | -21.3463 | 165.1591 |
| Thio | town | -21.6116 | 166.2156 |
| Voh | town | -20.9500 | 164.6872 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
