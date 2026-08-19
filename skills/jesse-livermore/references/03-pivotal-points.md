# Pivotal Points and the Market Key

> When to read this file: whenever an entry or exit level must be identified; when the user asks about support, resistance, breakouts, round numbers, or "what price should I use"; when a trade needs a stop anchor; or when explaining how Livermore tracked price without charts.

This is the technical core of the method. Everything else — sizing, stops, pyramiding — is anchored to a pivotal point. Without one, there is no trade, because there is no level at which you are proven wrong.

---

## What a Pivotal Point Is

**Core: a pivotal point is a price at which the stock is forced to declare itself. It is not a prediction of where price will go; it is the place where price tells you.**

The idea is behavioral, not geometric. At certain prices a large number of participants have decisions pending — orders resting, positions underwater, targets set. When price reaches such a level, those decisions execute simultaneously, and the resulting imbalance reveals which side is stronger.

**The four sources of a pivotal point:**

| Source | Example | Why it matters |
|---|---|---|
| **Psychological round numbers** | 50, 100, 200, 500 | Human targets cluster there; orders pile up at round figures |
| **Prior highs and lows** | The high of the last three months | Holders trapped at the old high sell into any return to it |
| **52-week / all-time extremes** | A new all-time high | Above an all-time high, *nobody* is holding a loss. Overhead supply is zero |
| **Consolidation boundaries** | The top and bottom of a four-week range | The range's edge is where the balance between accumulated supply and demand breaks |

**The all-time-high case deserves emphasis.** Livermore's insight — later central to O'Neil's work and to modern momentum trading — is that a stock at a new high has cleared out every trapped seller. The most common amateur objection ("it's too high, I missed it") is exactly backwards: the absence of overhead supply is why the move can run.

> "One should never sell a stock because it seems high priced."

**What is not a pivotal point:** an indicator crossover, a moving average, a Fibonacci retracement, or a level you drew because the chart "looked like" it should turn there. If you cannot say *who* is making a decision at that price and *why*, it is not a pivotal point.

---

## Reversal Pivotal Points

**Core: the point at which one primary trend ends and the opposite one begins. Highest reward, highest failure rate, most confirmation required.**

A reversal pivotal point is not a single price — it is the price at which a *sequence* completes. Livermore's sequence for a bottom reversal:

```
1. An intermediate rally off the low, on clearly increased volume
2. A correction that does NOT fall below the rally's starting point   ← the critical test
3. A second, larger rally on significantly higher volume
4. A break through the prior downtrend's structure (the last swing high / the trendline)
```

Step 2 is the diagnostic. A market that can correct without making a new low has run out of sellers. That is what "the return of large money back into the market" looks like on the tape.

The top reversal is the mirror: a decline on expanded volume, a rally that fails to exceed the prior high, a second larger decline, then a break of the uptrend's last swing low.

**Volume at a reversal pivot:** Livermore looked for dramatic expansion — commonly described in modern treatments of his method as **50% to 500% above the recent average**. A reversal on ordinary volume is not a reversal; it is a reaction that will fail.

**Why reversal pivots are dangerous:**
- Most apparent reversals are not reversals. The base rate favors continuation.
- The trader is, by definition, taking a position against the established trend at the moment of entry — everything in `01-speculation-philosophy.md` about counter-trend trading applies until the reversal actually confirms.
- The psychological pull is enormous, because catching the turn is the trade every trader wants.

**The rule that makes it survivable: probe small.** Livermore's instruction for reversal pivots was to buy a small initial position and add only if it works. A reversal pivot is never a full-size entry. See `05-position-sizing-pyramiding.md`.

---

## Continuation Pivotal Points

**Core: a consolidation inside an existing trend, resolving in the trend's direction. Lower reward per entry, far higher hit rate. This is the workhorse.**

After a trend establishes itself, it does not advance in a straight line. It pauses — price moves sideways in a range while the prior advance is digested. The break out of that range, in the direction of the existing trend, is the continuation pivotal point.

**Why it is the preferred entry:**
- You are trading *with* the established trend rather than against it, so the base rate is on your side.
- The consolidation gives you a tight, obvious stop: the other side of the range.
- It is the natural place to pyramid, because a position entered earlier in the trend is already profitable when the continuation pivot appears.

**Confirmation requirement:** a true continuation breakout comes on **higher volume than the preceding several days**. A break on declining volume is the signature of a failed break — nobody is behind it.

**The relationship between the two types:** the reversal establishes that the trend has changed; the continuation confirms that the new trend will persist. Sequentially, the reversal comes first and is entered small; the continuations come after and are where the position is actually built.

```
Reversal pivot        Continuation pivots
     ↓                  ↓        ↓        ↓
  probe entry        add      add     add (each smaller)
  ────────────────────────────────────────────────→ trend
```

---

## The Three-Point and Six-Point Rules

**Core: a threshold that separates a real penetration from noise. Livermore's original numbers were calibrated to 1930s dollar prices and must be translated to percentages for modern use.**

Livermore's stated thresholds, for stocks priced around $30 and above:

| Rule | Threshold | Meaning |
|---|---|---|
| **Six-point rule** | ~6 points move from an extreme | A natural rally or natural reaction is underway — a move large enough to be recorded, but *not* a trend change |
| **Three-point rule** | ~3 points beyond a pivotal point | The penetration is genuine; the trend is confirmed in that direction |

**The essential translation.** A 3-point move on a $30 stock is 10%. A 3-point move on a $600 stock is 0.5%. Using the raw point figures on a modern tape produces nonsense. Convert to percentage of price:

- Six-point rule ≈ **a reaction or rally of roughly 15–20% from the extreme** signals a natural (not trend-changing) move
- Three-point rule ≈ **a penetration of roughly 5–10% beyond the pivotal point** confirms the break

Note this is far wider than the fractional-percent "breakout" thresholds common in modern trading. That is intentional: **the threshold exists to filter false breaks, and its whole value is that it is wide.** A trader who accepts a 0.1% penetration as confirmation will be whipsawed on nearly every level.

**Flag this honestly:** the percentage conversions above are modern interpretations of Livermore's point rules, not figures he published. Calibrate to the instrument's actual volatility — a 5% penetration means something very different on a utility than on a small-cap biotech. The principle Livermore stated is the durable part: *require a penetration large enough that noise cannot produce it.*

**The downside application of the three-point rule:** if a stock breaks below a pivotal point, it should sell **three points or more** below that level before any significant bounce, if the decline is genuine. A break that immediately bounces was a false break — and a false break in the opposite direction is itself a signal.

---

## The Livermore Market Key

**Core: Livermore had no charts. He kept a hand-written record of prices in six columns, and the act of maintaining it was what let him see the trend.**

He recorded prices by hand in a ledger — using ink for trend entries and pencil for the natural oscillations, so that a glance at the page told him which state the stock was in. The point was never the bookkeeping. It was that maintaining the record forced daily engagement with the actual price action, unfiltered by opinion.

### The Six Columns

| # | Column | State it represents |
|---|---|---|
| 1 | **Secondary Rally** | A weak bounce inside a downtrend |
| 2 | **Natural Rally** | A normal bounce off a low, not a trend change |
| 3 | **Upward Trend** | The primary trend is up — **the only long-position state** |
| 4 | **Downward Trend** | The primary trend is down — **the only short-position state** |
| 5 | **Natural Reaction** | A normal pullback in an uptrend, not a trend change |
| 6 | **Secondary Reaction** | A weak decline that has not yet become a downtrend |

**The position rule that falls out of the six states:**

```
Upward Trend      → hold long
Downward Trend    → hold short
All four others   → no position. Hold cash and wait
```

Four of six states are "stand aside." This is the structural expression of the patience principle: the record itself tells you that most of the time you should not have a position.

### The Recording Rules

The mechanics, stated in their simplest form:

1. **In an uptrend**, record a price in the Upward Trend column only when the close is **higher than the last highest close** recorded there. Lower closes are not recorded at all — they are noise.
2. **When price falls significantly** from that highest close (the six-point / ~15–20% threshold), the stock enters the **Natural Reaction** state. Now record only closes **lower than the last lowest close** in that column.
3. **When price then rises significantly** from that lowest close, the stock enters the **Natural Rally** state. Record only closes **higher than the last highest close** in that column.
4. **The two numbers that matter** are now fixed: the highest close in the Upward Trend column, and the lowest close in the Natural Reaction column. These are your pivotal points.
5. **Resolution:** if the Natural Rally exceeds the Upward Trend high, the uptrend has resumed — record in Upward Trend again. If instead price falls below the Natural Reaction low, the trend has turned — the record moves to Downward Trend.

The Downward Trend side is the exact mirror.

**What the record gives you that a chart does not:**
- It is **closing-price based**, so intraday spikes and stop-runs cannot move it. Livermore was explicit that the close was the honest price — the price at which participants were willing to carry a position overnight.
- It is **threshold-filtered**, so minor fluctuations are structurally excluded rather than requiring willpower to ignore.
- It produces **exactly two live levels** at any moment. There is no ambiguity about where the decision points are.
- Maintaining it **daily** enforces engagement without inviting action, which is the opposite of a screen full of indicators.

**The modern equivalent:** a swing-high / swing-low record with a percentage filter — functionally a point-and-figure or ZigZag construction using closes. That is a legitimate implementation. What is not legitimate is skipping the record and eyeballing a chart, because the eye will find whatever level the current opinion needs.

> Livermore's own summary of why he kept it: the record told a story that was unmistakable, and the story did not care what he thought.

---

## The Danger Point

**Core: the price at which the trade's premise is dead. It is identified before entry and it never moves.**

The danger point is the level at which the pivotal point has failed. For a long entered on a break above resistance, it is a return decisively back below that resistance. For a long entered off a continuation range, it is the bottom of the range.

**Its three jobs:**
1. It is the **stop-loss location** — see `06-risk-exits.md`.
2. It is the **thesis test**. Once price is through it, the reason you took the trade no longer exists; there is nothing left to be patient about.
3. It **sizes the position**. Distance from entry to danger point, divided into your maximum acceptable loss, gives the position size. This is why the level must be identified *before* entry, not after.

**The rule that makes it work: the danger point never moves against you.** Trailing it in the direction of profit is correct. Widening it because price approached it is the behavior that turns a planned small loss into an unplanned large one.

---

## What a Failed Pivot Means

**Core: the most valuable information in the method is what the stock does *after* it crosses the level.**

> "If you have timed the movement correctly, your first commitment will show you a profit at the start."

This is the single most useful diagnostic Livermore offers, and it has three outcomes:

| After crossing the pivotal point | Reading | Action |
|---|---|---|
| **Breaks through and runs** on expanded volume | Thesis confirmed | Hold. Prepare to add at the next continuation pivot |
| **Crosses, then stalls** — no follow-through, volume dries up | Thesis unproven, timing wrong | Exit or reduce. Do not "give it time" |
| **Crosses, then reverses back through the level** | Thesis dead; the break was false | **Exit immediately. Consider the opposite side** |

**The third row is the one traders ignore, and it is the most important.** A failed breakout is not a neutral event — it is a signal in the opposite direction. Everyone who bought the break is now trapped and will sell into any bounce, which supplies the fuel for a move the other way.

**Livermore's framing:** if the stock does not perform as it should after crossing the pivotal point, that itself is the danger signal. He did not require a reason. He did not wait for the price stop. The absence of expected behavior was sufficient.

**This connects directly to the time stop** in `06-risk-exits.md`: a position that has crossed its pivotal point and then done nothing for several days has already told you the timing was wrong, even though the price stop is untouched.

---

## Working Example

A stock has run from 60 to 118 over four months, then traded between 108 and 118 for three weeks on declining volume.

**Pivotal point identification:**
- Primary pivot: **118** — the top of the consolidation and the prior high. Also close to the round number 120.
- Type: **continuation** — the trend is up and this is a pause within it.
- Danger point: **108** — the bottom of the range. Below it, the consolidation has resolved downward and the premise is gone.
- Three-point-rule confirmation level: roughly **124** (~5% above 118).

**The plan before anything happens:**
- No position while price is inside the range. The range is a "stand aside" state.
- Trigger: a close above 118 on volume clearly exceeding the prior several days.
- Probe entry on that close; danger point at 108, which is 8.5% below the trigger. Size the probe so that a stop at 108 costs the account no more than the planned risk.
- Confirmation: price should carry to ~124 without falling back into the range.

**Reading the three outcomes:**
- Closes at 121 on triple volume, then 124, then reacts to 120 on light volume → **confirmed.** The reaction on light volume is the normal reaction; the next push to a new high is where the first pyramid add belongs.
- Closes at 119 on ordinary volume, then drifts at 118–119 for four sessions → **stalling.** The break was not real. Exit on the time stop; the price stop at 108 is irrelevant because the thesis already failed.
- Closes at 121, then reverses to 114 the next session on heavy volume → **failed pivot.** Exit immediately, do not wait for 108, and note that trapped buyers above 118 now make the short side worth examining.

Note what did the work: not the entry price, but the pre-identified level and the pre-committed reading of each outcome. That is the entire function of a pivotal point.
