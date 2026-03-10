# HOSQ Projects 2025 — Mapping

Interactive force-directed graph of HOSQ 2025 projects, built from `hosq_projects_mapping_database.xlsx`.

## Regenerating data

1. Extract the Excel file so the script can read the sheet XML:
   ```bash
   cd "/path/to/hosq 2025 projects mapping"
   unzip -o hosq_projects_mapping_database.xlsx -d _xlsx_extract
   ```
2. Run the conversion script:
   ```bash
   python3 scripts/xlsx_to_data_json.py
   ```
   This writes `projects-mapping/data.json` from the **Graph_Nodes** and **Graph_Edges** sheets.

## Running locally

Open `index.html` in a browser (via a local server if needed so `data.json` loads). No build step.

## Deploy

Upload the contents of `projects-mapping/` to your host (e.g. Netlify, Cloudflare Pages). If you use `_headers.txt`, copy it to `_headers` or configure your host to send `Content-Security-Policy: frame-ancestors *` so the page can be embedded in iframes.

In `tilda-embed-code.html`, replace `YOUR-DEPLOY-URL` with your live URL before pasting into Tilda.

## Design

Same look and behaviour as the reference artists mapping: dark theme, Lexend font, filters (stream, format, node type), search, zoom/pan, click-to-focus, and fullscreen. Data is project-centric: nodes are projects/series and entities (streams, formats, places, organizations, people); links come from the Excel Graph_Edges sheet.
