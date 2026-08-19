# Position Sizing and Pyramiding

> When to read this file: for any question about how much to buy, scaling into a position, adding to a winner, cash reserves, leverage, margin, or portfolio concentration.

Livermore's sizing rule is a single idea applied without exception: **size follows evidence.** You start small because you have a hypothesis, and you get large only after the market has repeatedly paid you for being right.

---

## Capital Is Ammunition

**Core: the speculator's capital is not a score. It is the finite resource that lets you be present when the real opportunity appears.**

> "Cash is your lifeline, don't lose your line."

**What follows from treating capital as ammunition:**
- **Survival outranks profit.** A trader who is solvent when the major move arrives captures it. A trader who is not, does not — regardless of how correct their analysis was.
- **Reserves are mandatory, not residual.** You do not deploy everything and hope for more; you hold back deliberately, because the best setup of the year will not announce itself in advance.
- **Every position competes.** Capital in a stalled trade is capital unavailable for a working one. This is why the time stop in `04-timing-confirmation.md` exists.

> "There is a never ending stream of opportunities."

The corollary is the antidote to FOMO: missing a trade costs nothing, because another one is coming. Being unable to take the next one because you are fully committed to a bad one costs everything.

---

## Never the Full Position at One Price

**Core: acquiring the entire intended position in a single transaction is the default amateur behavior, and Livermore called it wrong and dangerous.**

**Why a single-price entry is a bad structure:**
1. It commits maximum capital at the moment of **minimum evidence** — before the market has responded at all.
2. It gives you no way to express increasing confidence. Conviction becomes a binary that must be declared up front.
3. It makes the entry price the whole trade. Get it slightly wrong and a correct thesis still produces a stopped-out loss.
4. It makes cutting the loss psychologically maximal — the full position's loss all at once.

**The alternative:** build the position in tranches, each one earned by the market's own behavior.

---

## The Pyramid

**Core: start small, add on confirmed progress, and make each add smaller than the last.**

A commonly cited representation of Livermore's tranche structure is **20% – 20% – 20% – 40%**, averaging *up* rather than down. Other sources describe it in shares — an initial 200, then 200 more on confirmation, then a larger final commitment once the earlier tranches are profitable.

Treat the exact percentages as illustrative, not doctrinal. The invariants are what matter:

```
INVARIANT 1  The first tranche is the smallest — it is a probe.
INVARIANT 2  Every add requires the market to have paid you SINCE the last add.
INVARIANT 3  Each add is at a HIGHER price for a long (lower for a short).
INVARIANT 4  Adds happen at pivotal points, not at arbitrary intervals.
INVARIANT 5  No add ever goes to a position showing a loss.
```

**Where the adds go:** at continuation pivotal points — each time the stock completes a normal reaction and breaks to a new high on expanding volume (stage 3→4 of the sequence in `04-timing-confirmation.md`). Not at fixed price increments, and not on a schedule.

```
   price
     │                                        ┌── add 4 (smallest)
     │                            ┌── add 3 ──┘
     │                ┌── add 2 ──┘
     │    ┌─ probe ───┘
     │────┘  pivotal point
     └──────────────────────────────────────────── time
        each add: after a normal reaction, on a new confirmed high
```

**Why each successive add is smaller:**
- The later you are in a move, the less of it remains and the further price sits from any sensible danger point.
- A large late add can turn a profitable position into a losing one on a single reaction — the worst possible outcome, converting a winner into a loser through position management alone.
- Decreasing size keeps the *average cost* well below current price even as the position grows, which is what preserves room between the position and the trailing stop.

**Livermore's restriction on where to pyramid:** confine serious pyramiding to the **early phase** of a move. Do not pyramid far from the original pivotal-point base. A position built entirely near the end of an extended run has all the size and none of the cushion.

---

## Every Add Must Be Earned

**Core: the add is not a decision about the future. It is a payment for evidence already delivered.**

**The test before any add — all four must be true:**

| # | Test | If no |
|---|---|---|
| 1 | Is the existing position **showing a profit**? | No add. Ever. |
| 2 | Has price made a **new confirmed high** since the last add? | Wait |
| 3 | Was the preceding reaction **normal** (light volume, shallow)? | Warning — do not add |
| 4 | Is the general market and group **still supporting** the move? | No add; consider reducing |

> Each profitable trade is living proof that the basic judgment is correct. Adding is how you convert repeated proof into size.

**The inverse, stated plainly:** a position that is not profitable gets **nothing**. Not a small add, not a "cost-basis improvement," not an averaging-in. This is the same rule as `04-timing-confirmation.md`'s prohibition on averaging down, viewed from the sizing side.

---

## Sizing the Probe

**Core: the probe's size is determined by the danger point, not by conviction.**

```
Probe size = (maximum acceptable loss on the trade) ÷ (entry price − danger point)
```

This is why the danger point must be identified **before** entry — it is an input to the size calculation, not an afterthought.

**Worked example:**
- Account: $100,000. Maximum risk on this trade: 1% = $1,000.
- Pivotal point / entry: $118. Danger point: $108. Risk per share: $10.
- Probe size: $1,000 ÷ $10 = **100 shares** ($11,800 of capital).

Note what this produces automatically: a wide danger point forces a small position, and a tight one permits a larger position. The account's risk stays constant while the position size adapts to the setup. A trader who sizes by dollar amount instead — "I always buy $25,000 of a stock" — takes wildly varying risk without knowing it.

**As the pyramid builds**, total risk does not scale linearly, because the stop trails up behind the earlier tranches. By the third add, the original probe is usually risk-free — the trailing stop sits above its entry. This is the mechanical reason the pyramid is safer than an equivalent single position, and it only works if the stop actually trails. See `06-risk-exits.md`.

---

## Concentration and Position Count

**Core: a small number of positions, in the best available names, in the best available groups.**

Livermore's guidance was a maximum of roughly **five to ten stocks at once**, and he considered no more than five to be the safer figure.

**Why concentration rather than diversification:**
- The method is built on identifying *the* leading stock in *the* leading group (see `02-market-conditions-leadership.md`). Holding twenty positions means holding fifteen you did not consider best.
- Each position requires active monitoring of price, volume, group behavior, and stop level. Attention is finite; twenty positions receive shallow attention each.
- Diversification is a defense against being wrong about business quality. This method's defense against being wrong is the **stop-loss**, which works position by position and does not require breadth.

**The honest counterweight:** concentration amplifies both outcomes. It is only defensible when paired with strict stops and the market-condition filter. Concentration without stops is precisely how Livermore went bankrupt — see `08-setup-playbooks-and-failures.md`. Concentration is not a license to size up; it is a consequence of trading only the best setups, of which there are few.

---

## Cash Reserves and the 50% Rule

**Core: hold cash deliberately, and physically remove profits from the trading account.**

**The reserve rule:** always maintain a cash reserve for the major opportunity. In choppy markets (see `02-market-conditions-leadership.md`) the reserve should approach 100% — being fully in cash is the correct position most of the time.

**The 50% withdrawal rule:** after a substantial winning trade, take roughly **half the profit out of the market** and put it in the bank.

Livermore's reasoning was mechanical, not moralistic:
1. Paper profits are not wealth. Only withdrawn money has been realized as a fact.
2. A trader whose entire net worth sits in the account will inevitably deploy all of it, because idle capital feels wasteful.
3. Withdrawn capital cannot be lost in the next drawdown — it is the only genuinely irreversible risk-reduction available.

**This is the rule Livermore himself violated most consequentially.** He famously did establish trusts and annuities after 1929 that survived his bankruptcies — but the capital he traded, he repeatedly redeployed in full. The rule is in the book because he learned it the expensive way.

---

## Leverage and Margin

**Core: leverage is what converts a bad trade into a terminal one.**

**Livermore's rules:**
- **Never meet a margin call.** A margin call is the market's formal notice that the position is both wrong and too large. The correct response is to close the position, not to fund it.
- **Never expose yourself to ruin.** Any position size that could end the account on a single adverse move is disqualified regardless of its expected value.
- Leverage does not improve a good trade's edge; it only shortens the distance between an ordinary loss and an unrecoverable one.

**The mathematical point behind "never expose yourself to ruin":** losses and the gains required to recover them are asymmetric.

| Drawdown | Gain required to recover |
|---|---|
| 10% | 11% |
| 25% | 33% |
| 50% | 100% |
| 75% | 300% |
| 90% | 900% |

Past roughly 50%, recovery requires a fundamentally different and better trader than the one who produced the loss. This is why the 10% rule in `06-risk-exits.md` is not conservatism — it is the only regime in which the arithmetic stays survivable.

**Livermore's context, stated honestly:** he traded with leverage that was normal for his era and that no retail framework today would permit. The bucket shops he started in offered roughly 10:1 against a 10% margin, which is the historical origin of the "never lose more than 10%" rule — at that leverage, a 10% adverse move was a total loss. Modern traders inherit the rule without inheriting the leverage, which makes it strictly more survivable. Do not reverse-engineer the leverage from the rule.

---

## Sizing Checklist

Before committing capital to any position:

```
□ Market condition permits a position at all              (02)
□ Stock is a leader in a leading group                    (02)
□ Pivotal point identified, with a specific price          (03)
□ Danger point identified BEFORE entry, with a price       (03)
□ Entry is on confirmation, not anticipation               (04)
□ Probe size computed from the danger point, not from feel  ← this file
□ Maximum loss on the trade is a fixed % of the account
□ Total exposure across all positions is within reserve limits
□ Add levels planned in advance, each smaller than the last
□ Every planned add is conditional on the position being profitable
```

If any line is unchecked, the position is not ready — regardless of how good the chart looks.
