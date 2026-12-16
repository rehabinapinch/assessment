# Lower Limb Differential Atlas · 下肢鉴别诊断图谱

An interactive atlas of running-related lower-limb injuries, in English and Simplified Chinese. Hover over (or tap) a region on the runner to see its differential diagnoses, grouped by tissue type. Select a pathology to see a one-line summary, its key diagnostic tests and the relevant physio assessment. Underlined test names open a card that explains how to perform the test and what counts as positive.

## What's in this repo

| Path | Purpose |
|---|---|
| `index.html` | The whole app: page, styles and code in one file |
| `data/LLI.xlsx` | All the content (see the tabs below) |
| `assets/runner.jpg` | The anatomy photo (1440 × 1920 px) |

## The spreadsheet tabs

| Tab | What it holds |
|---|---|
| **LowLimb** | The pathologies. Required columns: `Region`, `Sub-region`, `Pathology`, `Tissue`, `Key Diagnostic Tests`. Optional: `Summary`, `Physio Assessment` |
| **Tests** | One row per test card. `Matches` lists the words that become clickable (separate with `;`). `Only for pathologies` limits a card to certain rows. For example, "Squeeze test" means one test for a syndesmosis injury and another for a neuroma. Fill in `Diagnostic accuracy` and `Video URL` whenever you like; they show on the card once filled |
| **中文** | The Chinese version. Each row is matched to LowLimb by its grey `Sub-region` and `Pathology` cells, so keep those identical to the English tab |
| **Review Notes** | A log of every correction and addition made to your original list |

Put each bullet point on its own line in the cell (Alt+Enter in Excel). A leading `-` is fine.

## Updating the content

Edit `data/LLI.xlsx` and commit it. The live site reads the spreadsheet every time it loads, so your change shows up after GitHub Pages redeploys (usually 1–2 minutes).

If you add a row in English, add a matching row in **中文** too. Until you do, the Chinese view shows that row in English.

`index.html` also holds a built-in copy of the data. The app uses that copy only when it can't read the spreadsheet, for example when you double-click `index.html` on your own computer. To test your edits locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Language

Use the **EN | 中文** switch in the top bar. The app remembers the last choice. To share a link that always opens in Chinese, add `?lang=zh` to the address, e.g. `https://<you>.github.io/lower-limb-atlas/?lang=zh`.

## Moving or adding hotspots

In `index.html`, find the `HOTSPOTS` list under **1. CONFIGURATION**. Each entry has:

- `x` / `y`: pixel position on the original photo
- `side`: whether its label sits on the `left` or the `right`
- `zh`: the Chinese label
- `subRegions`: must match the spreadsheet's `Sub-region` text exactly

## Photo rights

The runner photo was taken by @zoey.zhang.qiaodan. Before you publish the site, get permission from the photographer, or replace the photo with one you own or have a licence for.

## Disclaimer

For education and clinical reasoning support only. It does not replace a full examination or clinical judgement.
