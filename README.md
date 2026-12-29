# Digi Tools

Digi Tools is a collection of simple, privacy-focused browser utilities. Each tool runs directly on the user's device without sending processed data to a backend server.

## Included tools

- **QR Generator** — Create QR codes with custom colors, error correction, and downloadable high-resolution cards.
- **Random Number Generator** — Generate random integers within a custom range.
- **Pomodoro Timer** — Focus with customizable work and break sessions.
- **CSV Viewer & Converter** — View, search, and convert CSV files locally.

## Privacy

- No application backend or analytics.
- Local files are processed in the browser.
- Generated content remains on the user's device.
- The CSV URL loader requests public URLs directly from the browser and requires CORS permission.
- No uploaded or generated data is stored remotely.

## Running the tools

Open `index.html` in a browser to access the Digi Tools homepage. Individual tools can also be opened directly.

For the tool registry to load dynamically, serve this folder from a local web server. When opened with `file://`, the homepage uses its built-in fallback list.

## Adding a new tool

1. Add the new HTML tool file to this folder.
2. Add its details to `tools.json`:

```json
{
  "name": "Tool Name",
  "file": "tool-file.html",
  "description": "Short description of the tool.",
  "icon": "↗"
}
```

3. Add the same entry to the fallback list in `index.html` so it also appears when the homepage is opened directly from the file system.

## Design

The tools use a clean, flat, responsive interface with a shared blue accent theme and no unnecessary visual elements.
