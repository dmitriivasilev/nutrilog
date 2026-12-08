# NutriLog

A small phone app for logging what you cook and eat by weight, with nutrition
charts, body measurements and Excel export. It works offline and has no server
or account. Your data stays on your phone.

**Open the app:** https://dmitriivasilev.github.io/nutrilog/

> **About the authorship.** This app was written by **Claude**, an AI model made
> by Anthropic. The first version came from a conversation on claude.ai, and all
> later work was done with Claude Code. Dmitrii Vasilev came up with the idea,
> decided what it should do, tested it and maintains the repository. Claude
> wrote the code and this README.

## Features

- **Log by raw weight.** Pick an ingredient, enter the grams and how much of it
  you ate (e.g. 70% of a stew). Autocomplete shows matches that start with what
  you typed first. Your most-used foods appear as one-tap buttons.
- **Batches.** Cook once (a stew, a cake) and eat it over several days. Each
  time, log the % of the whole batch you ate. A batch disappears when it's
  finished, or you can throw away the rest. Each open batch shows a small bar with its
  carbs / protein / fat energy split, in the chart's colours. If you edit the recipe later, the
  portions you already logged update to match. The app remembers each dish:
  when you cook it again, tap it under **Cook again** (or type its name) to fill
  in last time's ingredients and weights.
- **Jokers.** For a meal out or anything you didn't weigh: a note and an
  optional calorie guess. The day is marked as not fully tracked.
- **Your own food database.** Values per 100 g raw, with any nutrients you want
  (calories, macros, vitamins and so on). Decimals work with `.` or `,`.
- **Body & day.** Weight, waist, sleep and resting heart rate, plus low / medium
  / high ratings for activity, energy, hunger and mood. Every field is optional.
- **Daily targets** for any nutrient, shown as progress bars and as a target
  line on the charts.
- **Trends.**
  - The main chart shows calories as a stack split by carbs / protein / fat,
    with joker guesses on top, a strip of daily activity markers, and a
    body-weight panel with a 7-day average and weekly rate of change.
  - Line charts for waist, resting HR, sleep and any nutrient (e.g. B12).
  - Day / week / month / year scales over any period, with tap-for-details
    tooltips.
- **Export.** Excel (ingredients × days and nutrients × days) or CSV, in
  international or European number format.
- **Backup & restore** as a single JSON file, e.g. to a cloud drive. The app
  reminds you weekly.
- **Delete by day or period**, e.g. to clear out test data.
- Works offline after the first visit, can be installed on the home screen,
  and follows the light / dark system setting.

## Install on your phone

1. Open the link above in your phone's browser.
2. **Android (Chrome):** ⋮ menu → **Add to Home screen** / **Install app**.
   **iPhone (Safari):** Share → **Add to Home Screen**.
3. From then on, open NutriLog from the home-screen icon. On iPhone, the
   installed app keeps its data separately from Safari tabs.

Updates arrive automatically: the next time you open the app online, it loads
the new version. Your data isn't touched.

## Your data

- Everything is stored in the browser on your device (`localStorage`). Nothing
  is sent anywhere. This repository contains only the app's code.
- Clearing the browser's site data for this page **deletes your logs**. Make
  backups (Backup tab → **Back up now**), and restore them to move to a new
  phone.

## How the numbers are calculated

- **Eaten amount** = raw weight × eaten %. Nutrients = eaten grams × value per
  100 g / 100.
- **Macro split** is by energy: carbs and protein count 4 kcal/g, fat 9 kcal/g.
  Each band's share of the calorie stack is that macro's share of the energy
  from weighed food. Joker calorie guesses sit on top, because their split is
  unknown.
- **Missing days.** Between your first and last food entry, a day with nothing
  logged is filled in with a straight line between the logged days on either
  side. The app assumes your eating is fairly consistent. Before the first
  entry and after the last there is no data. Body measurements are never
  invented; the lines only connect days you measured.
- **Week / month / year** points are the **average per day** in that period, so
  values are comparable at every scale.
- **7-day weight average** = mean of the weigh-ins in the last 7 days. The
  weekly rate compares it with the average from 7 days earlier.

## Development

There's no build step and no framework: plain HTML, CSS and JavaScript.

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and logic |
| `sw.js` | Service worker: network first, cached copy when offline |
| `manifest.webmanifest`, icons | Make the app installable |
| `xlsx.full.min.js` | SheetJS, used only for the Excel export |

Run it locally:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

All state is one JSON object in `localStorage` under the key `nutrilog.v1`:

```js
{
  nutrients: [{ id, name, unit }],                 // 'kcal' is built in
  foods:     [{ id, name, values: { nutrientId: per100g } }],
  entries:   [{ id, date, foodId, grams, pct, batchId?, portionId? }],
  jokers:    [{ id, date, note, kcal }],
  body:      { 'YYYY-MM-DD': { weight, waist, sleep, rhr, activity, energy, hunger, mood } },
  batches:   [{ id, name, date, items: [{ foodId, grams }], closed }],
  recipes:   [{ id, name, items: [{ foodId, grams }], last }],  // latest version of each dish
  settings:  { csv, targets, trendNuts, trendHide, trendUnit },
  lastBackup
}
```

A batch portion is stored as ordinary entries, one per ingredient, with
`pct` = the % of the batch eaten. Exports, totals and charts treat it like any
other food.

The live site is served by GitHub Pages from the `main` branch.

## License

[MIT](LICENSE) © 2026 Dmitrii Vasilev. The bundled SheetJS library is under
Apache-2.0; see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
