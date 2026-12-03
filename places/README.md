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
```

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
file stays small enough for a phone to load on demand.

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

**Phase 1 today: 6 cities captured, 1,200 places** (Lisbon, Porto, Madrid,
Barcelona, Paris, Berlin). The remaining 41 European cities are `pending`.

## How to add a city

```bash
node mirror/scripts/fetch-city-places.mjs lisbon porto      # network, one Overpass POST per city
node mirror/scripts/build-places-dataset.mjs                # offline, rebuilds the tree
node tests/osm-places-dataset.mjs                           # the contract check
```

The capture is a **1.2 km disk around the city's point** with at most 200 named
places, tried against three public Overpass hosts with a naming User-Agent. That
is a pilot's shape, not a city's: full-city coverage needs tiled captures (each
tile is one Overpass answer) and is the per-city work of the next pass. The file
records `radiusMeters`, so no client can mistake a disk for a city.

## Where it is published

With the icon catalogue, in **<https://github.com/Civic-Perks/civic-perks-osm-data>** (`places/`).
`node scripts/publish-osm-data.mjs` in the app repository refreshes it.

## Licence

The data is © OpenStreetMap contributors, **ODbL-1.0**, read through the Overpass
API. Every file repeats the licence and the attribution; a client that draws
these places must keep the attribution visible, exactly as the map already does.
This dataset is a copy, not a fork: corrections belong in OpenStreetMap.
