# edgar-query

Type a ticker, get five years of standardized financial statements, fourteen
ratios, the DuPont decomposition, and market multiples — pulled live from SEC
EDGAR's XBRL API. Download the whole thing as an Excel workbook with the
formulas intact.

The row layout follows the bundled Excel template in `data/template.xlsx`, so
the web output and the downloaded workbook agree line for line.

The download is always a **template**: Financial Data and Sources filled,
Common-Size, Trend and Ratios carrying every label and heading with the analysis
cells empty. There is no worked variant — deriving those is the point of handing
someone the file.

The one filled cell on the Ratios sheet is the **industry median** column, which
is a given rather than an answer: knowing the industry's current ratio tells you
nothing about this company's until you have worked yours out.

## Run it locally

```bash
pip install -r requirements.txt
export SEC_CONTACT="Your Name, your.email@example.com"
uvicorn app:app --reload
```

Then open <http://127.0.0.1:8000>.

`SEC_CONTACT` is not optional. SEC's fair-access policy requires a real name and
email in the User-Agent header; requests without one get throttled or blocked.
It is read from the environment and never committed — this repo is public.

## How it works

`edgar/pull.py` fetches `companyfacts` for the ticker's CIK and resolves each
template row against a priority list of US-GAAP tags.

The important detail is that the tag list is walked **per year, not per row**.
Companies change tags mid-decade when an accounting standard changes. Target
reported `PropertyPlantAndEquipmentNet` through FY2022 and the
finance-lease-inclusive tag from FY2023 on — neither covers five years, but
together they do. Resolving one winning tag for the whole row drops it; resolving
year by year keeps it, and the Sources tab records which tag fed which year.

Other things it handles:

- **Fiscal year alignment.** Retailers close FY2023 in Jan/Feb 2024. A period
  ending in the first half of a calendar year belongs to the prior fiscal year.
- **Restatements.** Later filings restate earlier figures; the earliest original
  report wins, so the numbers match what was filed at the time.
- **Cost of revenue.** Some filers reuse a cost tag in a footnote. YETI tagged a
  $58.6M recall charge `CostOfGoodsAndServicesSold` in FY2022 beside its real
  $831.8M `CostOfRevenue`. When a year has more than one cost tag, the one that
  fits reported gross profit wins, or the largest where gross profit is not
  tagged.
- **Short-term investments.** Most filers tag them apart from cash, so the cash
  row adds them in and the Sources tab names both tags. They are left out where
  the filer already counts them in another current-asset line, as Colgate does.
  Where a filer stops tagging the total, as NVIDIA did in FY2025, they are worked
  out from total current assets and marked `(derived)`.
- **Mezzanine equity.** Temporary equity is folded into Total Equity, as
  commercial data providers do, and the adjustment is reported rather than
  buried.
- **Unclassified balance sheets.** Banks, insurers, and firms with captive
  finance arms have no current-asset subtotal. The app says so instead of
  rendering broken liquidity ratios.
- **Derivations.** Gross Profit, Total Liabilities, EBIT, combined
  goodwill/intangibles and gross PP&E are computed when not tagged directly, and
  marked `(derived)` in the Sources tab.
- **Gross PP&E.** Still pulled and still derived as net + accumulated
  depreciation where a filer does not tag it — Target does not. It feeds no
  ratio any more, so it and accumulated depreciation are written as memo rows
  beneath the check row, where they inform without shifting a formula
  reference.

## The download

One button, one file, no switch. `GET /api/company/{ticker}/xlsx?years=5`.

| Sheet | Shipped as |
|---|---|
| START HERE, Financial Data, Sources | filled |
| Common-Size, Trend, Ratios | labels and headings, analysis cells empty |

There is no mode parameter on the xlsx endpoint and no formula-filled template in
the repo. A worked variant existed briefly and went out as a student copy by
mistake, because the button followed a dropdown several controls away. A URL that
can be edited to hand back the answers is a URL someone will edit, so the safe
design is for the capability not to exist.

`/api/company/{ticker}` still takes `?mode=data`, which only affects the JSON and
the on-screen market multiples — never the workbook.

## Market data

EDGAR has no share prices. Price comes from Yahoo Finance's chart endpoint —
free, no key, unofficial. It fails soft: if the quote is unavailable, market
ratios blank out and every EDGAR-sourced ratio still works.

EPS prefers the filer's own reported diluted figure, falls back to Net Income
over a weighted-average share count, then to the cover-page count. Which basis
was used is always stated on screen. Dual-class filers like Hershey tag EPS per
share class, and `companyfacts` carries only undimensioned facts, so the reported
figure is genuinely missing for some perfectly ordinary companies.

P/E is suppressed when the company lost money — a negative multiple is
arithmetic, not information.

## Industry benchmark

Column H of the Ratios sheet carries the median of the same fourteen ratios
across every other 10-K filer sharing the company's SIC code.

It is computed here rather than taken from a published table, and that is the
whole design. Published industry averages exist and are good — Damodaran's set
at NYU Stern is free, current and covers ninety-five industry groups — but they
aggregate numerators and denominators across the industry, use average rather
than period-end balances, and lease-adjust the operating figures. Those are
defensible choices and they are not the template's. A benchmark that does not
share the formula it is benchmarking is a number that looks comparable and is
not. They also publish no liquidity ratios and no asset turnover, which is seven
of the fourteen rows.

So `tools/build_industry.py` runs SEC's Financial Statement Data Sets — the same
XBRL facts behind `companyfacts`, published quarterly as a bulk download —
through `tags.MAP`, `pull.DERIVE` and `ratios.SPEC` unchanged. Every filer's
ratios come out of the same code as the company column.

```bash
python tools/build_industry.py            # last four quarters, ~350 MB of ZIPs
```

That writes `data/industry_ratios.json`, which is committed. Nothing at request
time touches the bulk files; the only extra network call is one lookup of the
company's own SIC code from SEC's submissions endpoint, cached for a month.

Four consecutive quarters is deliberate — it catches roughly one 10-K per filer
whatever month their fiscal year ends, where a single quarter would return the
January-fiscal-year retailers and miss everyone else.

A few decisions worth knowing about:

- **Filers have to look like operating companies.** Under $1m of assets or
  revenue and they are out. Shells and blank-check vehicles file 10-Ks by the
  hundred, and a margin median that includes them describes the filing
  population rather than the industry.
- **The peer set passes the same suitability test as the company.** No current
  asset subtotal, no classified balance sheet, no place in the median. That is
  not only about the liquidity rows: a bank's revenue row picks up fee income
  and misses net interest income, and SIC 6021 came out with a median net margin
  of 193% before this went in. Banks and insurers therefore get no benchmark at
  all, which is consistent with the app already telling them the template does
  not fit.
- **Negative book equity voids three ratios** for that filer — D/E, Equity
  Multiplier, ROE. A D/E of −4 sorts below a healthy 0.8, so one filer with
  negative equity moved a whole SIC's median before this went in.
- **The net widens when the SIC is thin.** Exact code first, then the
  three-digit group, then the two-digit major group, stopping at the first with
  five or more filers. Which level it landed on is printed on the sheet and on
  Sources, because "the median of 7 sharing a two-digit major group" is a weaker
  claim than "the median of 41 sharing an exact SIC".
- **Counts travel with every number.** A SIC can have forty filers and eight
  that report an inventory; Sources gives the per-ratio count so you can see
  which of the two you are reading.

## The market block

Under the DuPont section on the Ratios sheet: share price, shares outstanding,
EPS, book value per share, market capitalisation, P/E and market-to-book.

It has to look different from the four blocks above it, and it does. Everything
else on that sheet divides one figure on Financial Data by another. P/E cannot —
it needs a share price, which is not in a filing and not on that sheet. So the
price and the share count arrive **filled in, in the template's yellow**: givens,
like the Financial Data sheet itself. The five rows under them stay green and
empty.

The unit trap is the interesting part, and the hint column says so out loud.
Financial Data is in millions, so the share count is given in millions too — then
millions over millions gives dollars per share, and market cap comes out in
millions to match the statements beside it.

The block is appended below the existing rows rather than inserted, for the
reason `_add_memo_rows` gives: inserting shifts everything beneath it, and
openpyxl will not rewrite the fixed row references that Common-Size, Trend and
Ratios point at.

### Industry P/E and P/B

These are the two industry figures SEC cannot supply — they need a market price
for every filer, and EDGAR has none. They come from Damodaran's datasets at NYU
Stern, free for non-commercial use with attribution, rebuilt each January.

They sit in the market block's own column with its own heading, **not** in the
`Industry median` column above. They are aggregates — industry market value over
industry earnings and book value — from a different author over a different
universe, and folding them in beside medians computed with the template's own
formulas is exactly the thing this benchmark was built to avoid. The Sources tab
says so in as many words.

The aggregate is used rather than his average of company multiples on purpose:
an average P/E across an industry holding loss-makers comes out at 132 for
Advertising, which is a statistic about outliers. The join to SIC falls out of
his own `indname.xls`, which lists every company with both its SIC code and his
industry group.

Reading `.xls` needs `xlrd`, which is **not** a runtime dependency and is not in
`requirements.txt` — the build skips the multiples with a warning if it is
missing, and the medians, which are the point, are unaffected.

```bash
pip install xlrd            # only to rebuild the table
```

## Split adjustment

An EPS series spanning a stock split is not a trend, it is two different units.
NVDA reported $11.93 diluted for FY2024 and $2.94 for FY2025 — a collapse that
never happened, because a 10:1 split fell in between.

EDGAR does restate per-share figures, but a 10-K only carries three years of
income statement comparatives, so across a five-year window the earliest years
stay on their original basis. The fix takes split ratios from Yahoo and divides
each year's as-filed figure by the product of every split that came *after* that
year closed. Working from the original filing is what avoids double-counting a
restatement EDGAR already applied.

NVDA, as filed: `3.85, 1.74, 11.93, 2.94, 4.90`
NVDA, adjusted: `0.39, 0.17, 1.19, 2.94, 4.90`

The adjusted figures for FY2023 and FY2024 match EDGAR's own restated values
exactly, which is a useful independent check. The as-filed series is kept
alongside as `eps_as_filed`.

## Known limits

- **Split adjustment depends on Yahoo.** If the lookup fails the app says so and
  falls back to as-filed EPS rather than silently showing a broken trend.
- **Jan/Feb fiscal years are named inconsistently by filers.** Target calls its
  Feb-2026 close "fiscal 2025"; NVDA calls its Jan-2026 close "fiscal 2026".
  This app labels both by the year the period mostly covers, and the Sources tab
  prints the actual period end date for every column.
- **Yahoo throttles cloud IPs** harder than residential ones. Quotes are cached
  15 minutes; on a free Render instance expect occasional blanks.
- **Five years needs three filings.** A single 10-K carries two years of balance
  sheet data. The XBRL API aggregates across filings, which is why this works at
  all.
- `Operating Expenses` is frequently untagged. It feeds no ratio, so it is left
  blank rather than guessed at.
- **The industry table is a snapshot, not a series.** One figure per ratio,
  rebuilt when a new quarter is committed — there is no five-year industry
  trend to put beside the company's five columns.

## Screened companies

`data/approved_companies.json` holds 33 companies across 8 sectors, screened for
a classified balance sheet, five years of 10-K data, and positive net income in
at least four of five years. The picker uses it; the search box accepts any
ticker.

## Deploying to Render

Push to GitHub, then create a Web Service pointed at the repo. `render.yaml`
has the build and start commands. Set `SEC_CONTACT` in the Render dashboard —
it is marked `sync: false` so it never lands in git.

The free tier sleeps after 15 minutes idle; the first request after that takes
roughly 50 seconds to wake.

### Did the deploy land?

`/healthz` reports the running commit:

```json
{"ok": true, "commit": "dd4cbea", "template": true,
 "industry": {"loaded": true, "built": "2026-09-19", "codes": 676},
 "asset_version": "d10db6f24f", "cache": {...}}
```

Compare `commit` against `git rev-parse --short=7 HEAD`. It exists because
nothing else in that payload moves when a Python file changes — `asset_version`
only hashes the frontend, so a fix to a tag list or a ratio used to ship
completely invisibly, and the only way to confirm it was to think of some
behaviour that had changed and go looking for it.

On Render it comes from `RENDER_GIT_COMMIT`. Off Render it is read straight out
of `.git` — no subprocess, once per process. If neither is available it is
`null`, which is the honest answer rather than a guess. It never gates `ok`:
not knowing which commit you are on is not a reason to fail a health check.

`industry.loaded` is worth a glance on the first deploy after rebuilding the
table — it confirms `data/industry_ratios.json` actually shipped.

## Layout

```
app.py                     FastAPI routes
edgar/tags.py              US-GAAP tag priority lists
edgar/pull.py              companyfacts extraction, per-year tag resolution
edgar/market.py            Yahoo quote and split history, both fail soft
edgar/ratios.py            ratios and DuPont (API only), split adjustment, market multiples
edgar/industry.py          SIC lookup and industry median, fails soft
edgar/workbook.py          fills the template, adds a Sources tab
tools/build_industry.py    offline: bulk SEC data -> data/industry_ratios.json
static/                    single-page frontend, no build step
data/template.xlsx         Workbook template, analysis cells empty
data/industry_ratios.json  Industry medians by SIC, plus industry P/E and P/B, committed
```
