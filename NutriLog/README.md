# NutriLog: setup guide

A small phone app to log cooked ingredients by weight and export nutrition tables.
It's plain web files with no server and no account. Your data stays on your phone.

## 1. Put it online with GitHub Pages (one time, ~15 min)

1. On github.com, click **+ → New repository**.
   - Name: `nutrilog`
   - Visibility: **Public**. Free GitHub Pages needs a public repo. Only the app's code goes there, never your food data.
   - Click **Create repository**.
2. On the new repo page, click **uploading an existing file**.
3. Unzip `NutriLog.zip` and drag **all files** into the upload area (index.html, sw.js, manifest.webmanifest, xlsx.full.min.js, the icons, this README).
   Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, then Branch: **main**, folder: **/ (root)**. Click **Save**.
5. Wait 1–2 minutes and refresh the page. It shows your link:
   `https://YOUR-USERNAME.github.io/nutrilog/`

## 2. Install it on your phone

Open the link on your phone, then:

- **iPhone (Safari):** Share button → **Add to Home Screen**.
- **Android (Chrome):** ⋮ menu → **Add to Home screen** / **Install app**.

**Important:** from now on, always open NutriLog from the home-screen icon.
On iPhone, the home-screen app stores its data separately from Safari, so data you
enter in a Safari tab won't show up in the app, and the other way around.

It also works offline after the first open.

## 3. Daily use

- **Log tab:** the date is set to today automatically. Type part of an ingredient name;
  names that start with what you typed come first, then names that contain it.
  Enter the raw weight in grams and tap **Add**.
  - **Eaten %**: leave it at 100. If you threw away or didn't eat part of a stew, set e.g. 70.
  - **🃏 Joker**: for a meal out or anything you didn't weigh. Add a note and an optional calorie guess.
    The day gets marked as "not fully tracked" in exports.
  - Tap an entry to change its weight or %, or tap × to delete it. Use ‹ › to log past days.
- **Foods tab:** add an ingredient with its values **per 100 g raw** (from the label).
  Every nutrient you already use is listed, so you just fill in numbers. Leave a field empty if unknown.
  **+ Add a new nutrient** creates a new one (e.g. "Iron", unit mg). It then appears for all foods.
  Decimals can be typed as `0.3` or `0,3`.
- **Export tab:** pick a period.
  - **A**: ingredients × dates, grams eaten (weight × eaten %).
  - **B**: nutrients × dates, daily totals, plus joker rows if any.
  - **Excel** contains both tables as two sheets. **CSV** exports the table shown.
    If Excel opens the CSV in one column, switch *CSV style* to European.

## 4. Backup to Filen (do it weekly)

- **Backup tab → Back up now.** On iPhone the share menu opens: choose **Filen** and a folder.
  On Android the file usually lands in **Downloads**; open the Filen app and upload it from there.
  The app reminds you when your last backup is over 7 days old.
- **Restore:** Backup tab → **Restore from file…** → pick the file (Filen shows up in the iPhone file picker;
  on Android, download it from Filen first if it isn't listed). This **replaces** all data on that device.
- To use it on a new phone or your laptop: back up on the old one, restore on the new one.

Don't clear your browser's site data for this page. That deletes the logs, and only your backup is left.

## 5. Updating the app later

Upload changed files to the same GitHub repo (they replace the old ones). The app picks up the
new version the next time it's opened with an internet connection. Your data isn't touched.

## Files

| File | What it is |
|---|---|
| `index.html` | the whole app (screens, logic, styling) |
| `sw.js` | makes it work offline |
| `manifest.webmanifest`, icons | make it installable with a home-screen icon |
| `xlsx.full.min.js` | SheetJS library (Apache 2.0 license), used only to write Excel files |
