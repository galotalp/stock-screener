# stock-screener

A personal, non-commercial research project with three parts that share one data
store:

1. **Sentiment vs price study** (the main, actively running part): collects news
   and StockTwits mentions plus prices for several hundred stocks every day, and
   tests whether news sentiment predicts a stock's *next* return. Results are
   published as a static dashboard.
2. **Peter Lynch-style screener**: screens NASDAQ / NYSE / TSX common stocks on
   fundamentals and builds long-term and short-term ranked lists.
3. **Options cost tool** (experimental): measures the structural cost of holding
   listed options and runs a simulated sentiment → options selection rule.
   It is not a trade-finder; see `options_tool_spec.md`.

Nothing here is investment advice.

## Sentiment vs price study

### Current design (v2, news only)

- **Sources.** The scraper collects StockTwits posts and Yahoo Finance news. The
  study and dashboard use **news only**; StockTwits is still collected, unchanged,
  but not used.
- **Labels.** Each news item is labelled by **Claude Haiku 5.5** (`news_llm.py`,
  Message Batches API) with:
  - its stance for that company (bullish / neutral / bearish);
  - whether it is really about the company;
  - whether it is about earnings;
  - whether it only recaps a price move;
  - whether it reports new information.

  Off-topic items and price-move recaps carry no stance, so a headline like
  "X falls 5%" can't feed back into a price test. Items not labelled yet fall
  back to a cleaned finance word list (`sentiment_v2.py`).
- **Test** (`analyze_v2.py`):
  - **Windows** follow the NYSE clock: close→close, close→open (overnight and
    pre-market) and open→close.
  - **Returns** are market-adjusted log returns. The market is a leave-one-out
    average of every stock with prices.
  - **Sentiment** is measured strictly before each return window and z-scored
    within each stock.
  - **Regressions** are pooled with stock fixed effects and date-clustered
    standard errors.
  - **Earnings** days (−1 to +2) can be included, excluded or tested alone.
  - **News slices**: all news, new non-earnings information, and earnings news.
  - **Robustness**: a first-70% / last-30% holdout and a top-vs-bottom-fifth
    long-short check.
  - **Per stock**: lead/lag correlations with a chance band and a
    Benjamini-Hochberg false-discovery count.
  - Pure Python, no numpy, so it runs on the server's Python 3.9.
- **Dashboard** (`gen_analysis.py`, dark theme):
  - a study-wide results section: verdict, forest plot and a methods panel
    showing label coverage and examples;
  - a per-stock price and news-sentiment chart on a half-hour, session-aware
    time axis;
  - per-stock daily and half-session lead/lag charts.

  Per-stock data is written to `series/<TICKER>.json` and fetched on demand.
  `export_mentions.py` + `mentions.html` let a reader check every article and
  its label.

**Status (November 2026):**
- The Haiku labeller is written, but no labels have been made yet. It needs an
  API key and the `anthropic` package on the host.
- Until it runs, the study uses word-list scores, and the page says so.
- With word-list scores, news shows no reliable predictive link to the next
  return. It does follow the previous day's move.

The original v1 analysis (`analyze.py`, `analyze_sessions.py`) still runs
nightly. `methodology.md` is the research write-up behind the project.

### Nightly pipeline (`run_scrape.sh`)

Runs headless on a small EC2 instance that starts on a schedule, runs, and
stops itself. Steps, in order:

| Step | Script | Output |
|---|---|---|
| Tracked universe (trending + top per sector + everything already tracked) | `build_universe_dynamic.py` | `data/universe_tracked.json` |
| Company-name cache for news filtering | `entity_scope.py --refresh-mentions` | `data/names.json` |
| Mentions (deduplicated, entity-scoped) | `collect_mentions.py` | `data/mentions/<T>.jsonl` |
| Prices (daily + hourly intraday) | `collect_prices.py` | `data/prices/` |
| Earnings dates | `collect_earnings.py` | `data/earnings/<T>.json` |
| v1 lead/lag analysis | `analyze.py`, `analyze_sessions.py` | `data/*.json` |
| Haiku news labels | `news_llm.py --wait 20` | `data/news_llm.jsonl` |
| v2 study | `analyze_v2.py` | `data/analysis_v2.json` |
| Dashboard | `gen_analysis.py` | `analysis.html`, `series/` |
| Mentions validation export | `export_mentions.py` | `mentions_export/` |
| Options stage | `run_options.py` | `options.html` |
| Publish to S3 + CloudFront invalidation | (aws cli) | |

Every analysis step is non-fatal, so a failure leaves the previous results
published instead of breaking the run. The collectors only append to the
data store. Analysis scripts are read-only over it.

Environment:
- `S3_BUCKET` (required) and `S3_PREFIX` (default `sentiment`);
- `OPT_PREFIX` (default `options`);
- `CF_DISTS` (CloudFront distribution IDs, optional);
- `NO_PUBLISH=1` to skip uploading.

### Setup

```bash
pip install --user yfinance curl_cffi feedparser pandas_market_calendars
pip install --user anthropic          # optional: Haiku labels
```

The Anthropic API key is read from `ANTHROPIC_API_KEY` or the first line of
`~/.anthropic_api_key` (chmod 600). Never commit it. Useful commands:

```bash
python3 news_llm.py --dry-run         # count unlabelled items, estimate cost
python3 news_llm.py --sample 200      # label a random sample and print it
python3 news_llm.py                   # submit a batch, collect finished ones
NO_PUBLISH=1 ./run_scrape.sh          # full pipeline without uploading
```

A full backfill of the ~84k news items collected so far is estimated at about
$1 at batch prices.

## Lynch screener

The scripts run in this order:

1. `build_universe.py`: common stocks from NASDAQ / NYSE / TSX.
2. `screener.py`: profitable or soon-profitable on P/E and growth; resumable.
3. `filter.py`: excludes Finance, Defense, Oil & Gas, Crypto, Meme/Shell.
4. `build_review.py` → `fetch_lynch.py` (or `run_refetch.sh`): Lynch
   fundamentals (PEG, growth, debt, …) into `data/lynch.csv`.
5. `build_lynch_lists.py`: long-term and short-term lists. It reads optional
   current holdings from a gitignored `held_tickers.txt` and diversifies away
   from them.
6. `build_candidates.py`, `build_views.py`, `gen_site.py` / `gen_artifact.py`:
   ranked views and the site pages.

## Options tool

- **Entry point:** `run_options.py`. It runs the chain screener
  (`options_screener.py`), position settlement (`settle_positions.py`), the
  simulation cascade (`sim_cascade.py`) and the page (`gen_options_site.py`).
- **Data:** `options_source.py` is the only module that talks to the data
  provider.
- **Settings:** constants live in `options_config.py` and `sim_config.py`.
- **Spec:** `options_tool_spec.md`.
- **Status:** not yet enabled in the server's nightly run.

## Repository notes

- Not committed: scraped data (`data/`), generated pages and exports,
  credentials, deploy tooling, and personal holdings (see `.gitignore`).
- Other generators: `gen_proposal.py`, `gen_scenarios.py` and `gen_docx.py`
  build the static proposal and explainer pages and the methodology Word file.
- License: MIT (`LICENSE`).
