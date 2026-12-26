# Historic Map Viewer

**Which roads in your town were already there two centuries ago?**

[Explore the map of Ireland](https://historicmapviewer.vercel.app)

![Central Dublin on the 1940–1942 War Office map, with clusters of nearby heritage records](docs/images/dublin-heritage.png)

*Dublin in an earlier build. Historical mapping courtesy of the [National Library of Scotland](https://maps.nls.uk/). Basemap © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and [CARTO](https://carto.com/attributions).*

Search for a townland in Irish or English. Pick one of six historic Ordnance Survey map series, then drag the divider across a familiar street. Switch on archaeology or architecture to find records near the features you spot. Open a record to see the original source.

A blank map can mean several things. The viewer distinguishes a layer still loading, a gap in coverage and a source that has failed. Shared links preserve the comparison so someone else can investigate the same place.

## Product

- Four comparison modes: Overlay, Swipe, Side-by-side, and Lens.
- Six NLS historical series from the 1830s to the 1940s.
- A 27-source, opt-in public heritage catalogue with six useful presets.
- Clustered point, route, and polygon evidence with exact cross-source deduplication and an official-source inspector.
- A complete evidence register with source, type, geometry, distance, grouping, provenance, and per-source health controls.
- Filtered GeoJSON and CSV view-snapshot exports that retain query scope, source identifiers, original links, and incomplete-source warnings.
- A visual atlas entry with six curated places, optional on-device geolocation, and three guided historical stories.
- Fast Irish/English townland autocomplete, recent searches, and explicit external place fallback.
- On-demand, confidently matched Wikipedia/Wikidata place context with per-image Wikimedia Commons licensing and a clear separation from mapped heritage evidence.
- Designed share links that preserve map, evidence, comparison, and story-step state, with deterministic 1200×630 social cards and curated historical map crops.
- Honest layer readiness: loading, partial coverage, unsupported zoom, outside coverage, and upstream failure are distinct states.

The visual direction is a quiet archival instrument: the map is the dominant plane, while a matte atlas frame, parchment inspector, restrained type, and an oxidised-green accent carry the interaction.

## Architecture

- React 19, TypeScript, Vite, and Leaflet 1.9.
- One persistent Leaflet runtime with dedicated basemap, historical, geometry, selection, and label panes.
- Comparison modes are presentation strategies around that runtime. Side-by-side creates a second synchronized map only while selected.
- Six-inch NLS tiles use a deterministic county-bounds resolver, bounded candidate fan-out, positive/negative caching, and black no-data pixel removal for correct county-edge compositing.
- A typed heritage registry describes provider, endpoint, geometry, fields, styling, zoom range, query limit, and attribution for every source.
- Queries are lazy, abortable, debounced, independently cached, and independently degraded.
- The evidence register uses browser-native list containment for large result sets and keeps every loaded record searchable and keyboard accessible.
- The mobile evidence inspector snaps between collapsed, half, and full states by drag or keyboard.
- Autocomplete uses a versioned local index generated from the Tailte Éireann National Placenames Gazetteer. The index is split into lazy initial-letter chunks and never delays the opening map.
- Submit-only external search uses browser-identified Nominatim first, with a cacheable Vercel/Photon fallback when the primary public service is unavailable.
- Guided stories are data definitions rather than bespoke pages: each step controls the map view, historical edition, comparison mode, evidence sources, editorial caption, provenance note, and deep link.
- Place context is user-triggered, abortable, edge-cached, and rejected when name/proximity confidence is weak; it never joins the map-move request fan-out.
- Share landing pages and social cards are derived from bounded URL/story metadata. They do not boot Leaflet or query live heritage providers.

MapGenie is deliberately excluded: its Tailte Éireann proxy services are restricted to the official viewer’s referrer and are not a public integration surface for this project.

## Public data

The catalogue combines:

- National Monuments Service SMR records, zones, thematic monument sets, monuments to visit, Norman settlements, and Community Monuments Fund projects.
- National Inventory of Architectural Heritage points and building footprints.
- Excavations.ie, Historic Graves, Irish Historic Towns Atlas, historic parks and gardens, and conservation areas.
- Wreck Inventory of Ireland, defence heritage, Martello towers, WWII lookout posts, and Éire signs.
- Workhouses, disused railways, canals, and navigable waterways.

Historical map tiles are provided by the National Library of Scotland. Basemaps come from OpenStreetMap and Esri's public tile services (CARTO's free raster basemaps now require an API key and were retired from the catalogue). Optional contextual summaries come from Wikipedia/Wikidata; any displayed image is attributed to its Wikimedia Commons author and item-specific licence. Every third-party source remains subject to its own licensing, uptime, and attribution requirements; this is an exploratory atlas, not a legal or statutory assessment.

The local townland index contains Tailte Éireann National Placenames Gazetteer data licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Regenerate the committed index with `pnpm build:places`; the script reads the public ArcGIS FeatureServer and records its source and licence in `public/data/places/manifest.json`.

## Local development

```bash
pnpm install
pnpm dev
```

The Vite dev server proxies `/api/*` to the production deployment so place context, external search fallback, and share routes work locally without the Vercel runtime.

Quality gates:

```bash
pnpm check             # unit/contract tests and production build
pnpm test:e2e          # deterministic desktop/mobile Chromium journeys
pnpm probe:sources     # live metadata + GeoJSON sample for all 27 sources
pnpm probe:tiles       # live representative checks for all six map series
pnpm build:places      # regenerate the licensed local townland index
pnpm budget            # enforce the 180 KB gzip initial-JS budget
pnpm smoke:production  # document, search, context, share route, and card smoke
pnpm check:all
```

## Repository shape

```text
api/                   Vercel search, context, share-page, and image functions
e2e/                   deterministic browser and accessibility journeys
scripts/               live public-data probes and placename index builder
src/data/              guided atlas stories and curated destinations
src/components/map/    persistent Leaflet runtime
src/config/            historical maps and typed heritage source registry
src/lib/               tile resolver, queries, sharing, and renderers
.github/workflows/     CI and weekly report-only upstream checks
```
