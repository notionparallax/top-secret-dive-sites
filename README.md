# Top secret dive sites

A fictional list of dive sites, used to show that Subsurface can read dive sites
from more than one source. **None of these sites are real.** Please don't
dive them, and please don't copy them anywhere.

The list is one GeoJSON FeatureCollection, `sites.geojson`, in the same shape
as the OpenStreetMap extract at
[notionparallax/osm-dive-data](https://github.com/notionparallax/osm-dive-data):
one feature per line, OSM-style tags under `properties.tags`, and a top-level
`source` that names the list (`top-secret`), so a link to one of these sites
is stored as `top-secret:site/1`.

To add it in Subsurface: Preferences, Dive sites, Add, then

- Address: `https://github.com/notionparallax/top-secret-dive-sites.git`
- Branch: `main`
- File: `sites.geojson`
