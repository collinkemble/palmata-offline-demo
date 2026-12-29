# Palmata Offline Demo (Northern Trail Outfitters)

A click-through demo of Palmata, rebuilt as real HTML/CSS. Text stays text and the layout is responsive. The demo brand Manta Footwear is replaced with Northern Trail Outfitters.

- `index.html`: hosted version (Heroku serves it at the app root).
- `offline/palmata-demo-offline.html`: single self-contained file. Double-click it to run with no internet connection.

## Presenting
Use → to advance and ← to step back. You can mix clicks and arrow keys. → on the last step starts over.

On the New Strategy form, click a field and press any key: the preset value types itself. Press a key again while it is typing to fill it instantly.

| # | Step | Reference |
|---|------|-----------|
| 1 | Reports (All Reports) | `reference/01-reports.png` |
| 2 | New Strategy (from + New Report) | `reference/02-new-strategy.png` |
| 3 | Brand typed | |
| 4 | Domain typed | |
| 5 | Strategy guidance typed | |
| 6 | Strategy overview (from Create strategy) | `reference/03-overview-1.png` – `03-overview-3.png` |
| 7 | Report plans, top plan selected (clicking any plan on the Overview opens this page scrolled to that plan) | `reference/04-report-plans-1.png`, `reference/04-report-plans-2.png` |
| 8 | Brand Perception report (from Create report): 3-second loader, then the report | `reference/05-brand-perception.png` |
| 9 | Filter panel opens | `reference/06-filters.png` |
| 10 | runner-community selected: report refreshes to the filtered view (pill, Clear, Filter 1) | `reference/07-filtered-runner-community.png` |
| 11 | Topics & Prompts (from the left menu) | `reference/08-topics-prompts.png` |
| 12 | Race-Day Footwear topic (click the top topic) | `reference/09-topic-race-day-1.png`, `-2.png` |
| 13 | Prompt detail: top lightweight race-day shoes (click the 2nd prompt) | `reference/10-prompt-detail-1.png`, `-2.png` |
| 14 | Actions (from the left menu) | `reference/11-actions-1.png` – `-3.png` |
| 15 | Action detail: Make NTO a credible option for long runs (click the 2nd action) | `reference/12-action-detail-1.png` – `-3.png` |

→ only scrolls when the next thing to click is out of view (for example, the Overview scrolls down to the report plan before it is clicked); otherwise pages stay where they are and you can scroll them yourself. Click the Palmata logo at any time to return to step 1.

## URLs
Each screen has its own address, so browser Back/Forward work and you can link straight to a screen:
`#new-strategy`, `#strategy-overview`, `#report-plans/<plan>` (e.g. `#report-plans/running-model-choice`), `#brand-perception`, `#topics-prompts`, `#topics-prompts/race-day-footwear`, `#topics-prompts/race-day-footwear/top-lightweight-race-day-shoes`, `#actions`, `#actions/make-nto-credible-long-runs`.

## Hosting (Heroku)
`server.js`, `package.json` and `Procfile` provide a tiny Node static server with no dependencies.
