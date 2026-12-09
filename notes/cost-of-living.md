# Cost of Living feature — research notes (paused)

Status: **research only. No code written.** Nothing in `index.html` was changed for this.
Resume point: decide data vintage, then pick a layout (see Open decisions).

## Verified findings

### The usable dataset
- Repo: `yiboooooooo/numbeo-scraper`
- File: `data/kaggle_cost_of_living_2022.csv` (~1.4 MB, CORS via `raw.githubusercontent.com`).
- Shape: **4,956 rows x 58 columns**, one row per city, full Numbeo basket.
- Contains four `rent_per_month__*` columns plus salaries and mortgage rate.
- `data_quality` is `0`/`1` only: 4,033 rows `0`, 923 rows `1`. Coarse flag, not recency.
- **No observation-date, update or contributor column exists.** The vintage is known only
  from the filename/description: **2022**.

### Licence
- Repo has **no licence** (`spdx: None`), i.e. all rights reserved, and the values are
  Numbeo's. Do **not** bundle the CSV. Extract only the derived index values plus a
  provenance line (small quotation, not redistribution).

### Coverage for the proposed 12-city US/EU scope
11 of 12 resolve directly, each to exactly one country:

| App city | Dataset row | Kind |
|---|---|---|
| Annapolis, MD | Annapolis / US | direct |
| Denver, CO | Denver / US | direct |
| Ladispoli | Ladispoli / IT | direct |
| Bari | Bari / IT | direct |
| Civitavecchia | Civitavecchia / IT | direct |
| Figueira da Foz | Figueira da Foz / PT | direct |
| Gijon | Gijon / ES | direct |
| Oviedo | Oviedo / ES | direct |
| Златни пясъци | Varna / BG | proxy |
| Ostia | Rome / IT | proxy |
| Zeuthen | Berlin / DE | proxy |
| Vienna, VA | **not present** | needs proxy |

Vienna, VA proxy candidates present in the file (all US): Fairfax, Reston, McLean,
Arlington, Washington, Baltimore. `Falls Church` absent.
**Do not use Alexandria** — the file has only Alexandria/Egypt and Alexandria/Romania.

### Coverage for the non-EU rows (if scope widens to all 20)
Present directly: Abu Dhabi/UAE, Dubai/UAE, Samarkand/UZ, Qarshi/UZ, Antalya/TR, Izmir/TR.
Name normalisation needed: `Черкаси` -> Cherkasy, `İzmir` -> Izmir, `Gijón` -> Gijon.

### Access options
- `www.numbeo.com/robots.txt` disallows only `/heavy_crawling.any` and `/DEPRECATED/`,
  so light page access is not forbidden.
- Browser-side fetch of Numbeo is still not viable (no CORS) — that is why every
  available repo is a server-side scraper. CORS was **not** re-verified (probe declined).
- Therefore: values must be baked in at authoring time. A one-time authoring fetch of
  ~12 pages is possible and keeps the page fully static.

### Other sources checked
- World Bank API: free, keyless, CORS `*`, but PPP indicators are country-level and
  local-currency denominated; `PA.NUS.PPPC.RF` does not exist. Unusable as a city index.
- Eurostat: free, CORS `*`, EU members only.
- `CodePhantom-1/kultranz-cost-of-living-index`: real, CC BY 4.0, BEA RPP, 50 US metros
  only. Can supply US baselines, nothing else.
- Numbeo API: paid key — excluded by the "free of charge" constraint.

## Not verified
- The observation date of the values in the CSV — no such field, so it cannot be
  determined from the data.
- Any live Numbeo page's own "last update" line — the fetch was declined; not checked.
- Nothing has been rendered or run; there is no JS engine in this environment.

## Open decisions
1. **Data vintage**: bake 2022 values labelled "Data: 2022", or refresh the ~12 cities
   from Numbeo at authoring time and label with the fetch date.
2. **Layout**: separate `living.html` (recommended — static data needs no 15-minute
   refresh, renders instantly, no pressure on the 24% Locality column) vs an inline
   badge plus popup inside `index.html`.
3. **Scope**: 12 US/EU cities (11 sourced + 1 proxy) vs all 20.
4. **Baselines**: Annapolis MD and Vienna VA, one active at a time, persisted in
   `localStorage` following the existing `weather-unit` pattern.
5. **Shared CSS**: if a second page is created there is no build step, so either
   duplicate the palette in the new file or extract `styles.css` (the latter edits the
   existing `<style>` in `index.html`).
