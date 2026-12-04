# MASC-SEA · ASEAN trade flows dashboard

This is a GitHub Pages dashboard of goods trade for the eleven ASEAN economies, by partner and HS chapter. The figures come from UN Comtrade through the MASC-SEA trade-flows pipeline, which lives in the data repository `masc-trial`. The dashboard refreshes itself each month, shortly after that pipeline updates.

## Files

| File | Role |
|---|---|
| `index.html` | The whole website: one static page. It loads `data.json` and draws the charts with Chart.js. It has no build step. |
| `data.json` | The site's content. **The automation overwrites this file. Do not edit it by hand.** |
| `.github/workflows/update-dashboard.yml` | The automation. It rebuilds `data.json` from the data repo, commits it, and redeploys the site. |
| `README.md` | This file. |

## What the dashboard shows

The filters at the top are economy, exports or imports, and year. The year list only includes years the economy reported itself. Each view can be linked to directly: the URL keeps the selection, for example `…/#e=VNM&f=X&y=2023`.

- **Headline figures:** total trade in the selected year and its change on the previous reported year. Also China's and the US's share, compared with the 2015–2017 baseline, and the largest HS chapter.
- **Partner shares over time:** China, US, Japan, EU27, intra-ASEAN and rest of world, with the baseline shaded.
- **Total trade:** in USD bn, by year. Click a bar to select that year.
- **Change in partner share:** for every partner, the baseline average vs the average of the latest 3 reported years.
- **Top 10 HS chapters:** for the selected year. Hovering a bar shows the 2015–2017 share.
- **US and China share change across all 11 economies:** the cross-country view of the relocation or rerouting signal.
- **Partner table:** reported vs mirror values for the selected year, so you can see how well the two sources agree.

The calculations follow `scripts/examine_trade.py` in the data repo. Shares use only each economy's own reported data. The baseline is 2015–2017. "Latest" is the average of the last 3 reported years. Economy-years known only from partners' (mirror) reports are flagged and left out of shares and totals.

## One-time setup

1. **Create the repository.** Make a new GitHub repository, for example `masc-sea-dashboard`, and upload this folder's contents. Include the `.github/workflows` folder. On a free GitHub plan, Pages only publishes from a **public** repository. Making the repository public publishes the summarised Comtrade figures in `data.json`, so first confirm that Comtrade's terms allow this. The other option is a paid plan (Pro, Team or Enterprise), which can publish Pages from a private repository.
2. **Turn on Pages.** Go to Settings → Pages → Build and deployment → Source and choose **GitHub Actions**.
3. **Give the workflow access to the data.** The workflow reads `data/processed/` from `rescjj/masc-trial`.
   - If `masc-trial` is **public**, there is nothing to do.
   - If it is **private**, create a fine-grained personal access token at github.com → Settings → Developer settings → Fine-grained tokens. Limit it to the `masc-trial` repository with **Contents: Read-only** permission. Then add it to the dashboard repo as an Actions secret named `SOURCE_REPO_TOKEN`. Tokens expire, so set a reminder to renew it.
   - If the data repo moves, add a repository **variable** named `SOURCE_REPO`, for example `my-org/masc-sea-trade`.
4. **First run.** Go to Actions → **update-dashboard** → Run workflow. When it finishes, the site's address appears in the run summary and under Settings → Pages, usually `https://<user>.github.io/<repo>/`.

## How the automation works

`update-dashboard.yml` runs:

- every month at 06:00 UTC on the **4th**, the day after the Comtrade pipeline's run on the 3rd
- whenever you press **Run workflow**
- optionally, on a `repository_dispatch` event of type `trade-data-updated` (see below)

On each run it:

1. Checks out only `data/processed/` from the data repo.
2. Runs a short Python step, written inside the workflow file, that summarises `trade_flows_hs2.csv.gz` into `data.json`. The full panel would be about 26 MB as JSON. The summary is about 0.5 MB.
3. Commits `data.json` to the dashboard repo, so every refresh is kept in the git history.
4. Deploys `index.html` and `data.json` to GitHub Pages.

**Optional: refresh straight after the data update.** If a Comtrade run lands late, the monthly schedule may pick it up a month late. To avoid that, add this final step to `.github/workflows/comtrade.yml` in the data repo. It needs a secret `DASHBOARD_TOKEN`: a fine-grained token for the dashboard repo with **Contents: Read and write** permission.

```yaml
      - name: Trigger dashboard refresh
        run: |
          curl -sS -X POST \
            -H "Authorization: Bearer ${{ secrets.DASHBOARD_TOKEN }}" \
            -H "Accept: application/vnd.github+json" \
            https://api.github.com/repos/<user>/<dashboard-repo>/dispatches \
            -d '{"event_type":"trade-data-updated"}'
```

## Structure of `data.json`

```text
meta       title, source, units ("USD millions"), generated (UTC time), baseline [2015, 2017], recent_n (3)
years      [2000, 2001, …]: every array below is aligned to this list
economies  { "MYS": "Malaysia", … }
partners   { "CHN": "China", …, "WLD": "World" }: also sets the order in the table
chapters   { "85": "Electrical machinery and equipment …", … }
gaps       { "LAO": [2000, …], … }: years known only from partners' reports
series     { ECON: { "X"|"M": {
               reported: { PARTNER: [USD m per year | null] },   // economy's own report; WLD = world total
               mirror:   { PARTNER: [ … ] },                     // partner's report; no world total
               hs2:      { CHAPTER: [ … ] }                      // reported trade with the world, by HS chapter
           } } }
```

Values are in USD millions, rounded to the nearest USD thousand. `null` means there was no value for that year.

To change what goes into `data.json`, edit the Python block between `build_data_json: start` and `end` in the workflow. If you add new fields, update `index.html` to use them.

## Previewing locally

Browsers block `fetch("data.json")` from a page opened with `file://`, so preview the site through a local web server:

```bash
cd masc-sea-dashboard
python -m http.server 8000
# then open http://localhost:8000
```

To rebuild `data.json` locally, copy the Python block out of the workflow and run it with
`SRC_DIR=../masc-sea-trade/data/processed OUT_FILE=data.json`.

## Caveats

- **"Live" means monthly.** The page always shows the latest `data.json`, but Comtrade itself updates once a month. The header shows the last refresh date.
- **Late reporters.** Cambodia, Lao PDR, Myanmar, Brunei and Timor-Leste report late or patchily. Viet Nam's 2024–2025 figures are currently from mirror data only. Check the yellow notice under the filters.
- **Reported vs mirror.** Mirror imports are valued CIF, so mirror figures for ASEAN exports usually run a few percent above the reported FOB values. Large differences point to reporting problems or re-exports, for example through Singapore or Hong Kong.
- **Partner groups.** EU27 has constant membership, and Germany, France and the Netherlands are also shown on their own, so partner rows overlap and should not be added up. Taiwan is Comtrade's "Other Asia, nes". There is no mirror data for intra-ASEAN or Taiwan.
- **Chart library.** Chart.js 4.4.1 loads from cdnjs. The page needs internet access to draw the charts.
