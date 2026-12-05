# Civic Perks — world places dataset

The named places of OpenStreetMap, cut so that **any** client can load one file
at a time: the world, then a continent, then a country, then a city. It is the
place layer a Civic Perks map draws — cafés, shops, pharmacies, banks, parks,
clinics, workshops — with the tags a place card shows.

This tree is built offline from the mirror's city list and from captures taken
city by city. A city without a capture is **`pending`** with zero places: the
tree never invents what it has not read.

```
index.json                 counts, phases, every continent and city file
phase-order.json           the order the world is filled in
continents/<id>.json       one continent: its countries, their counts
countries/<ISO>.json       one country: its cities, their counts
cities/<id>.json           one city: its places
source/<id>.json           the raw capture a city file is built from
cells/<band>/<cell>.json   one 0.01° box: the places a map reads around a street
cells/index.json           the cells' totals and the rule they follow
```

A city is cut into parts that carry no position, so a phone near a street cannot ask a city file
for "the shops around me". `cells/` is the same named places re-cut by the 0.01° box they stand in,
built by `node mirror/scripts/build-place-cells.mjs` and published as `osm-cells/` in the data
repository. The same build cuts a published country extract into the same grid (`--country PT`), so
a country's places are answered by a cell like any other; `shared/osm-country-cells.js` states the
one difference between the row shapes (a settlement's `village` becomes `place/village`). The tree
is sharded one folder per degree of latitude (`n41/`, `s35/`) so no folder holds the world, and it
is build output: `.gitignore` keeps the files out of this repository and only `index.json` is kept.
A place
row is `[id, lat, lon, name, kind]`, and a file never carries a phone, an
address or a website. Each file is under one megabyte; the densest 900 places of a cell are kept.

## What a city file holds

```json
{
  "schema": "civic-perks.osm-places/city/1",
  "id": "lisbon",
  "names": { "en": "Lisbon", "pt": "Lisboa" },
  "continent": "europe",
  "country": { "code": "PT", "names": { "en": "Portugal" } },
  "point": { "lat": 38.70804, "lon": -9.13902 },
  "status": "captured",
  "at": "2026-12-03T21:39:35.000Z",
  "radiusMeters": 1200,
  "source": "OpenStreetMap via Overpass API",
  "license": "ODbL-1.0",
  "attribution": "© OpenStreetMap contributors",
  "count": 200,
  "places": [
    {
      "id": "node/1194934441",
      "lat": 38.714659,
      "lon": -9.144858,
      "kind": "amenity/restaurant",
      "name": "100 Maneiras",
      "tags": {
        "name": "100 Maneiras",
        "amenity": "restaurant",
        "website": "https://www.restaurante100maneiras.com"
      }
    }
  ]
}
```

Only the tags a card can show are kept (`name`, the kind key, `addr:*`,
`opening_hours`, `phone`/`contact:phone`, `website`/`contact:website`), so a city
file stays small enough for a phone to load on demand. A city still too big for
that is written as numbered parts of 1 MB under `cities/<id>/<n>.json`, and its
own file carries `parts` and `partCount` instead of `places` — Seoul, at 116,349
places, is a 1.8 KB record and 28 parts. `mirror/scripts/lib/city-parts.mjs`
decides the split, and the dataset check refuses a part over the limit.

Every file under `places/` is at most 1 MB. A raw capture — the record of one
read of a city, in `source/<id>.json` — is split the same way when its places
do not fit: `source/<id>/<n>.json` holds the places, and the record keeps the
polygon, box, tiles and count. `mirror/scripts/lib/source-parts.mjs` decides it,
`mirror/scripts/split-source-captures.mjs` rewrites older captures, and the
fetch script writes a new one through the same module.


## The phases

| Phase | Continent | Cities in the tree |
| --- | --- | --- |
| 1 | Europe | 47 |
| 2 | Middle East | — (folded into Asia by the mirror's continent cut) |
| 3 | Africa | 24 |
| 4 | India | — (folded into Asia) |
| 5 | Asia | 56 |
| 6 | Russia | — (folded into Europe/Asia) |
| 7 | South America | 13 |
| 8 | North America | 20 |
| 9 | Australia and Oceania | 10 |
| 10 | Islands and places outside those continents | — |

The mirror's continent cut has six files, so the sub-phases the author named
(Middle East, India, Russia) are filled from the continent that contains them and
keep their place in `phase-order.json`; a country's own file is the unit that
gets captured, whatever phase it belongs to.

**Today: all 170 cities of the mirror's world list are captured — 950,988 places**, seventy-three of
them at city bounds (Seoul 116,349, Paris 54,989, Osaka 47,117, Tehran 39,620, Buenos Aires 35,955,
Bengaluru 34,959, Taipei 34,824, Singapore 29,233, Dhaka 26,255, Barcelona 24,117, Kyoto 24,045,
Milan 23,361, Baghdad 21,751, Delhi 21,380, Lisbon 17,994, Kuala Lumpur 17,130, Tashkent 14,534,
Kathmandu 14,256, Zürich 14,086, Tbilisi 12,915, Dublin 12,044, Vancouver 11,567, Mumbai 11,543,
Kampala 10,218, Yerevan 9,369, Montevideo 9,213, Chennai 9,170, Accra 8,439, Manila 8,349,
Yangon 8,252, Tallinn 8,120, Abu Dhabi 8,081, Florence 7,967, Baku 7,556, Guatemala City 7,376,
Brussels 7,210, Lahore 7,199, Hong Kong 7,182, Santo Domingo 7,107, Sydney 7,045, Dakar 6,834,
Naples 6,516, Recife 6,441, Tirana 6,025, Melbourne 5,947, Venice 5,784, Casablanca 5,589,
Ljubljana 5,351, Phnom Penh 5,259, San Juan 5,125, Geneva 4,744, Porto 4,710, Islamabad 4,669,
Astana 4,632, Luxembourg 4,536, Doha 4,223, Tel Aviv 3,523, Skopje 3,392, Colombo 3,345,
Vientiane 3,252, Jerusalem 3,106, Sarajevo 3,078, Marrakesh 2,974, Kolkata 2,859, Miami 2,754,
Beirut 2,735, Maputo 2,425, Kigali 2,048, Nicosia 1,800, Adelaide 1,749, Monaco 831, Valletta 555,
Muscat 54 — 924,742 places inside their own boundaries) and the rest as 1.2 km disks (Asia 21 cities /
5,639 places, Europe 27 / 7,800, South America 10 / 2,866, Africa 17 / 4,178, North America 15 /
4,448, Oceania 7 / 1,315). India's five cities are all read as their own shapes: 79,911 places. A city
that has not been read yet would still be written `pending` with zero places; none is.

## How to add a city

```bash
node mirror/scripts/fetch-city-places.mjs lisbon porto      # network, one Overpass POST per city
node mirror/scripts/build-places-dataset.mjs                # offline, rebuilds the tree
node tests/osm-places-dataset.mjs                           # the contract check
```

The capture is a **1.2 km disk around the city's point** with at most 300 named
places, tried against three public Overpass hosts with a naming User-Agent. That
is a pilot's shape, not a city's: full-city coverage needs tiled captures (each
tile is one Overpass answer) and is the per-city work of the next pass. The file
records `radiusMeters`, so no client can mistake a disk for a city.

## A city that is the city, read in pieces

`mirror/scripts/fetch-cities-bbox.mjs` reads the city's administrative boundary and captures the
places inside its box, so a file can say "the city" instead of "a 1.2 km disk around it". Public
Overpass instances are often at capacity, so the tool is built for that:

```bash
node mirror/scripts/fetch-cities-bbox.mjs --force --tiles 6 lisbon   # one piece
node mirror/scripts/fetch-cities-bbox.mjs --tiles 8 lisbon           # resume
```

One run reads at most `--tiles` tiles (4 by default) and saves the boundary, the tile list and every
place kept in `mirror/places/.jobs/<city>.json` after each tile; the source file is written only when
the last tile is done. Each attempt is bounded (75 s per host, `OVERPASS_ATTEMPT_MS`) and named on
stderr, so one hanging host cannot own a run. `.jobs/` is working state and is never published.

Tiles are ordered by distance from the city point, so a short run reads the city a person means
first — without that, Monaco's eight-tile start was all sea and the French shore. Seventy-three cities
have been read this way, each finished start-to-finish over several bounded runs. The batch of
2026-12-04 read twenty-six in one night: Barcelona (12 tiles, 24,117 places), Milan (15, 23,361),
Buenos Aires (15, 35,955), Paris (9, 54,989), Dublin (15, 12,044), Vancouver (12, 11,567), Kampala
(13, 10,218), Zürich (11, 14,086), Accra (16, 8,439), Florence (10, 7,967), Guatemala City (14, 7,376),
Brussels (8, 7,210), Santo Domingo (7, 7,107), Sydney (4, 7,045), Dakar (9, 6,834), Naples (13, 6,516),
Recife (16, 6,441), Tirana (6, 6,025), Melbourne (4, 5,947), Casablanca (16, 5,589), San Juan (10, 5,125),
Skopje (13, 3,392), Sarajevo (10, 3,078), Marrakesh (16, 2,974), Miami (10, 2,754) and Adelaide
(1, 1,749). Earlier cities: Lahore (95 tiles),
Singapore (83), Dhaka (81), Delhi (78), Astana (69), Islamabad (61), Yangon (54), Kyoto (49),
Baghdad (49), Tehran (44), Abu Dhabi (42), Seoul (41), Tashkent (40), Vientiane (37), Bengaluru (36),
Tbilisi (36), Phnom Penh (36), Maputo (30), Doha (22), Osaka (20), Taipei (20), Yerevan (20), Baku (15),
Kuala Lumpur (14), Hong Kong (11), Manila (10), Jerusalem (9), Tel Aviv (7), Colombo (6), Beirut (3),
Nicosia (2), Muscat (1) and Porto (1). The next city starts with `--tiles` and continues from the
next queued tile.

What a job has read is a list of tile indices (`mirror/scripts/lib/tile-queue.mjs`), never a
subtraction from the queue's length: a requeued tile would be counted as one read twice, and a queue
that lost an entry would leave a tile unread while the job reported itself finished.

For a whole continent, use the batch tool: it asks for several cities' disks in
one query and splits the answer locally by distance, falling back to one city at
a time when a dense group is too heavy for the public servers.

```bash
node mirror/scripts/fetch-cities-batch.mjs --continent europe
```

## Where it is published

With the icon catalogue, in **<https://github.com/Civic-Perks/civic-perks-osm-data>** (`places/`).
`node scripts/publish-osm-data.mjs` in the app repository refreshes it.

## Licence

The data is © OpenStreetMap contributors, **ODbL-1.0**, read through the Overpass
API. Every file repeats the licence and the attribution; a client that draws
these places must keep the attribution visible, exactly as the map already does.
This dataset is a copy, not a fork: corrections belong in OpenStreetMap.
