# Spatial

Places, shapes and distances on the earth or in a plan: geolocation, spatial data, topology. Showing them on maps: `features/data-visualization`.

## General rules

### Coordinates

- **Every shape has a stated reference system** (EPSG number). Exchange and storage of places: WGS 84, `EPSG:4326`. Never calculate with numbers from different systems.
- **Order of the axes is the most frequent mistake.** GeoJSON (RFC 7946), PostGIS and most databases: **longitude, latitude.** Many map services, GPS notations and people: latitude, longitude. Name fields `longitude` and `latitude`, never `x`, `y` or `coord1`, and convert in one place.
- Check the range (−180 to 180, −90 to 90) and refuse `0, 0` if it cannot be meant.
- Degrees are not a distance: one degree of longitude is about 111 km at the equator and 0 at the pole. Measure on the ellipsoid (`geography`, geodesic functions) or in a local projection in metres. **NEVER** measure in Web Mercator (`EPSG:3857`): it is only for display.
- Six decimal places are about 10 cm. More pretend an accuracy that does not exist. Store the accuracy of the measurement too.
- Special cases to test: the 180th meridian, poles, shapes with holes, empty shapes.

### Geolocation

- **Position is sensitive personal data:** a few points identify a person, their home and habits (`security/data-protection`). Ask at the moment of use, prefer the approximate position, and store as coarsely and briefly as the purpose permits. Position in the background only with the user's decision.
- **From the IP address** only the country is fairly reliable, the city often wrong; VPN and mobile networks mislead. Never as proof for rights, law or prices alone. Prefer a database on the own server to a request to a foreign service.
- Position from the device can be forged. Where it matters (attendance, prices), check plausibility.
- **Addresses to coordinates** (*geocoding*): a paid or limited service. Terms often forbid storing the results: check it. Store the original address, result, quality and source. Use the free public server of OpenStreetMap only within its rules.
- Time zone comes from the place with the IANA database, not from the longitude.
- Map data has licences: OpenStreetMap (ODbL) demands naming the source and, for changed databases, sharing (`business/legal`, *Licenses*): ask before mixing it with own data.

### Shapes and queries

- Shapes are valid (closed, no self-crossing) and checked **when stored.** Repairing changes the shape: show it to the user or refuse.
- A spatial index is always present. Search first by surrounding box with the index, then exactly.
- "Nearest" is a query with a limit through the index, not calculating the distance to all rows.
- Simplified shapes for display are derived copies. Calculation uses the original.
- Limit foreign shapes: number of points, size of the file, area. Read GML and KML with the rules for XML (`data/files`); shapefiles need the `.prj` file and have old limits: prefer GeoPackage or GeoJSON, for large amounts GeoParquet.
- Many points by area: fixed cells such as H3, S2 or geohash as an additional column. Cells near a border: include the neighbours.
- Borders of countries are disputed: the source and representation are decided by the user, by country.

### Topology

Neighbouring areas and lines that belong together (parcels, districts, rooms, road networks) share their borders.

- State the rules: no gaps, no overlaps, lines meet at common points, each area lies in exactly one higher one. A program checks them after each import and each change.
- **Compare with a tolerance** that is fixed in the project file, because coordinates are rounded. Snap points to a grid once, at the beginning.
- A common border is stored once, or changed for all neighbours in one transaction. Simplify neighbouring areas together, otherwise gaps appear.
- Who is connected with whom, independent of the shape: `data/graph`, *Topology of networks*.

## PostGIS

- **Licence GPL-2.0 or later:** an extension of the database server, a separate program in the sense of `business/legal`, *Licenses*: ask, and record the approval.
- `geography(Point, 4326)` for places in the whole world and distances in metres; `geometry` with a suitable projection for exact work in one region.
- Always give type and SRID: `geometry(MultiPolygon, 25832)`. Index `GIST`; for very large, ordered tables `BRIN`.
- `ST_DWithin(a, b, metres)` instead of `ST_Distance(a, b) < metres`, because only the first uses the index. Nearest: `ORDER BY position <-> point LIMIT n`.
- `ST_MakePoint(longitude, latitude)`. `CHECK (ST_IsValid(shape))`.
- `ST_Transform` on a column prevents the use of its index: transform the constant or create an index on the expression.
- Shared borders: `ST_CoverageInvalidEdges`, `ST_CoverageSimplify`, or the extension `postgis_topology` if topology is the core. Routes: `pgRouting` (GPL).

## MySQL/MariaDB

- `SPATIAL INDEX` needs `NOT NULL` and, in MySQL 8 and later, a column with a fixed `SRID`; without it the index is not used.
- **MySQL expects latitude first for SRID 4326** in WKT, other than PostGIS. State the order explicitly (`'axis-order=long-lat'`). MariaDB behaves differently and ignores the SRID in calculations: test both.
- `ST_Distance_Sphere` calculates on a sphere, with an error of up to about 0.5 %.

## Others

| System | Remember |
|---|---|
| **MongoDB** | GeoJSON with a `2dsphere` index, longitude first; `$geoNear` as the first step |
| **Elasticsearch, OpenSearch, Solr** | `geo_point` accepts several notations with **different order**: text is `latitude,longitude`, an array is `[longitude, latitude]`. Use an object with names |
| **Valkey** | `GEOADD` (longitude first), `GEOSEARCH`; accuracy limited, only points |
| **SQLite** | SpatiaLite, or R*Tree for simple boxes |
| **Android, iOS** | Position through the platform; calculation of the distance with its functions, not an own formula |
