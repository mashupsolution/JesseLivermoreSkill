# Setup Playbooks and the Failure Record

> When to read this file: when a concrete setup needs to be matched to a named playbook with full entry/stop/add/exit mechanics; when the user asks "what pattern is this"; or when reviewing a trade that went wrong and needing a historical precedent for the mistake.

The first half of this file is the method applied — six setups, each specified end to end. The second half is Livermore's own record, including the failures, because the rules in this skill were written by a man who broke them and can only be understood through what breaking them cost.

---

# Part One · The Playbooks

Every playbook follows the same skeleton, and none of them override the prerequisites: the market-condition check in `02-market-conditions-leadership.md` comes first, always. A perfect pattern in a choppy market is not a trade.

---

## Playbook 1 · Consolidation Breakout

**The bread-and-butter setup. Highest frequency, highest reliability, the natural place to build size.**

**Preconditions**
- General market trending in the direction of the trade
- Stock is a leader in a leading group; sister stocks in agreement
- A prior advance exists — this is a *continuation*, not a base off a bottom

**The pattern**
- Price advances, then trades sideways in a defined range for two to six weeks
- The range **contracts** — each swing within it narrower than the last
- **Volume declines through the consolidation.** This is the essential tell: sellers are exhausted, not accumulating
- The range's upper boundary is the pivotal point

**Entry**
- Trigger: a **close** above the range high on volume clearly exceeding the prior several sessions
- Enter the probe on that close, not on the intraday touch
- Confirmation target: price should carry roughly 5% or more beyond the level (the three-point rule, translated) without falling back inside

**Stop**
- Danger point: below the range low
- If that distance exceeds ~10% of the entry price, reduce size until the loss at that stop is acceptable — do not widen tolerance
- Time stop: several sessions with no progress after the break

**Adds**
- First add at the next continuation pivot — a normal reaction on light volume followed by a new high on expanded volume
- Each add smaller than the last; trail the stop up behind each

**Exit**
- Trend-exhaustion signals per `06-risk-exits.md`
- Immediate exit if price closes back inside the range: the break failed

**Failure mode to watch:** the break that occurs on *ordinary* volume. It looks identical on a price-only chart and resolves back into the range far more often than not. Volume is what separates this playbook from a coin flip.

---

## Playbook 2 · Reversal Pivotal Point

**The highest-reward and lowest-hit-rate setup. Probe size only. Never a full commitment.**

**Preconditions**
- An established downtrend (for a long reversal) that has run long enough to be widely accepted
- Market-wide bottoming signs from `02-market-conditions-leadership.md`: bad news stops hurting, declines come on lighter volume, new leaders appear
- You are willing to be wrong two or three times before being right once

**The pattern — the full four-step sequence**
```
1. An intermediate rally off the low, on clearly increased volume
2. A correction that does NOT undercut the rally's starting point   ← the diagnostic
3. A second, larger rally on significantly higher volume
4. A break through the prior downtrend's last swing high
```
Step 2 is where the setup is won or lost. A market that can correct without making a new low has exhausted its sellers. If the correction takes out the low, the sequence resets — there is no trade.

**Entry**
- Probe on the step-4 break, on volume expansion — Livermore's descriptions of reversal-pivot volume run 50%–500% above average
- **Probe size only.** This is explicitly the setup where Livermore said to buy small and add only if it works

**Stop**
- Danger point: below the step-2 correction low
- Tight, because that low is what defined the setup — if it breaks, the sequence is invalid

**Adds**
- **None immediately.** Add only at the first *continuation* pivot after the new trend establishes itself
- The reversal buys you a seat; the continuations buy you size

**Exit**
- Any return below the step-2 low
- Failure to follow through within days of the step-4 break

**Failure mode to watch:** the whole setup is an attempt to catch the exact moment when counter-trend becomes with-trend. Before step 4 confirms, you are doing exactly what `01-speculation-philosophy.md` forbids. That is why the size is minimal and the stop is tight — the setup's expected value comes from the rare occasions it works, not from its hit rate.

---

## Playbook 3 · Continuation Pivot Add

**Not an initial entry — the mechanism by which a working position becomes a large one.**

**Preconditions**
- An existing position, **currently profitable**
- The 3→4 cycle from `04-timing-confirmation.md` has been repeating cleanly
- Market and group still supporting

**The pattern**
- Position advances (stage 2)
- Normal reaction: modest retracement on **contracting** volume (stage 3)
- The reaction holds above the prior pivotal point
- Volume expands and price makes a **new high** (stage 4)

**Entry (the add)**
- Trigger: the new high on expanded volume
- Size: smaller than the previous tranche, without exception
- Livermore's restriction: confine serious pyramiding to the **early phase** of the move. Do not add far from the original base

**Stop**
- Trail the stop for the **entire position** up beneath the reaction low
- After two or three adds the original probe is typically risk-free — this is the mechanical reason the pyramid is safer than the equivalent single position, and it depends entirely on the stop actually being trailed

**Exit**
- Same exhaustion signals as any position
- If the reaction comes on *heavy* volume instead of light, do not add — that is distribution, and it is a warning rather than an opportunity

**Failure mode to watch:** the late, large add. A trader who has been right three times feels certain by the fourth and sizes it accordingly. A single normal reaction then converts a profitable campaign into a losing one. The rule that each add is smaller exists precisely to make this impossible.

---

## Playbook 4 · One-Day Reversal Exit

**Not an entry — a mechanical exit trigger, and the most reliable single-session signal in the method.**

**Preconditions**
- A position that has already run substantially
- The move is extended relative to its own base

**The pattern — all three conditions in one session**
```
1. Session high ABOVE the previous session's high
2. Session close BELOW the previous session's close
3. Volume HIGHER than the previous session
```

Buyers pushed to a new extreme and were overwhelmed by supply within the same session. On heavy volume, at the end of an extended run, this is distribution made visible.

**Action**
- Exit the position, or reduce it sharply
- Do not wait for the trailing stop
- Do not seek an explanation first — the reason arrives after the move

**What it is not**
- Not a short entry by itself. Reversing requires the full sequence in Playbook 2 and the conditions in `06-risk-exits.md`
- Not meaningful in the middle of a base or after a modest advance. Context is the whole signal — a one-day reversal early in a move is noise

**Related signal — stagnation:** heavy volume with no price progress across several sessions carries the same meaning more slowly. The advance is being absorbed. Treat it as an equivalent warning.

---

## Playbook 5 · Group Rotation Entry

**Trading the handoff of leadership from one industry group to another.**

**Preconditions**
- The general market is trending
- The current leading group shows narrowing participation and stalling leaders
- A different group begins producing new highs against that backdrop

**The pattern**
- The old leading group's best names stall at highs; second-tier names in it fail their breakouts
- A new group's **strongest** member breaks out first, on expanding volume
- Its sister stocks follow within days — this is the confirmation that a group, not a company, is moving
- Money is visibly leaving one group and entering another

**Entry**
- Trade the **new group's leader**, on its own consolidation breakout (Playbook 1)
- Enter **after** the new leader confirms, never in anticipation of the rotation
- The rotation thesis raises your conviction; it does not replace the pivotal point

**Stop**
- Standard: below the breakout base
- Additional invalidation: if the sister stocks do not follow within a few sessions, the "rotation" was one company's news. Exit

**Adds**
- Standard continuation pivots (Playbook 3), with an additional condition: group breadth must still be expanding, with more names in the group making new highs, not fewer

**Failure mode to watch:** the laggard trap in reverse. Traders anticipating rotation buy the beaten-down group *before* any leader confirms, reasoning that it "must" be next. Rotation is confirmed by a leader breaking out, never by a group being cheap or oversold.

---

## Playbook 6 · The Short Setup

**The mirror of Playbook 1, with asymmetries that must be respected rather than mirrored.**

**Preconditions**
- General market in a confirmed downtrend — shorting in an uptrending market is fighting both the group and the tape
- The stock is a **leader on the way down**: first to break support, weakest in a weak group
- Sister stocks confirming the group's breakdown

**The pattern**
- A prior decline, then a consolidation or weak rally that fails to reach the prior high
- Volume expands on declines, contracts on rallies — the inverse of a healthy uptrend
- The consolidation's lower boundary is the pivotal point

**Entry**
- Trigger: a **close** below the range low on expanded volume
- Three-point-rule confirmation: price should carry ~3 points or more (≈5%+) below the level before any significant bounce. A break that immediately bounces was false

**Stop**
- Danger point: above the consolidation high
- Same 10% ceiling; same rule that a too-wide danger point means less size, not more tolerance

**Adds**
- At continuation pivots on the way down: a natural rally on light volume, then a new low on expanded volume
- Each add smaller

**Exit**
- Cover on a bottom reversal sequence (Playbook 2 inverted), a capitulation volume spike with a close well off the low, or a failure to make new lows after a natural rally

**The asymmetries — do not simply mirror the long playbook:**

| | Long side | Short side |
|---|---|---|
| **Speed** | Advances are gradual | Declines are faster and more violent. "A large part of a market movement occurs in the last forty-eight hours" |
| **Loss profile** | Bounded at 100% | **Unbounded.** A short can lose more than the capital committed |
| **Squeeze risk** | None | Crowded shorts produce sharp, mechanical rallies unrelated to the trend |
| **Carry** | None | Borrow costs, hard-to-borrow recalls, dividend liability |
| **Structural drift** | With you over long horizons | Against you |

**The practical consequence:** shorts get **smaller** size and **tighter** stops than the mirror-image long. Livermore's largest gains were on the short side, in 1907 and 1929 — both during genuine market-wide collapses, not against individual strong stocks in a rising market. Shorting is a market-condition trade first and a stock-selection trade second.

---

## Playbook Selection Table

| What you are looking at | Playbook | Size |
|---|---|---|
| Uptrend, tight range on declining volume | 1 · Consolidation breakout | Standard probe → pyramid |
| Extended downtrend showing bottoming signs | 2 · Reversal pivot | **Probe only** |
| Existing winner, normal reaction just completed | 3 · Continuation add | Smaller than the last tranche |
| Extended winner, new high sold off hard on volume | 4 · One-day reversal | **Exit** |
| Leadership visibly changing hands between groups | 5 · Group rotation | Standard, after confirmation |
| Downtrending market, weak stock in a weak group | 6 · Short setup | Reduced size, tighter stop |
| None of the above | — | **No trade.** Go fishing |

---

# Part Two · The Failure Record

Livermore's rules are not theory. Each was extracted from a specific, expensive event. The successes show the method working; the failures show what happens when it is abandoned — and the failures are the more instructive half.

---

## 1907 · The Method Working

**What happened:** Livermore read a market-wide condition — overextended credit, a tape that had stopped responding to good news — and positioned short ahead of the panic. When the collapse came, he was already in it and made a fortune measured in millions of 1907 dollars.

**What the method contributed:**
- **Top-down analysis first.** The trade was on the general market, not on a stock. Step 1 of the sequence in `02-market-conditions-leadership.md` was the whole trade.
- **Confirmation over prediction.** He had a bearish view for some time but positioned on the tape's behavior, not on the view.
- **Sizing followed evidence.** He built the position as the market kept proving him right.

**The lesson he drew from it himself:** at the height of the panic he was told, and agreed, that continuing to press the short side could break the market entirely — and he covered. The trade that made him famous ended on a judgment call, not on a signal. This is the earliest evidence that his method and his execution were separable.

---

## 1929 · The Method at Its Peak

**What happened:** Livermore shorted the 1929 crash and emerged with a fortune commonly reported at around **$100 million** — one of the largest single speculative results ever recorded.

**What the method contributed:**
- **Market condition first, again.** He identified a topping process — narrowing leadership, deteriorating volume behavior, failed new highs — before the break.
- **Probe and pyramid.** He tested the short side with small positions, was wrong initially, took the losses, and re-established when the tape confirmed.
- **Patience.** The position that paid was built over an extended period, not entered on a single call.

**The uncomfortable part, stated honestly:** his initial short timing was wrong. He probed early, lost, and had to re-engage. The result depended on the small-probe structure that let him be wrong repeatedly at low cost — Playbook 2's discipline, applied at scale. Without it, being early in 1929 would have destroyed him before the crash arrived.

**The second uncomfortable part:** by his own accounts and those of biographers, some of his edge came from privileged information and pool activity that was standard practice then and is illegal now. **Do not attempt to reconstruct that portion of his edge.** The tape-reading method transfers; the information channels do not, and reproducing them today would be securities fraud.

---

## 1934 · The Bankruptcy

**What happened:** Five years after the largest speculative win on record, Livermore filed for bankruptcy in March 1934, listing roughly **$2.5 million in debts against about $84,000 in assets.** It was his third bankruptcy — he had also been wiped out in 1908 after a cotton speculation and again in 1915.

**The rule-by-rule audit** — this is the most useful table in this skill:

| Rule | Where it lives | How he broke it |
|---|---|---|
| **Never average down** | `04-timing-confirmation.md` | The 1908 cotton failure is the textbook case: he held and added to a losing cotton position against the tape, on the advice of an expert he respected — violating the tip rule and the averaging rule simultaneously |
| **Never take a tip** | `07-psychology-discipline.md` | The cotton disaster began with another man's opinion, adopted in place of his own analysis |
| **Trade only when conditions are favorable** | `02-market-conditions-leadership.md` | The 1915 ruin came from trading through flat, directionless markets — precisely the condition his own rule says to sit out |
| **Withdraw 50% of profits** | `05-position-sizing-pyramiding.md` | He repeatedly redeployed nearly all trading capital rather than banking it. The rule appears in his book because he did not follow it |
| **Cut losses immediately** | `06-risk-exits.md` | The large losses were not single bad trades but positions held past the point where the thesis had failed |
| **Never expose yourself to ruin** | `05-position-sizing-pyramiding.md` | Bankrupt three times is the definition of the rule being absent |
| **Emotional control** | `07-psychology-discipline.md` | The re-engagements after losses show the revenge pattern operating at the largest possible scale |

**The environmental factor, for completeness:** the SEC was created in 1934, outlawing the pool operations and information practices that had been part of his edge. His method's edge genuinely shrank. But regulation does not explain averaging into losers, trading in flat markets, or failing to bank profits — those were violations of rules he had already written down.

**What this case is evidence for:** knowing the rules and following them are unrelated skills. Livermore possessed the clearest statement of trading discipline of his generation, in writing, and the record of a man who did not apply it. His edge in analysis was real; his edge in execution decayed under emotional pressure, and the decay compounded.

---

## 1940 · The End

Livermore died by suicide on November 28, 1940, in New York, shortly after publishing *How to Trade in Stocks*. The book — the source of most rules in this skill — was written by a man who had already lost the fortune those rules built.

**Why this belongs in a technical reference file:** any presentation of Livermore that omits the ending produces a distorted method. The rules are correct and the temptation to treat their author as an oracle is exactly the failure the rules are designed to prevent. Livermore was not defeated by markets he failed to understand. He was defeated by the enemies he had named precisely:

> "A stock operator has to fight a lot of expensive enemies within himself."

---

## What Transfers, and What Does Not

**Transfers cleanly to modern markets:**
- Top-down analysis: market → group → sister stocks → stock
- Pivotal points as decision levels, and the reading of what happens after a level is crossed
- Confirmation over anticipation
- The probe-and-pyramid structure; adds earned by profit
- Stops anchored to levels; the dual price/time stop
- Cutting losses fast, letting winners run
- The market-condition filter and the discipline of standing aside
- All of the psychology — this is the part that has aged least

**Requires translation:**
- The 3-point and 6-point rules → percentages calibrated to the instrument's volatility (`03-pivotal-points.md`)
- The hand-kept Market Key → a closing-price swing record with a percentage filter
- Raw volume readings → relative volume, discounting index and options-driven flow
- His leverage levels → modern position sizing, which is far more conservative and should stay that way

**Does not transfer at all:**
- Privileged information and pool coordination — illegal, and a real component of his historical results
- The specific tape-reading of a ticker-tape market with no electronic execution
- Round-number pivots as *unambiguous* levels; they are now heavily gamed and prone to false breaks
- Any implication that his personal outcomes validate the aggressiveness of his sizing. They demonstrate the opposite

**The single most important transfer:** Livermore's rules are a complete and coherent system. Partial application — taking the pyramid without the stops, or the concentration without the market-condition filter — reproduces his failures rather than his successes. The failures in this file all have the same shape: one rule dropped, under emotional pressure, from a system that only works whole.
