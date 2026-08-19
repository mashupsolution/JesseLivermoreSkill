> **[Tiếng Việt →](README.vi.md)**

# Jesse Livermore

A Claude Code plugin built around Jesse Livermore's speculation and timing framework.

Where the [buffett skill](https://github.com/agi-now/buffett-skills) answers *"is this business worth owning for ten years?"*, this one answers *"is the line of least resistance up or down right now, and where exactly do I get in, add, and get out?"* Same architecture, opposite discipline.

> ⚠️ **This is analysis tooling, not investment advice.** It encodes a historical speculation methodology for study and analysis. Jesse Livermore made and lost four fortunes, declared bankruptcy three times, and died by suicide in 1940. His rules were sound; his adherence to them was not. The failure record is built into the skill deliberately — see `references/08-setup-playbooks-and-failures.md`.

## Skills

### `jesse-livermore` — Livermore Speculation System

Activates Jesse Livermore's complete timing and risk framework. Covers the full workflow from a two-minute pre-trade screen to a complete trade plan, with structured output and named setup playbooks.

**Triggers automatically when you:**
- Analyze a chart or price action
- Decide when to enter or exit a trade
- Evaluate a breakout or a consolidation
- Identify support, resistance, or pivotal points
- Place a stop-loss or size a position
- Ask whether to add to a winner or cut a loser
- Judge whether the general market is tradeable at all
- Identify leading stocks and leading groups
- Read volume behavior or assess trend exhaustion
- Ask about averaging down, margin calls, or leverage
- Diagnose trading psychology (overtrading, revenge trading, FOMO, tips)
- Review a losing trade after the fact

No need to mention "Livermore" — any trade-timing, stop-placement, or trading-discipline question triggers the skill.

**Routing note:** business-quality and valuation questions belong to the `buffett` skill, not this one. The two are deliberately non-interchangeable — averaging down is correct behavior in Buffett's framework and a cardinal sin in Livermore's.

## Installation

Add the marketplace, then install the plugin:

```
/plugin marketplace add mashupsolution/JesseLivermoreSkill
```

```
/plugin install jesse-livermore@jesse-livermore
```

It appears as **Jesse Livermore** in the plugin list. If the install summary says `Run /reload-plugins to activate.`, run that. Update later with `/plugin marketplace update jesse-livermore`.

> **If the first command fails to clone:** `owner/repo` shorthand clones over SSH by default. Without SSH keys configured for GitHub, set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` and try again, or pass the full HTTPS URL: `/plugin marketplace add https://github.com/mashupsolution/JesseLivermoreSkill.git`

### Manual install (no plugin system)

Clone and copy the skill folder directly:

```bash
cp -r skills/jesse-livermore your-project/.claude/skills/jesse-livermore
```

Claude Code auto-discovers skills at `.claude/skills/<name>/SKILL.md`. For a global install, copy to `~/.claude/skills/jesse-livermore` instead. The layout must be:

```
.claude/skills/
└── jesse-livermore/     ← this folder
    ├── SKILL.md
    └── references/
        ├── 01-speculation-philosophy.md
        ├── 02-market-conditions-leadership.md
        ├── 03-pivotal-points.md
        ├── 04-timing-confirmation.md
        ├── 05-position-sizing-pyramiding.md
        ├── 06-risk-exits.md
        ├── 07-psychology-discipline.md
        ├── 08-setup-playbooks-and-failures.md
        └── 09-data-acquisition.md
```

The directory name must match the `name` field in `SKILL.md`.

## Skill Structure

The `jesse-livermore` skill uses **progressive disclosure**: `SKILL.md` is always loaded, and the 9 reference files are read on-demand based on the question type.

### Dispatch Logic

| Path | When | Files Read |
|------|------|-----------|
| **A · Quick screen** | "Should I take this trade?" | None — uses the 8-question filter |
| **B · Full trade plan** | Complete entry/stop/size/exit plan | `09→02→03→04→05→06`, plus `08` (playbook) and `07` (psychology) as needed |
| **C · Topic question** | Specific concept or decision | Directly loads the relevant reference file |

### The Data Contract

Before any trade plan, the skill establishes what the data actually supports and stamps it on the output:

| Tier | Requires | Permits |
|---|---|---|
| **FULL** | ≥12 months OHLCV + index + ≥2 same-session sister stocks + instrument status | Full trade plan with quoted levels |
| **PARTIAL** | ≥3 months OHLCV + index + ≥1 sister | Trade plan, labelled; Market Key state provisional |
| **THIN** | <3 months, or closes without volume, or no index | Quick screen only; no precise levels |

Backed by eight fail-closed integrity rules — never trust a summary statistic's sign, HTTP 200 is not success, declare the average-volume window, and so on. See `09-data-acquisition.md`.

### The 8-Question Quick Filter

Questions 5–8 are **hard vetoes** — a single "No" kills the trade regardless of how good the setup looks.

| # | Dimension | Question |
|---|---|---|
| 1 | Market Condition | Is the general market trending clearly enough to trade at all? |
| 2 | Line of Least Resistance | Can I state the direction in one sentence, with evidence? |
| 3 | Leadership | Is this a leading stock in a leading group? |
| 4 | Pivotal Point | Is there an identifiable pivotal point I'm trading off? |
| 5 | Confirmation | Has the market already confirmed, or am I anticipating? **(veto)** |
| 6 | Defined Risk | Do I know my exit price *before* I enter? **(veto)** |
| 7 | Source | Is this my own analysis rather than a tip? **(veto)** |
| 8 | Emotional State | Am I calm — not revenge-trading, chasing, or hoping? **(veto)** |

The four vetoes are the four ways Livermore lost fortunes he had already made.

### Reference Files

| File | Content |
|------|---------|
| `09-data-acquisition.md` | **Read first for trade plans.** Data contract, FULL/PARTIAL/THIN tiers, eight integrity rules, source ladder and known failure modes, market profiles (Vietnam / US / Crypto), sister-stock discovery |
| `01-speculation-philosophy.md` | Trends, line of least resistance, the right side, the market is never wrong, speculation vs. investing vs. gambling, buy right / sit tight |
| `02-market-conditions-leadership.md` | Top-down four-step analysis, tradeable vs. choppy markets, leading stocks, group leadership, sister-stock confirmation, how tops and bottoms form |
| `03-pivotal-points.md` | Reversal vs. continuation pivots, round numbers, the Livermore Market Key and its six columns, the 3-point and 6-point rules, the danger point, failed pivots |
| `04-timing-confirmation.md` | Never anticipate, the probe entry, the four-stage price/volume sequence, one-day reversals, the time element, never average down |
| `05-position-sizing-pyramiding.md` | Capital as ammunition, probe sizing from the danger point, the pyramid, adds earned by profit, cash reserves, the 50% rule, leverage |
| `06-risk-exits.md` | The 10% rule, stops anchored to pivotal points, price stops vs. time stops, letting profits run, trend-exhaustion signals, involuntary investing |
| `07-psychology-discipline.md` | Fear/hope/greed/ignorance, overtrading, revenge trading, FOMO, the tip problem, the four required traits, trade journaling |
| `08-setup-playbooks-and-failures.md` | Six named setups end-to-end, plus 1907, 1929, and the 1934 bankruptcy audited rule by rule |

### Output Format

Every analysis follows a structured template with all sections required:

- **Verdict** — Buy / Sell short / Add / Wait / Stand aside / Exit now + one-sentence rationale
- **Data Provenance** — Sources, date range, session count, average window, tier, conflicts, what was not obtained
- **Market Condition** — Trending / choppy / transitioning, and the aggression warranted
- **Line of Least Resistance** — Direction + the specific evidence
- **Leadership Check** — Leader in a leading group, or a laggard?
- **Pivotal Point** — Level, type, and current status
- **Confirmation Check** — Four items, each explicitly judged
- **Entry Plan** — Probe size, trigger price, what invalidates the trigger
- **Pyramid Plan** — Add levels, each smaller, each conditional on profit
- **Risk & Stop** — Initial stop, loss if stopped, time stop
- **Exit Plan** — Trend-exhaustion signals that end the trade
- **Emotional Check** — Tip? Revenge? FOMO? Hope?
- **Trade Log Entry** — What to record now for later review
- **Livermore's Verdict** — Decision and rationale in his voice

## Mind Map

```mermaid
mindmap
  root((Jesse Livermore<br/>Speculation System))

    Trigger Scenarios
      Chart / Price Action Analysis
      Entry & Exit Timing
      Breakouts & Consolidations
      Support · Resistance · Pivotal Points
      Stop Placement & Position Sizing
      Add to Winner · Cut Loser
      Market Condition Assessment
      Leading Stocks & Groups
      Volume & Trend Exhaustion
      Trading Psychology & Discipline

    Three Core Modules
      Pivotal Point Locator
        Round Numbers
        Prior Highs & Lows
        52-Week Extremes
        Consolidation Boundaries
      Confirmation Engine
        Strong Start on Volume
        Follow-Through
        Normal Reaction (light volume)
        Trend Confirmation
      Pyramid & Stop Manager
        Probe Sized from Danger Point
        Adds Earned by Profit
        Each Add Smaller
        Trailing Stop · Time Stop

    Dispatch Logic
      A · Quick Screen
        8-Question Filter
        4 Hard Vetoes
      B · Full Trade Plan
        Data Acquisition 09
        Market Condition 02
        Pivotal Point 03
        Timing 04
        Sizing 05
        Risk & Exits 06
        Playbooks 08 (as needed)
        Psychology 07 (as needed)
      C · Topic Question
        Load Relevant File Directly

    9 Reference Files
      09 Data Acquisition
        Data Contract · FULL/PARTIAL/THIN
        8 Fail-Closed Integrity Rules
        Source Ladder · Failure Modes
        Vietnam · US · Crypto Profiles
      01 Speculation Philosophy
        Trends · Line of Least Resistance
        The Right Side · Buy Right Sit Tight
      02 Market Conditions & Leadership
        Top-Down Four Steps
        Leaders · Groups · Sister Stocks
      03 Pivotal Points
        Reversal vs Continuation
        The Market Key · Six Columns
        3-Point & 6-Point Rules
      04 Timing & Confirmation
        Never Anticipate · The Probe
        Price/Volume Sequence
        Never Average Down
      05 Sizing & Pyramiding
        Capital as Ammunition
        Probe → Add → Add Smaller
        Cash Reserves · 50% Rule
      06 Risk & Exits
        The 10% Rule
        Price Stop + Time Stop
        Trend Exhaustion Signals
      07 Psychology & Discipline
        Fear · Hope · Greed · Ignorance
        Overtrading · Revenge · FOMO
        Trade Journaling
      08 Playbooks & Failures
        Six Named Setups
        1907 · 1929 · 1934 Bankruptcy

    Output Format
      Verdict
      Data Provenance (source · tier)
      Market Condition
      Line of Least Resistance
      Leadership Check
      Pivotal Point
      Confirmation Check
      Entry · Pyramid · Risk · Exit Plans
      Emotional Check
      Trade Log Entry
      Livermore's Verdict
```

## Design Notes

**Why the failure record is included.** Most Livermore material presents him as an oracle. The skill treats the 1908, 1915, and 1934 bankruptcies as primary evidence *for* the rules — each rule in the system was violated by its own author at enormous cost, and `08-setup-playbooks-and-failures.md` audits those failures rule by rule.

**Why there is a data contract.** The first live use of the skill nearly inverted its own verdict. A data site reported a stock's one-month change as "12.24%", with the sign carried by colour and an arrow that text extraction dropped. The true figure was **−12.24%**; read as positive, a six-week downtrend becomes an uptrend and every downstream conclusion flips. The same run turned up two sources disagreeing on a session close, and two different 10-session volume averages that put the same session on opposite sides of the breakout-confirmation threshold. `09-data-acquisition.md` exists because better searching would not have caught any of that — only arithmetic that fails closed does.

**Why the numeric rules are translated.** Livermore's 3-point and 6-point thresholds were calibrated to 1930s dollar prices. A 3-point move on a $30 stock is 10%; on a $600 stock it is 0.5%. The skill converts them to percentages and flags explicitly where a figure is a modern interpretation rather than something Livermore published.

**What is marked as non-transferable.** Part of Livermore's historical edge came from pool operations and privileged information that are now illegal. The skill states this plainly and does not attempt to reconstruct that portion of his method.

## Source Material

- Jesse Livermore, *How to Trade in Stocks* (1940) — pivotal points, the Livermore Market Key, the time element
- Edwin Lefèvre, *Reminiscences of a Stock Operator* (1923) — the fictionalized account of Livermore's early career
- Richard Smitten, *Trade Like Jesse Livermore* — money-management and pyramiding mechanics
- Cory Mitchell, CMT — [Swing Trading Lessons From "How to Trade In Stocks" by Jesse Livermore](https://tradethatswing.com/swing-trading-lessons-from-how-to-trade-in-stocks-by-jesse-livermore/), Trade That Swing

Structure and conventions follow [agi-now/buffett-skills](https://github.com/agi-now/buffett-skills).
