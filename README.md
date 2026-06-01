# SplitSG — Singapore Bill Splitter

A single-file static web app for splitting Singapore-style makan bills with service charge, GST/tax, tips, rounding, and browser-only recent split history.

## What is included

- `index.html` — the full app, including HTML, CSS, and JavaScript.
- `netlify.toml` — minimal Netlify static-site configuration.

## Features

- Calculate from subtotal before service/GST, or reverse-calculate from the final amount on the receipt.
- Editable service charge and GST/tax rates.
- Optional tip or adjustment.
- Equal per-person split.
- Optional rounding to nearest $0.05, $0.10, or $1.
- Copyable summary.
- Last five splits saved locally in the browser.
- No backend, no build step, no external dependencies.

## Deploy on Netlify

### Option A: Drag-and-drop

1. Open Netlify Drop while logged in.
2. Drag this project folder into the drop zone.
3. Netlify will publish the static files.

### Option B: Git-connected continuous deployment

1. Create a new GitHub repository.
2. Upload or push these files to the repository root.
3. In Netlify, create a new project from that Git repository.
4. Build command: leave blank.
5. Publish directory: `.`
6. Deploy.

## Local preview

Open `index.html` directly in a browser, or run a simple static server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
