# Coffee Dial-In Tracker

A personal, mobile-first web app for logging espresso and pour-over brews and getting the next adjustment from taste feedback.

- **One file:** `index.html` with inline CSS and JS. No build step, no framework.
- **Data stays in the browser** (IndexedDB, falling back to localStorage). Nothing is sent to a server.
- **Backup:** Settings → Backup & move data → export/import JSON.

## Features

- **Brew:** log espresso (dose, yield, shot time, pre-infusion) or pour-over (dose, water, bloom, total time). Rate strength and extraction on 5-point scales. The form pre-fills from your last brew of that bean with the suggested change applied and highlighted.
- **Tuning suggestions:** one primary change sized by severity, one alternative, and a plain-English reason. Uses the standard brew-chart / espresso-compass rules. "Dialed in" brews become the bean's best recipe.
- **Beans:** roast, started and finished dates, brew history, best recipe, rating trend.
- **History:** filter by method and bean; edit or delete brews.
- **Tracker:** brews and coffee over time, espresso vs pour-over split, beans used vs coffee made, per-bean bag usage.
- **Grind:** measure grind size and distribution and compare grinders.
  - **In-app photos:** take or pick photos of grounds on a reference (3×3 in sticky note, printable marker sheet, A4/Letter paper, or a custom rectangle). Analysis runs in the browser: corner detection, perspective correction, lighting flattening, particle segmentation. Photos are not stored, only the measurements.
  - **Imports:** particle CSVs from [coffeegrindsize](https://github.com/jgagneastro/coffeegrindsize) or [coffee-grind-size-analyzer](https://github.com/jantielens/coffee-grind-size-analyzer), or typed-in sizes.
  - **Stats:** volume-weighted D10/D50/D90, span, fines and boulders, distribution charts (compare up to 3 checks).
  - **Size curves and converter:** fits setting→µm per grinder (optionally anchored to a published reference model) and converts a setting to the equivalent on your other grinders. Switching grinders on a brew converts the grind automatically.
- **Cups:** a standalone habit-style log of espresso (blue), pour-over (red) and tea (green). Buttons add drinks to today; tap any past day in the 30/60-day calendar to edit it. 90/360 days show a dot grid. Tracks the current and best streak of days without espresso or pour-over (tea and today count as coffee-free). Its data is separate from brews and is included in export/import.
- **Settings:** grinders (step size, direction, optional reference model), brewers, °F/°C, default recipes, export/import.

## Editing the tuning rules

All suggestion amounts live in `TUNING_RULES` near the top of the script. Pour-over volume uses `POUROVER_RETENTION_G_PER_G` (default 2 g of water held per gram of grounds).

## Hosting

Any static host works. For Cloudflare Pages, connect this repo with no build command and the output directory set to `/`.

Data is tied to the site's exact address. Export before moving to a new domain, then import on the new one.

## Credits

- Grinder reference curves: [Grist](https://github.com/soyboycore/grist) (MIT).
- Example distributions: [Coffee Grind Distribution database](https://github.com/Coffee-Grind-Distribution/coffee-grind-distribution) (Apache-2.0).
- Photo method and test photos: [coffee-grind-size-analyzer](https://github.com/jantielens/coffee-grind-size-analyzer) (MIT); CSV format from [coffeegrindsize](https://github.com/jgagneastro/coffeegrindsize).
