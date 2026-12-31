# SlopePlan open data — ski-area graphs and places

This repository publishes the **derivative database** that the SlopePlan app ships for ski routing,
as required by the Open Database License (ODbL) 1.0, §4.6. It is updated with every app build that changes the data.

| Folder | Ski area | OpenSkiData snapshot | Pistes / lifts |
|---|---|---|---|
| `flachau/` | Snow Space Salzburg (Flachau · Wagrain · St. Johann-Alpendorf) and Shuttleberg Flachauwinkl-Kleinarl | osd-2026.11.10 | 391 / 57 |
| `mayrhofen/` | Mayrhofen (Penken · Ahorn · Horberg · Rastkogel · Eggalm) | osd-2026.11.10 | 473 / 48 |
| `ischgl/` | Silvretta Arena Ischgl / Samnaun | osd-2026.11.10 | 485 / 45 |
| `sella-ronda/` | Sella Ronda — the connected area of Val Gardena, Seiser Alm, Alta Badia, Arabba, Marmolada and Val di Fassa (Dolomiti Superski); downloadable in the app as a resort pack | osd-2026.11.11 | 1189 / 177 |
| `st-anton/` | St. Anton am Arlberg — the connected Ski Arlberg area (St. Anton · St. Christoph · Stuben · Zürs · Lech · Warth-Schröcken); downloadable in the app as a resort pack | osd-2026.11.13 | 1017 / 84 |
| `val-thorens/` | Les 3 Vallées (Val Thorens · Orelle · Les Menuires · Saint-Martin-de-Belleville · Méribel · Courchevel · La Tania · Brides-les-Bains); downloadable in the app as a resort pack | osd-2026.12.22 | 1832 / 157 |
| `la-plagne/` | La Plagne and Champagny (Paradiski); downloadable in the app as a resort pack | osd-2026.11.22 | 578 / 70 |
| `saalbach/` | Saalbach Hinterglemm — the Skicircus (Saalbach · Hinterglemm · Leogang · Fieberbrunn); downloadable in the app as a resort pack | osd-2026.11.24 | 697 / 77 |
| `cervinia/` | Breuil-Cervinia — the Matterhorn Ski Paradise (Cervinia · Valtournenche · Zermatt; IT + CH); downloadable in the app as a resort pack | osd-2026.11.27 | 553 / 58 |
| `kitzbuehel/` | Kitzbühel — KitzSki (Kitzbühel · Kirchberg · Jochberg · Pass Thurn); downloadable in the app as a resort pack | osd-2026.11.30 | 486 / 59 |
| `tignes/` | Tignes – Val d'Isère (Tignes Le Lac · Val Claret · Les Brévières · Val d'Isère · La Daille · Le Fornet); downloadable in the app as a resort pack | osd-2026.11.30 | 604 / 79 |
| `evasion/` | Évasion Mont-Blanc — Megève · Saint-Gervais · Combloux · La Giettaz (the connected part); downloadable in the app as a resort pack | osd-2026.11.30 | 591 / 76 |
| `zell/` | Zell am See — Schmittenhöhe (Zell am See · Schüttdorf · Schmitten); downloadable in the app as a resort pack | osd-2026.11.30 | 210 / 27 |
| `les-arcs/` | Les Arcs — Arc 1600 · 1800 · 2000 · Bourg-Saint-Maurice · Villaroger · Peisey-Vallandry (Paradiski, without La Plagne); downloadable in the app as a resort pack | osd-2026.11.30 | 793 / 59 |
| `alpe-dhuez/` | Alpe d'Huez Grand Domaine — Alpe d'Huez · Huez · Vaujany · Oz-en-Oisans · Villard-Reculas · Auris; downloadable in the app as a resort pack | osd-2026.11.30 | 637 / 71 |
| `avoriaz/` | Les Portes du Soleil (Avoriaz · Morzine · Les Gets · Châtel · Morgins · Champéry · Les Crosets · Torgon; FR + CH); downloadable in the app as a resort pack | osd-2026.12.31 | 1307 / 161 |
| `soelden/` | Sölden (Ötztal) — Sölden · Hochsölden; the Rettenbach and Tiefenbach glaciers are not part of it (no published ride-down from the glaciers to the villages); downloadable in the app as a resort pack | osd-2026.12.01 | 389 / 33 |
| `tonale/` | Passo Tonale — Pontedilegno-Tonale (Passo Tonale · Ponte di Legno · Temù · Sozzine, with the Presena glacier); downloadable in the app as a resort pack | osd-2026.12.06 | 201 / 27 |
| `grandvalira/` | Grandvalira, Andorra (Soldeu · El Tarter · Grau Roig · Pas de la Casa · Canillo · Encamp); downloadable in the app as a resort pack | osd-2026.12.22 | 512 / 73 |
| `campiglio/` | Madonna di Campiglio — Campiglio · Pinzolo · Folgarida · Marilleva · Daolasa; downloadable in the app as a resort pack | osd-2026.12.22 | 393 / 59 |
| `skiwelt/` | SkiWelt Wilder Kaiser – Brixental (Söll · Scheffau · Ellmau · Going · Brixen · Westendorf · Hopfgarten · Itter); downloadable in the app as a resort pack | osd-2026.12.23 | 825 / 74 |
| `kronplatz/` | Kronplatz – Plan de Corones (Reischach · St. Vigil · Olang · Percha · Piculin); downloadable in the app as a resort pack | osd-2026.12.23 | 271 / 28 |
| `serfaus/` | Serfaus-Fiss-Ladis (Serfaus · Fiss · Ladis); downloadable in the app as a resort pack | osd-2026.12.23 | 513 / 43 |
| `serre-chevalier/` | Serre Chevalier (Briançon · Chantemerle · Villeneuve · Le Monêtier); downloadable in the app as a resort pack | osd-2026.12.30 | 497 / 56 |
| `livigno/` | Livigno (Livigno Centre · San Rocco · Mottolino · Teola · Trepalle); downloadable in the app as a resort pack | osd-2026.12.24 | 289 / 32 |

| File | What it is |
|---|---|
| `<area>/terrain.json` | Ski-area graph: pistes (with piste numbers), lifts, connections, routing nodes, villages |
| `<area>/pois.json` | Places near the pistes (restaurants, huts, hotels, services, public toilets, first aid: defibrillators and mountain rescue) |
| `flachau/osm-g-link.json` | The G-Link Wagrain lift's ride-down flag, taken from OpenStreetMap |

## Sources and attribution

- **© OpenStreetMap contributors** — https://www.openstreetmap.org/copyright — data available under the ODbL.
- **OpenSkiData** (https://openskidata.org), which is itself derived from OpenStreetMap — ODbL.

## How it was derived

1. Pistes and lifts of each ski area were taken from the OpenSkiData export (runs and lifts GeoJSON), plus a few
   features OpenSkiData places only in an umbrella area (e.g. the Panorama Link gondola), each checked in OpenStreetMap.
   A piste is never easier than the `piste:difficulty` of any OpenStreetMap way it was made from (Overpass API).
2. Runs and lifts were split at shared points into a directed graph. Pistes run downhill and lifts run uphill. Lift
   stations, piste ends and junctions became nodes. Elevations come from open terrain data.
3. Village bases were attached to their nearest valley nodes. Short walking connections between nearby nodes that no
   mapped way confirms are marked `verified: false` (and listed in `review`); a person may mark one verified with its
   evidence (Flachau, 2026-11-10: two links, confirmed on the ground and on satellite imagery).
4. Places were taken from OpenStreetMap (Overpass API) within the ski area and linked to the nearest piste node.
5. Sella Ronda only: the member areas' runs and lifts plus the Dolomiti Superski umbrella's features inside a box, keeping
   the parts joined to Selva; OpenStreetMap `piste:type=connection` ways OpenSkiData leaves out (heights from Terrain
   Tiles where the extract has none); flat pieces (<= 5 m, <= 400 m) skied both ways; summer / sledging lifts left out. A piste whose name matches one of
   Dolomiti Superski's own slopes (Open Data Hub, CC0) nearby is made as hard as the operator's colour, never easier.

Lift **status** and **operating hours** are not part of this database. The app uses published operating hours entered
by hand (with their source and date), or labelled simulated data.

## Licence

This database is made available under the **Open Database License (ODbL) 1.0**; see [LICENSE](LICENSE).
Any rights in individual contents of the database are licensed under the Database Contents License.

If you publicly use this database, a derivative of it, or a work produced from it, you must attribute
"© OpenStreetMap contributors, OpenSkiData", keep it open under the ODbL, and offer any derivative database
under the ODbL.

Generated 2026-11-10 (app data as of SlopePlan main 51fc72c).
