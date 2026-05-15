# token-scanner

## Idea

Analyze the **token performance of protocols that were audited by a major auditing firm before launching their token**.

The hypothesis: a protocol audited by a reputable firm or contest platform before its Token Generation Event (TGE) may show different price performance over the first 12 months post-launch compared to unaudited or differently-audited protocols.

**Auditors tracked**

*Firms:*
- Trail of Bits
- PeckShield
- Trust Security
- Pashov Audit Group
- Spearbit
- Shieldify Security
- OpenZeppelin, Certik, Halborn, Quantstamp (legacy/comparison)

*Contest platforms (and their associated review firms):*
- Code4rena
- Cantina (Spearbit-operated)
- Sherlock
- HackenProof (Hacken)
- Immunefi (primarily post-launch bounty — included for coverage but flagged separately since most engagements are not pre-TGE)

For each qualifying protocol, track price performance over the **first 12 months after token launch** and look for patterns across auditors, sectors, chains, and audit-to-launch timing — measured against a baseline so claims are interpretable.

---

## Plan

### Phase 0 — Feasibility Check

Before writing any fetcher, confirm the dataset is actually big enough to support the analysis.

- Build a candidate-protocol spreadsheet (target: 60–100) with auditor + launch year. Starter list is in [data/protocols.csv](data/protocols.csv).
- Count per cohort (auditor × launch-year, auditor × sector). If any cell is < 5, the per-cell claim is not statistically meaningful — adjust scope.
- Confirm a control group is achievable: ≥ 30 unaudited or smaller-firm-audited tokens from the same eras.

**Exit criterion:** at least 3 auditor cohorts with ≥ 10 tokens each, plus a viable control group.

**Seed verification workflow.** Every row in `data/protocols.csv` starts as `verification_status = needs_verification`. For each row, confirm against primary sources before flipping to `verified`:

1. **Audit attribution** — open the auditor's published report index (ToB GitHub, Spearbit portfolio, Cantina/Sherlock/Code4rena contest archive). Confirm the audit exists, was pre-TGE, and the date.
2. **Audit report URL** — paste the canonical link into `audit_report_urls`.
3. **Token address** — confirm via [DeFiLlama](https://defillama.com) protocol page or the project's official docs. Lowercase, EIP-55 not required.
4. **TGE date** — first DEX pool creation timestamp on GeckoTerminal, or CoinGecko's "Genesis Date". Prefer on-chain.
5. **Sector / chain class / VC backing** — from DeFiLlama tags + Crunchbase / RootData.

Multi-auditor rows: list all in `auditors` (semicolon-separated). Per-auditor aggregates later will use the most-recent-pre-TGE audit per the rule in Phase 1.

---

### Phase 1 — Data Layer

Build a dataset keyed on **(chain, contract_address)** — not coin slug — so renames, delistings, and ambiguous tickers don't break the pipeline.

Schema:

```
protocol_id, name, chain, token_address, ticker,
auditor (multi-label allowed), audit_date, audit_report_url,
tge_date, sector, chain_class (L1/L2/altL1),
launch_funding_usd, vc_backed (bool),
status (live/delisted/migrated)
```

**Sources:**
- [solodit.xyz](https://solodit.xyz) — manual scrape of audit reports (no public API)
- [code4rena.com](https://code4rena.com) — public contest reports
- Auditor websites (ToB, OZ, Spearbit publish report indexes)
- [DeFiLlama](https://defillama.com) — protocol metadata, chain, sector
- Manual seed list of known examples (Uniswap, Aave, GMX, etc.)

**Audit attribution rule:** record *all* pre-TGE audits per protocol as a multi-label set. For per-auditor aggregates, use the most recent pre-TGE audit. Document this in the analysis.

---

### Phase 2 — Price Data Collection

Hybrid stack — both sources keyed on `chain:address`:

**Primary: [DefiLlama Coins API](https://defillama.com/docs/api)**
- `coins.llama.fi/prices/historical/{timestamp}/{chain}:{address}` for daily price points.
- `coins.llama.fi/chart/{chain}:{address}` for full series.
- Free, no key, address-keyed (survives rebrands).
- Used for the full 365-day series.

**Supplemental: [GeckoTerminal API](https://www.geckoterminal.com/dex-api)**
- Pool-level OHLCV from pool inception — captures the messy first 1–30 days post-TGE that DefiLlama may smooth or miss.
- Pick the highest-liquidity pool per token; track pool migrations.
- ~30 req/min free tier.

**Fallback:** CoinGecko free API for sanity-checking mature, CEX-listed tokens.

**Engineering requirements:**
- On-disk cache for every API response (SQLite or parquet).
- Rate-limit handling with backoff; resumable fetches.
- Idempotent re-runs — never re-pull data already cached.

---

### Phase 3 — Analysis & Metrics

**Launch price definition (fixed up front):**
`launch_price = 7-day VWAP starting at first non-zero pool volume`.
This avoids day-1 pathologies (airdrop dumping, thin liquidity, low float).

**Per token:**
- Return at 30d / 90d / 180d / 365d vs `launch_price`
- Max drawdown in year 1
- Time to ATH, time to ATL
- Excess return vs benchmark (see below)
- `status` at day 365 (live / delisted / < $100k mcap)

**Baseline / control:**
- Compute excess return vs a benchmark: ETH (default) and a market-cap-weighted basket of contemporaneous launches.
- Run the same metrics on the unaudited / small-firm-audited control cohort.

**Aggregated cuts:**
- By auditor (ToB vs OZ vs Certik vs control)
- By audit-to-launch gap (< 3 mo vs 3–6 mo vs > 6 mo)
- By sector (DEX, lending, perps, etc.)
- By chain class (ETH mainnet, L2, alt-L1)
- By launch-year cohort (controls for market regime)

**Survivorship handling:**
- Delisted / dead tokens are kept in the dataset with `status = delisted` and final return marked as -100% (or last observed price if migrated).
- Report dropout rate per cohort alongside returns — a cohort with high dropout but strong survivor returns is *not* outperforming.

**Statistical reporting:**
- Always show n, median, IQR, and distribution — not just means.
- Note where n < 10 and treat those numbers as directional only.

---

### Phase 4 — Output

- Parquet dataset (`output/tokens.parquet`) — full per-token record.
- Summary stats table (`output/summary.csv`) — per-cohort returns + dropout.
- Charts: return distributions, auditor comparison box plots, time-series overlays vs ETH.
- Markdown report (`output/report.md`) generated from a Jupyter notebook or plain template — includes a **Limitations** section.

---

### Limitations (to be carried in the final report)

- **Selection bias:** top auditors are hired by well-funded, late-stage teams. Any observed "audit effect" likely confounds with team quality, raise size, and VC backing. Where possible, control with `launch_funding_usd` and `vc_backed`.
- **Small samples:** per-auditor cohorts can be small. Treat per-cell results as directional unless n ≥ 30.
- **Audit ≠ safety:** an audit doesn't certify a token will perform; results speak to correlation, not causation.
- **Source bias:** public audit registries skew toward firms that publish reports. Private audits (common with ToB, Spearbit) may be undercounted.
- **TGE price ambiguity:** even with the 7-day VWAP definition, low-liquidity launches add noise.

---

### Tech Stack

- **Python** — pandas, requests/httpx, matplotlib + plotly
- **SQLite** — cache for API responses + protocol registry
- **Parquet** — analysis-ready dataset
- **DefiLlama Coins API** — primary price source (free, no auth)
- **GeckoTerminal API** — early-life pool OHLCV (free, no auth)

---

### Folder Structure

```
token-scanner/
├── data/
│   ├── protocols.csv          # seed dataset (address-keyed)
│   ├── cache.sqlite           # API response cache
│   └── prices/                # raw per-token parquet
├── src/
│   ├── fetch_protocols.py     # seed loader + DeFiLlama metadata
│   ├── fetch_prices.py        # DefiLlama + GeckoTerminal hybrid fetcher
│   ├── analyze.py             # returns, drawdowns, cohorts, baselines
│   ├── visualize.py           # charts
│   └── report.py              # builds output/report.md
├── output/
│   ├── tokens.parquet
│   ├── summary.csv
│   └── report.md
├── notebooks/                 # exploratory analysis
├── requirements.txt
└── README.md
```
