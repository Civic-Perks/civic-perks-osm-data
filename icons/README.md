# Civic Perks — world OSM icons

Every feature OpenStreetMap maps is a key and a value: `amenity=restaurant`,
`shop=bakery`, `highway=bus_stop`. A map draws one icon per pair. This is that
list in JSON — **25 keys, 5,365 values, 215 icons** — built from the OSM tag
census (Taginfo) and the Maki icon set of the OSM standard style.

```
osm-icons-full.json     the complete census in one file (25 keys, 89,982 values, 16 MB)
osm-icons.json          the list a map draws, in one file (25 keys, 5,365 values, 1.1 MB)
index.json              counts and the file of every kind
groups/<key>.json       one key: every value with its count, description and icon
maki.json               the icon vocabulary (names only; Maki is CC0)
source/                 the cached answers this tree was built from
```

## A record

```json
{
  "value": "restaurant",
  "count": 691203,
  "fraction": 0.0718,
  "inWiki": true,
  "description": "A place where people eat meals.",
  "icon": "restaurant",
  "match": "name"
}
```

`match` says how the icon was chosen, and nothing more than that:

| `match` | Meaning |
| --- | --- |
| `name` | the value's own name is a Maki icon's name (`bakery` → `bakery`) |
| `alias` | the name after a plural or suffix was removed is an icon (`doctors` → `doctor`) |
| `group` | the key's own fallback icon (`shop=bakery` with no bakery icon → `shop`) |
| `fallback` | the last resort, `marker` |

A client that needs a different icon only has to change the mapping; the counts,
the fractions and the descriptions are the data.

## How far it reaches

Each key is read from Taginfo in count order, up to four pages of 500, and a
value is kept only when the world uses it at least **25** times. That is why a
kind says `"truncated": true` with its real `total`: a phone cannot load 25,000
sport values, and the tail is rare or misspelt. `index.json` counts the kept
values, the native icons and the vocabulary, so the coverage is never implied.

## Rebuild

```bash
node mirror/scripts/build-osm-icons.mjs          # the floor-25 list + groups/
node mirror/scripts/build-osm-icons.mjs --full   # osm-icons-full.json, every value, no floor
node tests/osm-icons.mjs                         # offline contract check, both cuts
```

The full cut is one file and nothing else: it never rewrites the loadable tree,
so a complete rebuild cannot bloat a phone's city client.

The cached answers live in `source/`, so a rebuild without network reproduces
the same tree; delete a cache file to re-read that key.

## Where it is published

With the places tree, in **<https://github.com/Civic-Perks/civic-perks-osm-data>** (`icons/`),
readable from `raw.githubusercontent.com` without the app. `node scripts/publish-osm-data.mjs` in the
app repository refreshes it.

## Licence

Tag data © OpenStreetMap contributors, **ODbL-1.0**, read from Taginfo. Icons
from [Maki](https://github.com/mapbox/maki), **CC0-1.0**. Every file repeats both
lines; a map that draws these icons keeps the OpenStreetMap attribution visible,
as Civic Perks already does.
