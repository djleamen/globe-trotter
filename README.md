# Globe Trotter

A visited-places map with a bucket list. Mark countries, regions and cities as visited, and tick off the places you still want to see. It's plain JavaScript with no build step and no account: your data stays in your browser.

![Globe Trotter with three countries visited and six on the bucket list](docs/screenshot.png)

## Run it

```bash
python3 -m http.server
```

Open <http://localhost:8000>. The app loads its map data with `fetch`, so opening `index.html` directly from disk doesn't work.

## Use it

- **Switch detail level** with the Countries, Regions and Cities tabs. Each level keeps its own visited set and bucket list.
- **Click** a place to mark it visited. **Alt+click** (or right-click) adds it to the bucket list.
- **Search** to add a place to the bucket list and zoom to it.
- **Scroll or drag** to zoom and pan. The Cities view shows more cities as you zoom in.
- **Export** saves everything to `globe-trotter.json`. **Import** loads it back, and **Reset** clears it.

Progress is saved in `localStorage`, so it belongs to one browser. Use Export and Import to move it.

## How it's built

| Path | What it does |
|---|---|
| `index.html`, `styles.css` | Page layout and styling |
| `app.js` | Map drawing, search, bucket list, storage |
| `data/countries.topo.json` | 242 countries, loaded at startup |
| `data/regions.topo.json` | 4,596 states, provinces and regions, loaded when you first open Regions |
| `data/cities.json` | 7,342 cities, loaded when you first open Cities |
| `data/cities.raw.json` | Larger source file for the cities. The app doesn't load it |
| `vendor/` | Local copies of D3 7 and topojson-client 3, so there's no CDN dependency |
