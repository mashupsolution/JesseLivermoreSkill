# Timing and Confirmation

> When to read this file: for any entry-timing question; when the user asks "should I buy this dip / buy now or wait"; when reading volume behavior; when a position is not yet confirmed; or when explaining why anticipating a move is the most expensive habit in trading.

Livermore's edge was not stock selection. It was refusing to act until the market had already proven him right. This file is the mechanics of that refusal.

---

## Never Anticipate

**Core: enter only after the market has confirmed. Being late is a cost; being early is a loss.**

> "Don't take action with a trade until the market, itself, confirms your opinion. Being a little late in a trade is insurance that your opinion is correct."

**Why "early" is not a milder version of "right":**

| | Anticipating | Confirming |
|---|---|---|
| Entry | Before the pivotal point resolves | After it resolves |
| If wrong | You are in a position with no thesis and no natural stop | You never entered |
| If right | Slightly better price | Slightly worse price, and a defined danger point |
| Distinguishable from a bad trade? | **No** — an early entry and a wrong entry look identical | Yes |

The asymmetry is the whole argument. The premium you pay for confirmation is a few percent of entry price. The premium you pay for anticipating is the entire class of trades where the level never broke at all.

**The specific behaviors this rule forbids:**
- Buying "in anticipation of" a breakout because the range is tightening
- Buying ahead of an earnings report, a Fed meeting, a product launch, or any scheduled event
- Shorting because a move "has gone too far"
- Entering because a level is *approaching*, rather than because it broke

**The compensating comfort:** in a genuine primary move, waiting for confirmation costs you a small fraction of the total move. Real movements take time to complete — Livermore's own formulation was that they do not end the day they start. There is time to get in after the proof.

---

## The Probe

**Core: the first position is a question, not a bet. Its purpose is to ask the market whether the thesis is correct, at a cost you can afford to be wrong about.**

The probe is a deliberately undersized entry taken at the pivotal point. Livermore's own descriptions use figures like an initial 200 or 300 shares against a target position several times that size.

**The probe's logic:**
1. You have a thesis and a level. You do not yet have proof.
2. A small position converts the question from theoretical to real — you now get the market's answer immediately, with money on the line but not enough to matter.
3. If the answer is yes, you add (see `05-position-sizing-pyramiding.md`).
4. If the answer is no, the loss is trivial and you did not need a stop-loss debate to accept it.

**The immediate-profit test:**

> "If you have timed the movement correctly, your first commitment will show you a profit at the start."

This is a *timing* test, not a profit target. Livermore's reasoning: if the pivotal point was correctly identified and correctly timed, the imbalance that made it a pivotal point should assert itself almost at once. A probe that sits flat or drifts against you has answered the question — the timing was wrong, whatever the eventual direction turns out to be.

**What the probe is not:**
- Not a "starter position" you intend to average down into. Adding below the probe price is averaging down and is forbidden.
- Not a hedge against missing the move. It is either added to, or exited.
- Not permission to skip the danger point. The probe has a stop like any other position.

**Multiple probes are legitimate.** A stock can fail a probe, base again, and present a better pivotal point weeks later. Taking a second probe after the first failed is not stubbornness — it is a new trade with a new level. What is forbidden is re-entering the *same* failed trade at a worse price without a new pivotal point.

---

## The Four-Stage Price and Volume Sequence

**Core: a healthy move has a rhythm. Learn the rhythm, and any deviation from it becomes an early warning.**

Livermore was among the first to formalize volume as the confirming variable — the "fuel" behind a move, and a window into large-scale participation long before the phrase "smart money" existed.

```
Stage 1 · Strong start
  Decisive price movement off the pivotal point on unusually high volume.
  One direction, no ambiguity.

Stage 2 · Follow-through
  Price continues in the same direction for several sessions.
  Volume stays elevated or at least healthy. Momentum is confirmed.

Stage 3 · Normal reaction
  Price retraces modestly. Volume CONTRACTS.
  This is healthy — it is profit-taking, not distribution. It is not a reversal.

Stage 4 · Trend confirmation
  Within a few sessions, volume EXPANDS again and the original direction resumes,
  carrying to a new extreme.
```

**Stay in the trade as long as this cycle repeats cleanly.** Stages 3→4 repeating is what a trend *is*, mechanically. Each completed 3→4 cycle is also the natural place for a pyramid add.

### Reading Deviations

Each stage has a specific failure mode, and each is a graded warning:

| Deviation | What it means | Response |
|---|---|---|
| **Weak volume on the continuation (stage 4)** | Nobody is behind the resumption | Warning. Do not add. Tighten stop |
| **Heavy volume on the pullback (stage 3)** | This is distribution, not profit-taking | Serious warning. Reduce |
| **Pullback deeper than the prior ones** | The reaction is no longer "normal" | Serious warning. Reduce or exit |
| **Price fails to make a new extreme after the reaction** | The trend has stopped trending | Exit. The premise is gone |
| **Price moves meaningfully against the trend and the pattern breaks** | The move is over | **Exit immediately, without seeking an explanation** |

**The instruction not to seek an explanation is deliberate.** The reason for a volume change arrives days or weeks after the tape shows it. A trader who waits for the news that explains the selling exits after everyone who simply read the tape.

---

## Volume as the Confirming Variable

**Core: price says what happened. Volume says how much conviction was behind it.**

**Volume rules that carry the most weight:**

1. **Breakouts require volume expansion.** A break of a pivotal point on ordinary volume is a false break waiting to happen. Modern treatments of Livermore's method describe reversal-pivot volume as 50%–500% above average.
2. **Reactions should come on contracting volume.** Light-volume pullbacks are healthy; heavy-volume pullbacks are supply.
3. **Volume expansion with stagnant price is a warning.** Heavy trading that produces no progress means the advance is being absorbed — someone large is selling into every bid. This is the **stagnation** signal, and near a highly extended move it often marks the top.
4. **A volume spike on a reversal candle is an exit, not an entry.** The one-day reversal (below) is defined by exactly this.

**The 2020s caveat — state it honestly when relevant:** modern volume is contaminated by passive flow, index rebalancing, options-hedging, and algorithmic churn that carry no directional conviction. Relative volume against the stock's own recent average is more informative than absolute volume, and single-day spikes around index events should be discounted entirely. The principle survives; the naive reading of raw volume does not.

---

## The One-Day Reversal

**Core: a specific, mechanical danger signal. Three conditions, all on the same session.**

```
1. The session's high is ABOVE the previous session's high
2. The session's close is BELOW the previous session's close
3. Volume is HIGHER than the previous session's volume
```

The bar makes a new high and then gets sold, hard, on heavy participation. The reading: buyers pushed to a new extreme and were overwhelmed by supply within the same session.

**Where it matters:** at the end of an extended move, after a long advance. A one-day reversal in the middle of a healthy base is noise. A one-day reversal at a new high, after a stock has run for months, is one of Livermore's clearest exit signals.

**What to do with it:** it is an exit or a sharp reduction, not a short entry by itself. Reversing to the short side requires the reversal-pivot sequence in `03-pivotal-points.md`.

The mirror version at a bottom — a new low with a close above the previous close on heavy volume — is a legitimate warning to cover shorts, though bottoms more often resolve through capitulation and retest than through a single bar.

---

## The Time Element

**Core: how long a position takes to work is information, independent of price.**

Livermore treated time as a variable equal in weight to price — the 1940 book's subtitle is explicitly about combining the time element with price.

**The time stop:** if a position has not moved in your favor within a few days of entry, the timing was wrong. Exit, even if the price stop has not been touched.

**Why time deserves its own stop:**
- The pivotal-point thesis says an imbalance exists *right now*. If that imbalance existed, price would already be moving. Days of stagnation are direct evidence against the thesis.
- Capital sitting in a stalled position is capital unavailable for the trade that is actually working. The opportunity cost is real and continuous.
- A stalled position accumulates emotional attachment. Every day held makes the eventual exit harder.

**Combined with the price stop, the position has two independent kill switches:**

```
Price stop → the thesis was WRONG        (price went through the danger point)
Time stop  → the timing was wrong        (price went nowhere)
```

Either one fires, the position closes. A trader who only uses price stops will hold dead positions indefinitely inside a wide stop, which is how a portfolio fills up with capital that cannot move.

---

## Buying Dips: When It Is Legitimate

**Core: buying a reaction inside an established trend is the method. Buying a decline because the price is lower is not. The two look similar and are opposites.**

| | Legitimate — normal reaction | Illegitimate — counter-trend |
|---|---|---|
| Trend state | Established uptrend, intact | Downtrend, or trend broken |
| Volume on the decline | Contracting | Expanding |
| Depth | Comparable to prior reactions | Deeper than any prior reaction |
| Level | Holding above the prior pivotal point | Broken through it |
| Reason for entry | The 3→4 cycle is repeating | "It's down a lot" / "it's cheap now" |
| Stop | The prior pivotal point, close by | None available |

**The test that settles it:** can you name the pivotal point this entry is anchored to, and is price above it? If yes, it is a continuation entry. If the answer is "well, it's found support around here," it is a counter-trend guess.

> "Never buy a stock because it has had a big decline from its previous high."

**The safest version of buying a dip** is not buying the dip at all — it is waiting for stage 4, the volume expansion that resumes the trend, and entering on that. You pay a slightly worse price for a confirmed entry rather than a hoped-for one. That is the same trade the entire file is about.

---

## Never Average Down

**Core: adding to a losing position is the one behavior Livermore called a cardinal sin, and the one that ended him.**

Averaging down means buying more of a position that has moved against you, to lower the average cost.

**Why it is structurally fatal in this method:**
1. **It inverts the sizing rule.** Position size should scale with *evidence you are right*. Averaging down scales it with evidence you are wrong.
2. **It destroys the danger point.** The whole trade was anchored to a level. Below that level the thesis is dead — and averaging down means adding after the thesis died.
3. **It converts a bounded loss into an unbounded one.** A stop-loss caps the loss. Averaging down removes the cap, because there is no longer any price at which you admit error.
4. **Its feedback is perverse.** It works repeatedly in ranges, teaching the habit, then destroys the account once in a trend.

**Related prohibitions from the same root:**
- **Never meet a margin call.** A margin call is the market's formal notice that your position is wrong and oversized. Livermore's rule was to close the position rather than fund it. Sending more money to a losing position is averaging down with extra leverage.
- **Never move a stop away from price.** Widening a stop is averaging down with the size held constant.
- **Never "double up to get even."** This is averaging down driven by the loss, not by the tape — see revenge trading in `07-psychology-discipline.md`.

**The one legitimate-looking exception, addressed:** scaling into a *planned* range entry at pre-determined levels is a different technique and can be valid in other methodologies. It is not valid here, because this method's entries are anchored to a single level whose violation ends the trade. In the `buffett` skill, buying more of a fallen asset is often correct — the thesis there is business value, which does not change when price falls. Do not import that reasoning into a timing trade.

> "Never average losses. Let that thought be written indelibly upon your mind."
