# GIS

Geographic information systems and products with maps as a main function: layers, own geodata, analysis, routes, printing. Storage, coordinates, geolocation and topology: `data/spatial`. Drawing and speed of charts and maps: `features/data-visualization`. Shared rules: `features/general-rules`, *Regulated areas*.

## Clarify first

- For whom and in which countries the map is **shown**, because law and borders depend on it.
- Required accuracy, and what happens if it is not reached. A map for orientation is something else than one for building, surveying or navigation.
- Reference systems, sources of data with licence and update interval, use without a network, number of objects and requests (costs).

## Layers and data

- Every layer has: source, licence, date, accuracy, reference system, responsible person, update interval. **The map shows source and date.**
- Describe data with a standard (ISO 19115 or its profile in the country, STAC for satellite pictures), so that it can be found and judged.
- Raw data remains unchanged. Every processing step is a program that can be repeated, not work by hand.
- **Import:** show reference system and position on a map before accepting. A missing system is asked for, never guessed. Check shapes, encoding, units and doubles; give a list of refused objects.
- **Export:** GeoPackage or GeoJSON, with reference system, licence and source in it. Shapefile only on demand.
- Interfaces by the open standards of the OGC (OGC API Features, Tiles, Maps; WMS and WFS for existing systems), not own inventions.

## Map

- Large amounts as vector tiles or calculated on the server, not as one complete file. PMTiles or an own tile server avoids dependence and costs.
- **Tiles must not reveal** what the user may not see: check rights on the server for every tile and every query, also for number and extent. Do not put protected layers into a public store.
- Details appear by scale. Below the accuracy of the data, further enlarging is limited or marked, because it pretends accuracy.
- Comparing areas needs a projection with true areas; Web Mercator enlarges the north. Totals per area as a share, not as an absolute number.
- Colours, legend, scale, north arrow and sources also when printing and exporting. Each map has an alternative as a list or table (`main/ui`).
- **Editing:** snapping, undo, protection against simultaneous changes (`data/transactions`), history of the shape with author, and check of the topology before saving.
- Work without a network: state of the data is visible, changes are transferred later, conflicts are shown and not silently overwritten.

## Analysis and routes

- Each result names data, date, method and accuracy. Areas and distances on the ellipsoid or in a suitable projection (`data/spatial`).
- Uncertainty is carried along: a point near a border is "near the border", not simply inside.
- **Routes** are proposals. Height, weight, tunnels, hazardous goods, closures and season need special data. For emergency services, shipping and aviation, only certified data and systems.
- Heights: state the reference (ellipsoid or sea level); the difference can be more than 50 metres.
- Results of automatic recognition from pictures are proposals with a stated error rate.

## Ready components

| Component | Licence | Remark |
|---|---|---|
| **MapLibre GL**, Leaflet, OpenLayers | BSD | First choice in the browser |
| Mapbox GL JS from version 2 | Proprietary | Account and fee |
| **GDAL**, PROJ, GEOS | MIT; GEOS: LGPL | Convert and calculate. Optional parts of GDAL have other licences |
| PostGIS | GPL | `data/spatial` |
| GeoServer, QGIS Server | GPL | As a separate program, ask (`business/legal`, *Licenses*) |
| MapServer, pg_tileserv, Martin | Permissive | Check the exact version |
| Valhalla, OSRM | MIT, BSD-2 | Routes on the own server |

- Programs that read geodata formats are a frequent target: read foreign files in an isolated process with limits.

## Legal aspects

### Everywhere

| Subject | What matters |
|---|---|
| **Rights to data** | Maps, databases, aerial pictures and addresses are protected. **Tracing from a foreign map is copying.** Every source has its licence in `business/legal`, *Licenses* |
| **OpenStreetMap (ODbL)** | Name the source visibly. A changed or mixed **database** that is made public comes under the same licence: keep own data in separate layers, and ask before mixing |
| **Commercial map services** | Conditions often forbid storing, tracing, own databases from results, use with other maps, and use in vehicles. Coordinates from geocoding are often included |
| **Personal data** | Position, movement, plots with owners, house fronts and high-resolution pictures can be personal (`security/data-protection`; `data/spatial`, *Geolocation*) |
| **Borders and names** | Several countries punish a different representation. **The user decides for each country** which one is shown; the program can do several. The agent does not choose it silently |
| **Security** | Publishing exact data on military areas, energy, water and other critical infrastructure can be forbidden, even if it was collected legally |
| **Surveying** | Official surveying and statements about plot borders are often reserved for licensed offices. Notice: "not suitable for legally binding determination of borders" |
| **Drones and aerial pictures** | Permission for the flight, forbidden zones, protection of people shown, in some countries permission before publishing |
| **Liability** | State accuracy and purpose at the map, not only in the terms. This does not exclude liability for gross mistakes |

### Standard cases by region

| Region | What matters |
|---|---|
| **USA** | Data of federal authorities is mostly free of copyright, that of states and counties not always. Exact position is sensitive data in many state laws; passing large amounts to certain countries is limited (`security/data-protection`, *Western hemisphere*). Surveyors have licences by state. Export control for some special software |
| **EU** | Open data by INSPIRE and the list of *high-value datasets*, with the licence of each authority. Own protection of databases. Position by the GDPR, reading it from the device only with consent. Drones by common rules |
| **India** | Guidelines since 2021: data more accurate than 1 m (horizontal) and 3 m (vertical) only by Indian companies and stored in the country, foreign ones use it through interfaces. Borders as shown by the Survey of India |
| **China** | **Strictest case.** Surveying and publishing maps need a licence, usually with a Chinese partner; approval number on the map; shifted coordinates (GCJ-02) from licensed services are obligatory; storage in the country; own conversion back is forbidden. Collecting positions with an app can already count as surveying |
| **Middle East** | UAE: resolution of 2025 on geographic information (collecting, publishing, import and export). Saudi Arabia: licence of the authority for surveying. Permits for drones and pictures of facilities. Disputed borders and names, for example of the Gulf: decision of the user |
| **Russia** | Maps that contradict the official view of the territory can be treated as extremist material: check the text of the law. State secrets for exact data of certain objects, permits for aerial pictures, own reference systems for state tasks |
| **Japan** | Survey Act: copying or using results of the official survey can need the approval of the authority (GSI) or of the municipality, with the source named. Official names and borders for disputed islands |
| **South Korea** | **Export of map data more exact than 1:25,000 needs permission** (first large permission in February 2026, with conditions such as processing in the country and hidden security facilities). Services using the position of people need a report or registration by the law on location information |
| **Africa** | National mapping authority and licence for surveyors in each country; official data often old, expensive or missing: state the date. Strict permits for drones and surveying in several countries, for example Egypt and Morocco. Disputed areas: decision of the user |

In areas of conflict, publishing positions and current pictures can be forbidden and endanger people.

### Upcoming changes

No change with a fixed date is known (December 2026). Check in every legal audit: conditions and prices of the used map services, and the rules for exact map data and its export in the countries of use, above all South Korea, India and the UAE, where they changed recently.

## Tests

- Known points and distances from official sources in every reference system used, with the permitted deviation.
- 180th meridian, poles, axis order, empty and very complicated shapes.
- Rights: a user without the right receives neither the tile nor the object nor its number.
- Largest expected layer on a weak telephone and with a slow network.
