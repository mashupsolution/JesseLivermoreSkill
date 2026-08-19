# Data Acquisition and Integrity

> When to read this file: **first, before any Path B trade plan** — and whenever price or volume data must be sourced, whenever two sources disagree, or when deciding how many sessions of history are enough.

Every level in this method is a number taken off a tape. A pivotal point computed from bad data is not a weaker signal — it is a confidently wrong one. This file is the contract the data must satisfy before the analysis in `02`–`08` is allowed to run.

**The failure this file exists to prevent is not "I couldn't find the data." It is "I found data, it was wrong, and nothing stopped me."**

---

## The Data Contract

**Core: the method has hard data requirements. They are not preferences — each one is demanded by a specific rule in another file.**

| Requirement | Why | Demanded by |
|---|---|---|
| **≥12 months of daily closes** | The Market Key's six-column state cannot be built from a fragment | `03` |
| **OHLC per session** | The one-day reversal needs high and close against the prior session | `04` |
| **Volume per session, plus a declared average window** | The "50%+ above average" confirmation test | `03`, `04` |
| **Index level and recent trend** | Step 1 of the top-down sequence | `02` |
| **≥2 sister stocks, same session** | Sister confirmation | `02` |
| **Group / sector membership** | The leadership check | `02` |
| **Instrument status and price bands** | They determine whether your stop can actually fill | `06` |

Why 12 months specifically: the Market Key's thresholds (~15–20% for a natural reaction) mean a stock can move inside a single state for months. Thirty sessions can show you a clean downtrend that is in fact a normal reaction inside a larger uptrend — or the reverse. **The window must be longer than the state it is trying to classify.**

---

## Data Tiers

**Core: you may always analyse. You may not always claim precision. Declare which one you are doing.**

| Tier | Requires | Permits |
|---|---|---|
| **FULL** | Everything in the contract above | Complete Path B trade plan with quoted entry, stop and add levels |
| **PARTIAL** | ≥3 months OHLCV + an index reading + ≥1 sister stock | Trade plan, explicitly labelled; Market Key state marked **provisional** |
| **THIN** | <3 months, or closes without volume, or no index reading | Path A quick screen only. Levels may be described, never quoted as precise |

**Rules for the tier:**
- It is **stamped in the output**, in the `## Data Provenance` section, on every analysis.
- It is **never silently upgraded.** If you retrieved 30 sessions, the tier is PARTIAL even if the conclusion feels obvious.
- Reaching for a higher tier is a data problem with a data solution — go get more sessions. It is not a judgement call.

---

## Integrity Rules — Fail Closed

**Core: a source that returns something is not a source that returned the truth. Each of these rules exists because it has already bitten.**

### R1 · Never trust a summary statistic's sign

Derive every percentage yourself, from two raw closes you can see.

> **Where this bit.** A Vietnamese data site displayed *"Thay đổi giá 1M (%) — 12.24%"*. The sign was carried by colour and an arrow glyph. Text extraction dropped both. The true figure was **−12.24%** (4,900 → 4,300). Read as +12.24%, the stock flips from a six-week downtrend to an uptrend, and every downstream conclusion — line of least resistance, leadership, verdict — inverts.

The tell was arithmetic, not judgement: 4,900 → 4,300 is −12.24%, and the magnitude matching exactly is what identified the sign. **Any summary statistic whose sign you cannot verify against raw prices is unusable.**

### R2 · Cross-check derived against stated

`close_t / close_{t−n} − 1` must agree with the published figure. If it does not, discard the published one and say which you used.

This is the same idea a production parser applies mechanically: reject any row where the stated `change` and `changePct` disagree with `matched − reference`, rather than trusting the columns. Do it by hand and the sign class of error cannot survive.

### R3 · Two sources for any level you will trade

On disagreement, prefer the source whose own columns are internally consistent under R2, and **name the one you used**.

> **Where this bit.** For the same session, one source reported a close of 4,100 and another 4,200. The second published a change column (+100, +2.44% from 4,100) that was internally consistent; the first did not. The second was used, and the conflict was disclosed.

### R4 · Declare the average-volume window

The confirmation test is "volume 50%+ above average." That is meaningless without saying *which* average.

> **Where this bit.** Two sources gave 10-session average volume for the same day as **553,600** and **691,200**. The session in question traded **665,700** — *above* average on one and *below* on the other. That single unstated choice decides whether a breakout is confirmed or rejected.

Prefer computing the average yourself from the OHLCV series you already have. State the window length.

### R5 · Units and scale

Verify the price scale before using any number.

- Vietnamese sources quote both in **nghìn đồng** ("4.30") and **đồng** ("4,300") — a 1000× difference presented identically to a careless read.
- Vietnamese and European formats use the decimal comma; "1.234,5" and "1,234.5" are the same number written two ways.
- **The check:** market cap ÷ shares outstanding should reproduce the quoted price. If it does not, your scale is wrong.

### R6 · Adjusted vs. unadjusted

Splits, bonus issues and stock dividends silently invalidate historical pivotal points — a prior high at 100 becomes 50 on an adjusted series while the *unadjusted* chart still shows resistance where traders remember it. State which series you are on, and do not mix them within one analysis.

### R7 · Schema drift is a failure, not data

If a response yields fewer rows or fields than expected, treat it as a failed fetch and re-source. Do not analyse the fragment.

> **Where this bit.** An endpoint called with the wrong parameters returned **HTTP 200** with the body `[[],[],[],[0]]`. A success status carrying an empty payload is the most dangerous response there is, because it does not look like an error. **Check the payload, not the status code.**

### R8 · Confirm the session date

Check that the date on the page or in the payload is the session you believe you are reading. Weekend and holiday queries silently return the last trading day; some pages cache an older session in a header while the table below is current.

---

## The Source Ladder

**Core: work down the ladder. Each rung costs more calls and returns less structure than the one above it.**

```
1. Structured JSON endpoint      ← best: complete, signed, machine-readable
2. Browser render of the data page  (preview_start → get_page_text)
3. WebFetch                      ← fails on most finance hosts
4. WebSearch                     ← CONTEXT AND NEWS ONLY. Never a price level.
```

Rung 4 deserves emphasis: search results summarise, round, and drop signs. **Never take a tradeable level from a search snippet.** Use search for market narrative, sector context and company events — then go to rung 1 or 2 for numbers.

### Finding the structured endpoint

Most finance sites render from a private JSON API. The reliable way to find it:

1. Open the data page in the browser.
2. Run `performance.getEntriesByType('resource').map(e => e.name)` and filter for `api`.
3. The endpoint the page itself called is in that list, with its real path and parameters.

This is faster and more reliable than guessing paths, and more reliable than the network-request tool, which frequently records nothing. It is how the working endpoint in the Vietnam profile below was found after eight guessed paths all returned 404.

Two constraints on private APIs: they are **undocumented and may change without notice**, and they are usually **CORS-locked to their own origin** — you must call them from a browser page on that host, not with WebFetch. Always keep the HTML page as a fallback, and be courteous with request volume.

### Known Failure Modes

| Symptom | Cause | Fix |
|---|---|---|
| WebFetch returns **403** | Bot protection on the host | Use the browser tools instead |
| Browser shows **"Just a moment…"** | Cloudflare challenge | Different source. Do not retry — it will not clear |
| Query params vanish, URL lowercased | Host 301-redirects to a canonical URL and drops the query string | Call from a page already on the target origin, or use a param-free source |
| **Wrong instrument** in the response | A parameter was stripped and the server applied its default | **Verify the symbol inside the payload.** A request for a stock that returns index data looks like success |
| `read_page` empty, viewport 0×0 | Renderer not sized | `resize_window`, or use `get_page_text` |
| HTTP 200 with empty arrays | Wrong or missing required parameter | R7 — treat as failure |
| Percentages arrive unsigned | Extraction dropped colour, arrows or CSS classes | R1 + R2 |
| Path 404s but the resource exists | Path segment order differs from the obvious guess | Discover the real path via `performance` entries rather than guessing |

---

## Market Profiles

### Vietnam

**Verified data recipes.** All calls below must be issued from a browser page on the same origin.

| Need | Recipe |
|---|---|
| **OHLCV history** | `GET https://api2.simplize.vn/api/historical/quote/prices/{SYMBOL}?page=0&size=260` — one call returns 260 sessions with `date`, `priceOpen/High/Low/Close`, **signed** `netChange` and `pctChange`, `volume`, and foreign buy/sell flows. Thousands of rows are available via `size`/`page`. This one call satisfies most of the data contract |
| **Current quote + bands** | `GET https://api2.simplize.vn/api/historical/quote/{SYMBOL}` — returns `priceFloor`, `priceCeiling`, `priceReference`, `priceAverage`. The floor and ceiling are what make the stop-feasibility check below possible |
| **Index** | `POST https://finance.vietstock.vn/data/KQGDThongKeGiaPaging` with `code`, **`catID`**, `fromDate`/`toDate` in **dd/mm/yyyy**, `page`, `pageSize`, and the `__RequestVerificationToken` read from a page on that host. Omitting `catID` returns `[[],[],[],[0]]` — see R7 |
| **Sister stocks / group** | The "cùng ngành" (same industry) table on a cafef stock page lists peers with prices and same-session changes |

**Note the path-order trap:** the history endpoint is `quote/prices/{SYMBOL}`, **not** `quote/{SYMBOL}/prices`. The latter returns 404.

**Microstructure that changes the trade plan:**

| Feature | Consequence |
|---|---|
| **Daily price bands** — HOSE ±7%, HNX ±10%, UPCoM ±15% | A gap can jump your stop entirely. The 10% rule assumes you can exit at your number; here you often cannot |
| **No retail short selling** | When the line of least resistance points down, the actionable position is **cash, not short**. The short playbook in `08` is unavailable — say so rather than proposing it |
| **T+ settlement** | Shares are not sellable the same session they are bought. The time stop in `04` must be measured in settled sessions |
| **Foreign ownership room** | A stock at its foreign limit loses a category of marginal buyer. Falling foreign room is a demand signal |
| **Warning tiers** — cảnh báo, kiểm soát, hạn chế giao dịch | Restricted stocks may trade only on certain sessions, which breaks the daily-close record the Market Key requires |
| **UPCoM liquidity** | Turnover of a few billion VND per day means your own order moves the price. **Size for the exit, not the entry** |
| **Quote scale** | Boards show nghìn đồng, APIs return đồng. R5 applies constantly |

> **Worked example — why bands matter for stops.** On 23/07/2026, HBC opened at 3,700 against a prior close of 4,300 — roughly −14%, near the UPCoM floor — and closed the session back at 4,300. Any stop between those two prices would have filled at the gap, not at the level. A trader who believed their risk was 5% took 14%. This is the specific reason the 10% rule in `06` needs a local caveat: **on a banded, thin market, your stop is a request, not a guarantee.**

### United States

| Need | Approach |
|---|---|
| OHLCV history | Any broker or major finance API. Confirm adjusted vs. unadjusted per R6 |
| Index | S&P 500 and Nasdaq levels plus breadth; leadership requires knowing *which* names carry the index |
| Sister stocks | Sector ETF constituents, or the peer list on any quote page |

**Microstructure:**

- **Consolidated tape.** Volume is aggregated across venues, so absolute figures are large but comparable over time. Use **relative volume against the stock's own trailing average** — the R4 discipline matters more here, not less.
- **Volume contamination.** Passive fund flows, options-hedging and index rebalancing produce large prints with no directional conviction. Discount rebalance days entirely rather than reading them as breakouts.
- **Extended-hours prints** must be excluded from the Market Key, which is built on the regular-session close. Livermore's reason still holds: the close is the price at which participants will carry a position overnight.
- **No daily price bands** (only market-wide circuit breakers), so gaps are continuous but stops usually fill near the level — the VN caveat above does not apply.
- **Short availability and borrow cost** are real inputs to the short playbook in `08`. A hard-to-borrow name can be structurally un-shortable regardless of how good the setup is.

### Crypto

**The structural problem: 24/7 trading means there is no natural close, and the Market Key is built entirely on closes.**

Before any Market Key reading, **declare a session boundary** — for example 00:00 UTC daily — and state it in the output. Without one there are no closes, therefore no six-column state, therefore no pivotal points. This is not a formality; different boundaries produce different trend classifications on the same data.

| Feature | Consequence |
|---|---|
| **Fragmented volume** | Volume differs by venue and much of the reported total is unreliable. Pick **one named venue** for the 50%-above-average test and use it consistently |
| **No bands, no halts** | Gap risk is continuous and permanent. The VN stop caveat applies at all times, including weekends when liquidity thins |
| **Perpetual funding** | A carry cost on the short side, and a crowding signal — extreme funding indicates a one-sided book |
| **No sector/group structure** | The sister-stock check in `02` maps imperfectly. Use correlated majors or a sector basket, and state that the analogy is looser than in equities |
| **Weekend sessions** | Thin weekend tape produces breakouts that fail on Monday. Weight weekday confirmation higher |

---

## Sister-Stock and Group Discovery

**Core: sister data must be same-session. Last week's peer prices confirm nothing.**

Where to find comparables:
- The "same industry" / "related stocks" table on the instrument's own quote page — usually the fastest source, and it typically carries the current session's change alongside each peer.
- Index or sector-ETF constituent lists.
- The company's own competitor disclosures in its annual report, for cases where the site's classification is too broad.

**Quality bar:** a sister stock must face the same demand conditions. Two construction contractors are sisters; a contractor and a cement producer are in the same supply chain but not the same demand pool. Prefer two close analogues over five loose ones.

**What to record for each:** current price, same-session change, and whether it is above or below its own recent range. That is enough to run the confirmation table in `02`.

---

## The Data Provenance Output

Every analysis carries this block. It is required, and it is the mechanism that makes the tier and the integrity rules visible rather than assumed:

```
## Data Provenance
- Source(s):          [name each, and what came from which]
- Date range:         [first session – last session]
- Sessions retrieved: [N]
- Average window:     [e.g. 20-session, computed from the retrieved series]
- Price series:       [adjusted / unadjusted]
- Tier:               [FULL / PARTIAL / THIN]
- Conflicts:          [any source disagreement, and which was used and why]
- Not obtained:       [anything in the contract that is missing]
```

**The last two lines are the important ones.** An analysis that silently omits what it could not get is indistinguishable from one that had everything.

---

## When This Does Not Apply

**The user supplies the data or the chart directly.** Skip the source ladder — but still run the integrity rules on what they gave you. Check the scale (R5), ask whether the series is adjusted (R6), and confirm the date range covers more than the state you are classifying. A user-supplied fragment is still a fragment, and the tier is still THIN.

**A conceptual question with no instrument attached** — "what is a continuation pivot?" — needs no data at all. Route to the relevant reference file and answer directly.
