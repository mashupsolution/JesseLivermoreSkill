# Risk Management and Exits

> When to read this file: **required for any exit question** — where to place a stop, whether to cut a loss, whether to take a profit, when a trend is exhausted, or what to do with a position that has gone against you.

Livermore's rules for getting out are more developed than his rules for getting in, and the imbalance is deliberate. Entries are optional and repeatable; a botched exit is what removes you from the game.

---

## Cut Losses Quickly, Without Hesitation

**Core: the loss is not the problem. The failure to take it is the problem.**

> "Losses never bother me after I take them. I forget them overnight. But being wrong — not taking the loss — that is what does the damage to the pocketbook and to the soul."

**The three-line summary of Livermore's entire risk framework:**
- Small losses are the **cost of doing business**. They are not mistakes; they are the fee for participating.
- Large losses are the result of **ego, hope, or hesitation** — never of the market.
- A trader must be willing to admit being wrong **immediately**, not eventually.

> "Profits always take care of themselves but losses never do."

**Why speed specifically matters:** a loss taken at the danger point is a decision made under a plan. The same loss taken 30% lower is a decision made under duress, by a trader who has already been proven unable to follow the plan and whose judgment is now impaired by the loss itself. The quality of every subsequent decision degrades with the size of the open loss.

**The behaviors this rule exists to forbid:**
- "It'll come back" — the market does not know or care where you entered.
- "I'll sell when I'm back to break-even" — your entry price is not a level any other participant is trading against.
- "It's too late to sell now" — this reasoning has no floor; it is equally available at every lower price.
- Moving the stop down to avoid being hit.

---

## The 10% Rule

**Core: never let a loss exceed roughly 10% of the capital committed to that position.**

**Origin, stated honestly:** the figure comes from the bucket shops where Livermore began, which offered roughly 10:1 leverage against 10% margin. At that leverage a 10% adverse move wiped out the stake entirely — the rule was originally a description of the point of ruin, later generalized into a discipline.

**How to apply it now:**

```
Per-position rule:  the stop is placed such that the loss on that position ≤ 10%
Per-account rule:   the loss on any single trade ≤ 1–2% of total account equity
```

Both are needed. The 10% figure caps how far a single position can go wrong; the account-level percentage caps what that means for the portfolio. A trader risking 10% of the account per trade is five bad trades from a 50% drawdown — which, per the recovery arithmetic in `05-position-sizing-pyramiding.md`, is effectively terminal.

**The 10% is a ceiling, not a target.** In practice the stop is placed at the **danger point**, which is usually closer than 10%. If the danger point is more than 10% away, the correct response is to reduce the position size until the loss at that stop is acceptable — not to widen the tolerance.

---

## Where the Stop Goes

**Core: the stop is placed at the price where the reason for the trade ceases to exist, not at a comfortable distance from entry.**

The stop belongs just beyond the pivotal point — see `03-pivotal-points.md`. For a long entered on a break above resistance, it sits below that resistance. For a long entered off a consolidation, it sits below the consolidation's low.

**Why anchor to the level rather than to a percentage:**
- The level is where the *market's* structure fails. A percentage is where *your* tolerance fails. Only one of these is information.
- A stop at the level makes the exit meaningful: when it fires, the thesis is genuinely dead, not just uncomfortable.
- It couples position size to setup quality automatically — a tight, clean base allows more size; a sprawling, ambiguous one allows less.

**Rules that keep the stop honest:**

| Rule | Reason |
|---|---|
| Set it **before** entry | After entry, the position's P&L corrupts the judgment |
| Trail it **only** in the profitable direction | Trailing forward locks gains; widening it removes the cap on loss |
| **Never** widen it | Widening is averaging down with the size held constant |
| Give it room beyond obvious round numbers | Stops clustered at round figures get swept |
| Honour it the session it triggers | "I'll give it one more day" is how a 10% loss becomes 40% |

**One legitimate refinement:** using a *closing* price rather than an intraday touch to trigger the stop is consistent with Livermore's method, since the Market Key is built on closes. Intraday spikes through a level that close back inside are noise. This is a defensible discipline — but it must be decided **before** entry, not chosen after the level has been breached.

---

## Two Stops, Both Mandatory

**Core: a position has two independent ways of being wrong, and each needs its own exit.**

```
PRICE STOP  →  the thesis was wrong.  Price went through the danger point.
TIME STOP   →  the timing was wrong.  Price went nowhere.
```

**The time stop** — covered in `04-timing-confirmation.md` and repeated here because it is the one most often omitted: if the position has not moved in your favor within a few days, exit. Livermore's reasoning is that a correctly timed entry at a pivotal point shows a profit almost at once; stagnation is direct evidence against the entry, independent of price.

**Why a price stop alone is insufficient:**
- A wide price stop can hold a dead position for months without ever triggering.
- Stalled capital cannot take the trade that is actually working.
- A stagnant position accumulates emotional attachment daily, making the eventual exit harder and later.

Either stop firing closes the position. They are not alternatives to be chosen between.

---

## Letting Profits Run

**Core: the error on the winning side runs in exactly the opposite direction from the error on the losing side. Traders hold losers too long and sell winners too early — and both come from the same wish to feel right.**

> "Money is made by sitting, not trading."

**Why premature profit-taking is more expensive than it feels:**
- The method's arithmetic depends on a small number of large winners paying for a larger number of small losses. Truncating the winners removes the payer.
- If your average loss is 1R and you cut winners at 1R, no hit rate below ~55% survives costs. If winners average 4R, a 35% hit rate is highly profitable. Exit discipline on the winning side *is* the edge.
- Trends run longer than expected — that is what makes them trends. Exiting at a target means substituting your estimate for the market's actual movement, which is the same anticipation error as an early entry.

**The wrong reasons to exit a winner:**
- It reached a round number
- It reached a price target you set before the trade
- The gain feels large enough
- An analyst raised or lowered a rating
- You want to "lock in something" before the weekend

**The right reason to exit a winner:** the trend shows exhaustion. That is a tape signal, not a P&L feeling.

**The one rule that overrides "let it run":** never let a substantial profit turn into a loss. As the position advances, the trailing stop advances behind it. There is no scenario in which a well-managed winner ends as a losing trade — if it does, the stop was not being trailed.

---

## Trend Exhaustion Signals

**Core: exit on the tape's evidence that the move is over, not on price targets.**

| Signal | Description | Weight |
|---|---|---|
| **One-day reversal** | Higher high, lower close, higher volume — in one session, after an extended run | Strong. Exit or sharply reduce |
| **Stagnation on volume** | Heavy volume with no price progress — the advance is being absorbed | Strong. Distribution is occurring |
| **Volume spike into a climax** | 50%–500% above average at the end of a long move, with a wide range | Strong. Often marks the high |
| **Failure to make a new high** | A normal reaction, then price cannot exceed the prior extreme | Strong. The 3→4 cycle has broken |
| **Deepening reactions** | Each pullback larger than the last | Moderate. Tighten stop, stop adding |
| **Weak-volume continuation** | New highs on declining volume | Moderate. No conviction behind the advance |
| **Leadership loss** | The group's leader breaks down, or your stock stops leading | Moderate. Tighten stop |
| **Abnormal reaction** | A single-session move against the trend far larger than any prior one | Strong. Something changed |

**Livermore's instruction on abnormal behavior:** when a stock behaves abnormally, exit — and do not wait to find out why. The explanation arrives after the move. Traders who require a reason exit after those who simply observed the behavior.

**Grading the response:** not every signal is a full exit. One moderate signal tightens the stop and stops further adds. Two moderate signals, or one strong signal, reduces the position. A one-day reversal or a failed new high after an extended run closes it.

---

## Never Become an Involuntary Investor

**Core: the most dangerous act in speculation is redescribing a losing trade as a long-term investment.**

The sequence is always the same:
1. A trade is entered with a defined danger point.
2. Price goes through the danger point and the stop is not honoured.
3. The loss grows past the point where taking it feels tolerable.
4. The position is reclassified: "I'm holding this long term now."
5. The capital is dead, the attention is consumed, and the loss compounds.

**What makes step 4 seductive:** it converts a decision that requires admitting error into one that requires only patience. It feels like discipline. It is the opposite.

**The test:** was this position entered as an investment, with an investment thesis — business quality, cash flows, valuation — before the price moved against you? If the "investment" thesis was constructed *after* the loss, it is a rationalization.

Note this is precisely where the `buffett` skill and this one must not be blended. Buffett's framework legitimately holds through drawdowns because the thesis is business value, which price does not change. Importing that reasoning into a timing trade is not a synthesis of two methods — it is the abandonment of one under pressure.

---

## Reversing a Position

**Core: when the evidence flips, flipping with it is correct. But reversing is a new trade with its own requirements.**

Livermore reversed positions readily — the willingness to be long and then short the same instrument is a direct consequence of "there is only the right side" in `01-speculation-philosophy.md`.

**Reversal requires all of:**
1. The original position is **closed** — as its own decision, on its own stop.
2. The opposite side has its **own pivotal point** and its own danger point.
3. The opposite side is **confirmed**, not anticipated.
4. The general market and group **support** the new direction.

**What is not a reversal:** flipping short the instant a long is stopped out, out of frustration. That is revenge trading with a directional excuse — see `07-psychology-discipline.md`. The tell is the absence of a pivotal point for the new position.

**The strongest legitimate reversal setup** is the failed pivot from `03-pivotal-points.md`: price breaks a level, fails, and reverses back through it. Everyone who bought the break is trapped, and their liquidation supplies the fuel for the move the other way.

---

## The Exit Decision Tree

```
Is the position showing a loss?
├─ YES → Is price through the danger point?
│        ├─ YES → EXIT NOW. No exceptions, no extensions, no widening.
│        └─ NO  → Has it stalled for several days since entry?
│                 ├─ YES → EXIT on the time stop. Timing was wrong.
│                 └─ NO  → Hold to the danger point. Add nothing.
│
└─ NO (profitable) → Any trend-exhaustion signals present?
         ├─ STRONG signal → EXIT or reduce sharply.
         ├─ MODERATE signal → Tighten the trailing stop. Stop adding.
         └─ NONE → Is the 3→4 cycle still repeating cleanly?
                   ├─ YES → HOLD. Consider adding at the next
                   │         continuation pivot (see 05).
                   └─ NO  → The trend has stopped trending. EXIT.
```

**The asymmetry encoded in this tree is the whole method:** on the losing side, every branch leads to an exit quickly. On the winning side, every branch defaults to holding until the tape says otherwise. Traders naturally do the reverse, which is why the rules have to be explicit.
