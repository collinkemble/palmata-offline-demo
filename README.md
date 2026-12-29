# Palmata Offline Demo (Northern Trail Outfitters)

A click-through demo of Palmata, rebuilt as real HTML/CSS. Text stays text and the layout is responsive. The demo brand Manta Footwear is replaced with Northern Trail Outfitters.

- `index.html`: hosted version (Heroku serves it at the app root).
- `offline/palmata-demo-offline.html`: single self-contained file. Double-click it to run with no internet connection.

## Presenting
Use → to advance and ← to step back. You can mix clicks and arrow keys. → on the last step starts over.

On the New Strategy form, click a field and press any key: the preset value types itself.

| # | Step | Reference |
|---|------|-----------|
| 1 | Reports (All Reports) | `reference/01-reports.png` |
| 2 | New Strategy (from + New Report) | `reference/02-new-strategy.png` |
| 3 | Brand typed | |
| 4 | Domain typed | |
| 5 | Strategy guidance typed | |

## Hosting (Heroku)
`server.js`, `package.json` and `Procfile` provide a tiny Node static server with no dependencies.
