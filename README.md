# Civic Perks — OSM data

The datasets behind the Civic Perks map, published so anyone can read them without the app,
without an API key and without a build step.

```
icons/     the world's OSM features as icons — 25 keys, 5,365 values in the loadable cut,
           89,982 values in the complete census, each with a Maki icon
places/    the world's OSM places cut for loading — index → continent → country → city,
           with the cities captured so far and every unread city marked pending
```

## Read it

| What | File |
| --- | --- |
| The icon list a map draws (1.1 MB) | `icons/osm-icons.json` |
| The complete icon census (16 MB) | `icons/osm-icons-full.json` |
| One icon kind, loadable on a phone | `icons/groups/<key>.json` |
| The places index | `places/index.json` |
| One continent / country / city | `places/continents/<id>.json`, `places/countries/<ISO>.json`, `places/cities/<id>.json` |

```bash
curl -s https://raw.githubusercontent.com/Civic-Perks/civic-perks-osm-data/main/icons/index.json
curl -s https://raw.githubusercontent.com/Civic-Perks/civic-perks-osm-data/main/places/index.json
```

## Build it

Both trees are built in the app repository (`mirror/scripts/build-osm-icons.mjs`,
`mirror/scripts/build-places-dataset.mjs`) and checked offline there
(`tests/osm-icons.mjs`, `tests/osm-places-dataset.mjs`); this repository holds the output.

## Licence

Place and tag data © OpenStreetMap contributors, **ODbL-1.0**, read through the Overpass API and
Taginfo. Icons from [Maki](https://github.com/mapbox/maki), **CC0-1.0**. Every file repeats the lines
it travels with. A map that uses this data keeps the OpenStreetMap attribution visible; corrections
belong in OpenStreetMap, not here.
