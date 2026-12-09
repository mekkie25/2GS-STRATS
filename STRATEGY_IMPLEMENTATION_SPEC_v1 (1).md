# 2GS strategy implementation spec v1.0 (9 December 2026)

**Audience:** a coding AI agent building the trading bot. **Goal:** implement each strategy the way the mentors trade it.
**Sources:** `STRATEGY_MERGE_v3.md` (v3.3), `STRATEGY_SPEC_v2.json`, `AUDIT_REPORT_v2.md` and `MASTER STRATEGY 2.txt` (v1.9), all in repo `mekkie25/2GS-STRATS`. Video IDs below are YouTube IDs (`youtu.be/ID`).

---

## 0. How to use this file

**Evidence tags on every rule**

| Tag | Meaning |
|---|---|
| **[S]** | A mentor states it in the transcript. Video ID given where known. |
| **[V]** | Mentors state more than one value. Implement all as parameters and test each. |
| **[I]** | My reading of the evidence. Not stated as a rule. Make it a switch and test it. |
| **[P]** | Not stated anywhere. I give a default only so the code can run. It must be a tunable parameter. |

**Rules for the agent**
1. Every number in this file is a **default value of a parameter**, never a hard-coded constant. Each strategy exposes its parameters so the backtester can sweep them (grids in section 9).
2. Words the mentors say by eye ("hold", "rejection", "volume", "momentum", "sweep") must be implemented with the definitions in section 3, not by guessing.
3. Before changing anything, read the repo's existing strategy code and `AGENTS.md`, `docs/DECISIONS.md`. Compare it with this file and tell the user the differences in plain words. Extend existing files; do not rewrite working ones.
4. Do **not** build the items in section 8.
5. Do not silently change a strategy's logic. If something here looks wrong, flag it to the user.

**Instruments covered.** Gold (XAUUSD), NAS100, US30, DAX, with BTCUSD last. **No strategy in the transcripts is ever given for EURUSD, GBPUSD or USDJPY**, so leave them out of strategy testing (see section 7).

---

## 1. Time, sessions and days

All timestamps are stored in UTC. Convert for logic with `zoneinfo`. South Africa (SAST, `Africa/Johannesburg`) has **no daylight saving**; the US and UK do. The mentors quote SAST clock times that were true only from April to September 2026 (US and UK summer time).

| Item | Rule | Tag |
|---|---|---|
| New York cash open | **09:30 America/New_York** (15:30 SAST in US summer, **16:30 SAST in US winter**, including today). Never hard-code SAST. | [S] H9cKCTubm_0, Y-DqmjxvDPE |
| London open | **08:00 Europe/London** (09:00 SAST in UK summer, 10:00 SAST in UK winter). Mentors say "08:00-10:00 SAST" in summer. | [I] |
| Asia range window | Default **01:00-06:00 SAST** (UTC+2). Parameter `asia_window`; test also **00:00-05:00 SAST**. | [V] k9ZKoYqSDDE, EZ7g-5raVQk, IrCyH6HZqWA |
| Trade Asia plays | After the Asia window ends (after 06:00 SAST). | [S] |
| Gold pre-market box | The 03:00 SAST open is used by one mentor for the Gold pre-market ORB. Time zone not stated. | [S] pHbrhaQq1Zg |
| Daily candle / "daily open" | Use the broker's D1 candle open (cTrader). One definition is used for the Daily Flip, previous-day high/low, EQ and pivots. | [P] |
| Dead zones | Mid-Asia: no entries. | [S] |
| US indices in London | **Do not trade US30/NAS100 in the London session.** Parameter `us_index_london` default off. | [S] |
| Gold in London | One mentor calls it a "no-go" (chop; Gold moves at the COMEX open). Parameter `gold_london`, test on and off. | [V] Hct3c3pkFTs, rx4m-virL-w |
| DAX | London cash open only (09:00 SAST in UK summer). | [S] |

**Day flags** (feed the day-type classifier, section 4): `is_friday`, `is_month_end`, `is_us_holiday`, `is_news_day`.
- Friday: "we always expect a Friday pullback"; expect reversals and fake-outs, not continuation. [S] 6KVsWnhqkvw, ymkKNlnOzks
- Month end: caution, chop. [S] _IwRV5PoOEQ
- US bank holiday (for example a Monday): low volume, expect chop on indices. [S] WDENZh8k3AY

---

## 2. Price units

The mentors say "pips" for every instrument. Use the instrument specs already in the repo and confirm with the user if unsure. Working assumptions: **Gold: 1 pip = $0.10** (so a $5 grid line = 50 pips and $2.50 = 25 pips, matching the mentors' numbers) [I]. **Indices (US30, NAS100, DAX): 1 pip = 1.0 index point** [I]. BTCUSD point = 1.00 (repo spec).

---

## 3. Level and indicator definitions (build these as shared functions)

Compute every level on the broker's own candles. Cache per day.

### 3.1 Levels

| Name | Definition | Tag |
|---|---|---|
| **Asia high / low** | Highest and lowest **wick** of the Asia window. Variant `asia_use_body`: use the highest and lowest **body** when one wick is huge (one mentor). Test wick and body. | [S] / [V] TE1nUyyOl60 |
| **EQ** | **50% of the previous day's high-low range.** Mentors repeat this in many videos. Optional `eq_reference`: today's Asia range midpoint (Grabber summaries use it). Test both. | [S] Y3NFGZEk7Vw, 6AdEy9P1MQo / [V] |
| **Previous daily high / low (PDH / PDL)** | From the previous D1 candle. | [S] |
| **Daily Flip** | The daily open price. | [S] VTtfhczmZM4 |
| **Pivots** | **Standard** floor pivots only (no Fibonacci or Camarilla found). P=(H+L+C)/3; R1=2P-L; S1=2P-H; R2=P+(H-L); S2=P-(H-L); R3=H+2(P-L); S3=L-2(H-P). R4 = R3+(H-L) [I]. Compute for daily, weekly, monthly and yearly using the previous period's H, L, C. | [S] pD9FBEbaTx4 |
| **POC / value area** | Volume profile of the session from M1 candles (tick volume, binned by price). POC = most-traded price. Value area = 70% around POC; VAH, VAL = its edges. Parameter `profile_session`: default the current day since the daily open. | [P] |
| **VWAP** | Three versions: **current-day VWAP** (anchored at the daily open), **London VWAP** (anchored at 08:00 London), **weekly VWAP** (anchored Monday open). Keep them separate: one mentor waits for the *current-day* VWAP to break, not the London VWAP. | [S] twvuXSe7uaE |
| **200 EMA** | EMA length 200 on the stated timeframe. Source: close (default) or OHLC4 (one mentor). Test both. Timeframes used: 5M, 1M, 4H, Daily. | [V] |
| **ADR** | Average daily range (high minus low) over **20 days**. ADR levels act like pivots. Boundaries: daily open ± ADR; 2 standard deviations = ± 2 x ADR. | [S] U_bPsqm1-2Q, v3VwFq9Ot5I; boundaries [I] |
| **SuperTrend** | Standard: ATR with Wilder smoothing, bands = hl2 ± factor x ATR. **ORB: factor 1.6.** One mentor uses **factor 1.25, ATR length 10** for stops. Default ATR length **10**. | [S] VQu6vbQ_c7I, -nE6jJV5N4s |
| **$5 grid (Gold)** | Round $5 price levels (every 50 pips). | [S] irwpiARue4E |

### 3.2 Yardstick and word definitions

Mentors say these by eye. Implement them as follows and tune the values. [P]

| Term | Definition | Parameters (default; test) |
|---|---|---|
| **ACS** (average candle size) | Mean of (high - low) over the last N candles on the entry timeframe. | N=20; test 10, 50 |
| **Close** | **Body close** ("bodily closure"). Wicks may extend beyond a level. [S] TACSdQ_dukg, C_tCTw-vcnQ, E7ccLI2Bkiw | fixed |
| **Break of level L (long)** | A candle closes above L by at least `d`. | d=0; test 0.1, 0.25 ACS |
| **Hold above L** | After a break, price retests L and no candle closes below L for `m` candles. A wick below L up to `w` is allowed. | m=2; test 1,2,3. w=0.25 ACS; test 0, 0.5 |
| **Touch** | Price comes within `t` of L. | t=0.25 ACS |
| **Rejection** | Wick at or beyond L is at least `r` of the candle's range **and** the candle closes back on the original side of L. | r=0.5; test 0.4, 0.6 |
| **Sweep of L** | Price trades beyond L by between `s_min` and `s_max`, then a candle **closes back inside** within `n` candles. A wick that stays outside without a close back inside is not a completed sweep. [S] e8JKxF2BjlQ. (One second-hand remark: "20 pips past the liquidity is where it is swept", HUmsIZAL7gk, weak.) | s_min=0.1 ACS; s_max=2 ACS; n=3; test 1, 2, 3 |
| **Volume present** | No number is ever given; mentors judge "drive of volume" by eye. Proxy: candle range >= `kv` x ACS and body >= `b` of range. | kv=1.5, b=0.6; test 1.2, 2.0 |
| **Drive of volume** | At least `m` consecutive same-direction candles each with volume present. | m=1; test 2, 3 |
| **Chop (no volume)** | Last `m` candles each have range below `kc` x ACS and overlap by more than `o`. | m=5, kc=0.8, o=0.5 |
| **Momentum break** | Break candle closes beyond L by >= d, range >= `km` x ACS, body >= b of range, close in the outer `q` of its range. | km=1.5, q=0.25 |
| **Aligned levels (tight zone)** | Two or more levels within `z` of each other. | z=1.0 ACS (5M) |
| **Flat SuperTrend** | SuperTrend line unchanged for `m` candles. Low-probability, skip. [S] 351_u2AbtS4 | m=5; test 8 |

---

## 4. Day-type classifier (run first, every day, per instrument)

The mentors decide whether the day trends or ranges before they choose a trade. **Each instrument is classified on its own** ("NASDAQ is also independent"). [S] i65fyX_y9yw

**Inputs:** Asia high, Asia low (section 3.1), the five-minute candles after the Asia window, day flags (section 1).

**Logic**
1. After the Asia window ends, record which Asia extreme price takes **first**: `first_break = up` (Asia high) or `down` (Asia low). "Whichever Asia high or low it takes first for the day after the Asia session, it tends to trade into that direction." [S] WUJHAa07nc0, tx3I58imzr4 (Monday, Tuesday, Friday examples)
2. If price then continues and **holds beyond** the far extreme, or breaks and holds through daily R2, set `day_type = trend`. [S] ew_2bQi_j78, HUmsIZAL7gk
3. If price **closes back inside** the Asia range, set `day_type = range`. [S] ew_2bQi_j78
4. If both Asia extremes are taken and price cannot hold away from them, set `day_type = chop`. [S] rHCT_UD-sTE
5. A fake-out (break that is reclaimed) overrides step 1 and gives the fade. [S]
6. Friday, month end or US holiday: downgrade one level (trend to range, range to chop) or reduce size. [S] / [I]
7. Session pattern, context only: if Asia expanded, London corrects and New York continues; if Asia ranged, London expands into the NY open and NY then corrects. [S] Hct3c3pkFTs, dBzIhJ8qDGM

**Output:** `day_type in {trend, range, chop, undetermined}`, `first_break`, `flags`.

**Use [I]:** trend day: Asia break continuation (S3), first pullback (S10), 513 (S6), opening-range breakouts (S4, S5). Range day: Grabber (S1), Asia fade (S2), intra-range (S7). Chop day: skip or reduce size. Backtest strategies with and without this filter.

---

## 5. Global risk, limits and management rules

| Rule | Value | Tag |
|---|---|---|
| Risk per trade | **1% of account.** Other stated: 0.5% (funded accounts, one mentor). | [S] x_KGdDFsae8 |
| Prop contract caps | **2% per trade per instrument**; 5% maximum daily loss (equity based); several positions at once allowed within the caps. Firm-specific, make them config. | [S] U_bPsqm1-2Q, mpLP_GYlXDY, 5lui6kicAVc |
| Trades per day | **Two trades per session** ("two bullets"). **A scale-in counts as one trade** ("one trade idea, multiple positions"). Done after two losses. A second chance after one loss. Variant: one trade only. | [S] v3VwFq9Ot5I, mZkNsG8DiSY / [V] |
| One instrument, one strategy, one session | One mentor's rule. Parameter `one_strategy_per_session`. | [V] |
| Stop loss | **Always set.** Never widen. | [S] |
| Position size | From the stop distance. Scale-in strategies use equal lots and total risk across all fills stays inside the limit. | [S] |
| News | Do not trade FOMC or NFP. No entries within `news_window` minutes before or after a high-impact release. Default **3** (prop rule 3 before and after; 6-minute total window). Before news, avoid breakout trades. One mentor trades news for fun. Block by default. | [S] k9ZKoYqSDDE, bsywKNPE_ks |
| Spread buffer | Add 2-5 pips to Gold stops (for example 52-55 for a 50). | [V] |

### 5.1 Break-even depends on the planned target

| Planned target | Break-even trigger | Tag |
|---|---|---|
| 1:1 | Move to break-even at about **80% of the way** to target. | [S] UVtnl5fKtpM |
| 1:2 or more | Move to break-even when price reaches **1:1**. | [S] oWj6ZtGWAXc, 1WHHS1WAkpI |
| Grabber extra | Break-even after a close beyond the daily pivot. | [S] ycrPQStkraU |

Make it parameter `be_rule` with values `none`, `80pct_of_target`, `at_1R`, `close_beyond_pivot`. One mentor says break-even "took away 20 wins", so always test with and without. [V]

### 5.2 Stop and target modes (every strategy exposes all of them)

| Mode | How | Tag |
|---|---|---|
| `fixed` | Pips as the mentors stated (per strategy below). | [S] |
| `structural` | Beyond the sweep or zone extreme plus a buffer of `0.25 x ACS`; target at the next level. | [S] |
| `acs` | Stop = a x ACS, target = b x ACS. | [P] |
| `adr` | Stop = 1.25 x ADR, target = 75% of ADR. | [S] lXWpqSyq5DM |

### 5.3 Confluence (never starts a trade)

A core strategy must fire first. Confluence only raises confidence (and, later, size). Count **types**, not items:
1. Direction (200 EMA side, Daily Flip bias, daily candle).
2. Level alignment (Asia high/low, EQ, pivots, PDH/PDL, ADR boundary, $5 grid, within `z`).
3. Location/value (POC, VAH/VAL, VWAP).
4. Timing and volume (session open, drive of volume).
5. Candle confirmation (body close, engulfing).

The mentors' "boxes ticked" is this idea: A+ = three boxes, two is weaker, one means wait. The boxes are never defined; a reading [I] is: (1) price at a marked level, (2) a reaction there (sweep, rejection or hold), (3) a confirming body close. Backtest minimum counts of 1, 2 and 3 types per strategy. [S] WUJHAa07nc0, ubBoI3uwsgU, FdT420k_IZA

---

## 6. Strategies

Common to all: apply sections 1, 4 and 5 first (session, day type, news, risk, trade limits). Entry-timeframe candles are **body-close** based.

### S1. Grabber family (liquidity model) , Tier 1

**Why first:** the mentors say they trade a liquidity model and the open range. [S] 6Qxd6I8COnc; that the liquidity model is the Grabber is [I] (W5Yt5o4byDA).
**Instruments:** Gold, NAS100, US30 (rules taught on US30). DAX rare. **Timeframes:** 4H/Daily for structure, **15M** for the setup, **5M** for entry, 1M optional. **Session:** after 06:00 SAST; London open and NY open (not US indices in London). **Day type:** best on `range`; skip strong one-way trend days. [S]

**The three rules** [S] e8JKxF2BjlQ: (1) Asia high and low are marked, (2) price **retests** an Asia boundary, (3) price **sweeps** it and a candle **closes back inside**.

**Step by step (long shown; mirror for shorts)**
1. Mark Asia high/low, EQ, daily pivot, PDH/PDL.
2. Detect a **sweep** of the Asia low (section 3.2): a trade below the low, then a 5M body close back above it.
3. After the close back inside, choose the entry by `grabber_mode` (all three are mentor statements; the first two are what the mentors call the Grabber and the Reverse Grabber Kick):
   - **A. Standard grabber (EQ holds as support):** price rises through EQ, pulls back to EQ and **holds** (section 3.2). Buy at the hold. Safer entry: wait for a second candle to hold. [S] e8JKxF2BjlQ, rCFVedZGNKE
   - **B. Reverse grabber kick (EQ rejects):** price rallies toward EQ, **rejects beneath it**, and you **sell** (the sweep fails to turn the day). Target the low side. [S] crY-8DIY_Yk, v1.9 section 3.1. Direction relative to the sweep is the point of the "reverse": test it separately.
   - **C. Continuation entry:** a **5M body close through EQ** in the trade direction is the entry ("a typical grabber kick, 30 pip stop"). If missed, the **retest and hold** of EQ is the safer entry. [S] kmA8faUG1Nw
   - **A-tier grabber:** the first candle moving away from EQ is the confirmation. [S] tbSYRXaRRok
4. Enter at market on the close of the confirming 5M candle, or with a stop order beyond it. [P]

**Stop** [V]: `fixed` **30 points on indices** ("normally 30", depends on volatility) [S] akZnuaHC4wc, kmA8faUG1Nw, 6sOFJbCaQJg, i65fyX_y9yw, HlImptdLsKE. Gold: **50-60** pips. Also `structural`: beyond the sweep extreme, or sweep wick plus 5-10 pips. Test 30, 50, structural.
**Targets** [S] akZnuaHC4wc, N_sNFecB4Hs, VEuMZDgX7ww: candidate levels are the **opposite Asia extreme** (a long Grabber targets the Asia high), **daily pivot**, **EQ**, daily S1/R1 and PDH/PDL. **Only levels AHEAD of the entry in the trade direction count as targets** (above the entry for a long, below for a short). Sort them nearest first; these are the partial and final targets. The mentors' order "Asia low, then daily pivot, then EQ" describes a short from the Asia low, where EQ is ahead of the entry. **EQ is never a target when it is behind the entry**: a standard long that enters above EQ does not use EQ as a target or a retracement exit. Parameter `eq_retrace_exit`, default **off**, for later testing only. If no level is ahead of the entry, use R multiples: **1:1 first partial, 1:2 standard close, 1:3 full run**. A short that breaks and holds under EQ targets daily S1 then PDL. [I] for the ahead-of-entry filter (it follows from the mentors' examples; they never state it).
**Break-even:** section 5.1 (including "close beyond the daily pivot"). [V]
**Kill:** price keeps closing outside the range after the sweep; price trades through EQ with no rejection; no close back inside means no trade. [S]
**Filters:** counter-trend to the higher-timeframe bias means a smaller target (Asia high) and no runner. Skip strong one-way trend days. [S]
**Confluence:** 200 EMA agreeing, Asia boundary aligned with a pivot or PDH/PDL, London/NY open timing, POC or VAH/VAL near the sweep. [I]
**Gaps to expose as parameters:** EQ reference range (previous day or Asia midpoint), sweep depth, confirmation timeframe (5M default; test 15M), whether a second Grabber the same session is allowed. [P]

### S2. Asia sweep-and-fade (fake-out), Tier 2

Same pattern as the Grabber, traded from the fake-out directly. [S] v1.9 3.2
**Entry:** price breaks beyond the Asia high or low, sweeps liquidity, fails to hold, and a candle **body-closes back inside**. Enter against the sweep. Safer: wait for a second candle that holds. "Normal 25 to 30 pip trade." Example: Gold fake-out, test of the daily pivot, break back in. [S] rCFVedZGNKE, Ospdsixmg3Y
**Stop:** `fixed` 30 (index scalp) / 50 / **100 (Gold)**; or wick + 5-10. [V]
**Target:** EQ first, then the opposite Asia extreme; 1:2, or 3R to the far extreme. [S]
**Kill:** a close back outside after entry. If a breakout-style entry closes back inside the range, exit at once. [S]
**Day type:** `range`. This is the exception to the first-break rule in section 4. Code it separately from S3; do not blend. [S]

### S3. Asia first-break continuation, Tier 2

**Entry:** a candle **body-closes outside** the Asia range **with volume** (section 3.2). Either enter on the close, or wait for a retest that **holds**. Gold example: body close above the Asia high after a test. [S] 4-Xs5Q93NEE
**Stop** [V]: **50** (a close back inside the range invalidates the trade) or **100** beyond structural lows when the day has a lot of volume. 30 for index scalps.
**Target:** daily R1/R2, PDH, or 75% of ADR; in the Gold example 1:1 hit almost at once, then PDH/daily R1. [S] 4-Xs5Q93NEE
**Kill:** a close back inside the Asia range: exit at once. [S]
**OI-OI variant** [S, one video: -yhHeTPjwco]: close outside, close back inside, close outside again; enter in the direction of the third close. Low priority.
**Day type:** `trend`, direction = `first_break`.

### S4. Power Ranger (15-minute opening range, 5M break and retest), Tier 1

"My version of the ORB." [S] EKmnr4tIj-c
**Instruments:** NAS100 (8 videos), US30, Gold (rare). **Session:** New York cash open. The mentor says "it didn't seem to be working" in London and has no stats, so default **New York only**. [S] 7eYCFpO6rWA. The Asian-open version is in v1.9 only; leave it off. [I]

**Steps** [S] 2Aat5Y4FFLQ, EKmnr4tIj-c
1. Range = high and low of the **first 15 minutes after the 09:30 NY open** (09:30-09:45).
2. On the **5M** chart, a candle **body-closes outside** the range.
3. The **next 5M candle retests** the broken boundary, rejects, and **closes in the breakout direction**.
4. Entry: a **stop order** just beyond the retest candle (high for longs, low for shorts, plus `entry_offset` default 2 pips), **or** a **limit order** at the retest. Both are seen. [V] iSQHoGUtiyo
5. NAS only: optional **two-candle confirmation** (one gives direction, the second confirms). A single 1M candle can fake out and then continue. [S] QS670yNwWNs. The same mentor has not worked out US30 rules yet. Parameter `nas_two_candle`.

**Stop** [V]: **40 pips** (live NAS trade) or **50 pips** (second live NAS trade, with a buy limit). Test 40 and 50.
**Target** [V]: **120 pips = 1:3** on a 40 stop. The mentor chose 1:3 because **16-17 months of his own backtests** showed it most profitable. Alternatives seen: 2.5R on a 50 stop, 1.5R on one discretionary day. Test 1.5R, 2.5R, 3R. [S] 2Aat5Y4FFLQ, iSQHoGUtiyo
**Break-even:** about **halfway to target** in the 40/120 example. [S] / section 5.1 for the test grid.
**Range-size switch** [S] TACSdQ_dukg, iSQHoGUtiyo, QS670yNwWNs: range **>= 100 pips** means do **not** trade the breakout; trade the intra-range fade (S7). **< 100 pips** means breakout/retest. The mentor admits 100 is arbitrary (he skipped a 96-97.5 pip range). Parameter `range_switch=100`.
**Kill:** a candle closes back inside the range; chop with no break; price trapped inside the box; a 5M candle invalidates the entry (cancel the order and re-arm at the range extreme). [S]
**Expectation:** low win rate is normal ("three losses in a row, then a break even... true to the stats"); "9R up for August" is self-reported. [S] gPyx2Q9jbJs, 7eYCFpO6rWA
**Gaps:** the four ranger colours (green, red, black, white) are never defined. Do not build them. [S]

### S5. Pre-market ORB with SuperTrend, Tier 1

**Instruments:** Gold, DAX, NAS100 (US30 weak). **Sessions:** London open, NY open, and the Gold 03:00 SAST open. Not tied to a news day; skip high-impact news, holidays and low-volume days. [S] VQu6vbQ_c7I, 351_u2AbtS4

**Steps**
1. **Box** = high and low of the **30 minutes before** the open. Variants: **15 and 5 minutes**. Test 30 and 15 first. [V]
2. Entry: a candle **body-closes outside** the box. Above = buy, below = sell. **No retest. No 200 EMA filter.** Entry timeframe default 5M [P].
3. **Stop** on the **SuperTrend line (factor 1.6, ATR length 10)**; alternative: just beyond the opposite box edge. [S]
4. **Target open.** Trail the stop to the SuperTrend line at each candle close. Winners run 3R-9R (7-9R quoted). [S]
5. **Kill:** a candle closes back inside the box; no volume after the break (kill quickly); a flat SuperTrend (skip). [S]
6. **Limits:** "one bullet if you win, two if the first fails." The second trade is taken **only on a break to the opposite side** (the fake-out is what trapped the breakout traders). Stop for the day if it fails. [S]
7. **Gold two-sided pending-order variant** [S] pHbrhaQq1Zg: mark the box at 03:00 SAST, place a **buy stop a couple of pips above** and a **sell stop below**; if one side fakes out the other side drives. Parameter `two_sided_pending`. Time zone not stated (SAST assumed).

Reference win rate about 48% with winners 7-9R (self-reported). Gold example stop 80 after a fake-out. [S] VQu6vbQ_c7I, Jab3gfHOd0g
**DAX variant** (Playbook only, one file): 15-minute box at the London open; VWAP outside the box means continuation, inside means expect reversals; stop 80-90 points, target 1:1; exit if price consolidates 13 minutes. Tier 3. [V]

### S6. First-5-minute-candle fade (OES version A), Tier 2

A mentor's "old gold strat". Source: UBeqn0mqVLc. **The 86% hit rate over five years is self-reported, the data is not shared, and he does not call it OES.**
**Instruments:** Gold first. **Sessions:** London open **and** New York open (he says it works in both).

**Steps**
1. Mark the **high and low of the first 5-minute candle** after the open.
2. Whichever side **breaks first**, trade the **opposite** way. Break of the high means short; break of the low means long.
3. Target **1:1**.
4. `trigger` parameter: `touch` (enter as soon as the level breaks, as stated) or `close_back_inside` (wait for a close back inside). Test both. [V]
**Stop:** not stated. Default: beyond the extreme of the breaking move plus buffer; alternative **50 pips** (v1.9 OES stop). [P]
**Cancel:** the candle is not broken within `window` minutes (default 60); no volume and overlapping candles. [P]
Do not use the other OES claims (5-minute OES and 4-hour OES criteria are members-only). See section 8.

### S7. Intra-range fade, Tier 2

**Precondition:** opening range **>= 100 pips** (S4 switch). [S] TACSdQ_dukg
**Entry:** a candle breaks the range and **closes back inside**; the next candle tests and **rejects** the extreme; enter on the rejection. **Target:** the opposite end of the range. [S]
**Stop:** **never stated.** Default `structural` beyond the fake-out extreme plus buffer; test 30. [P]
Rare (4 videos). Treat the "95% hit rate" aside as unverified.

### S8. Pivot break-and-retest, Tier 2 (needs one other confluence)

**Entry (short):** price **breaks below daily S1** (body close, section 3.2), **retests from below**, S1 **holds as resistance** (section 3.2 hold). Sell; target **daily S2**. If S2 breaks and holds, hold or re-enter for S3. **Mirror** for R1 to R2, then R3 and R4. [S] omokY9-DOeI, QHVuC46fhYs ("breaks underneath daily S1, retest, hold... daily S2 is your target")
Weekly and monthly pivots: a test of a weekly pivot or monthly S1/R1 with a clean reversal candle is the "macro pivot bounce". [S]
**Condition (the user's ruling):** require at least **one other confluence type** (200 EMA direction, Daily Flip bias, VWAP/value-area agreement, PDH/PDL).
**Stop:** beyond the retested pivot or swing, **30-60 pips**. **Target:** the next pivot. **Avoid:** narrow, range-bound days around the central pivot.

### S9. 513 (ADR scale-in), Tier 2

"Five lines, one direction, maximum three positions." [S] huvTUAYOpVo. Members teach the details; the rule set below is what the transcripts and files agree on. Instruments: Gold, US30, NAS100. Videos: i65fyX_y9yw, 1WHHS1WAkpI, wj5NlP_vYnI, ew_2bQi_j78.

1. **Bias** from the daily candle.
2. **Five lines:** Daily Flip, POC, Asia high, Asia low, ADR boundaries.
3. **Bearish bias:** wait for price to trade **up** into the Asia high or POC, then **sell** on a rejection or a close back below. **Bullish bias:** wait for a drop into the Asia low or POC, then buy.
4. **Position 1** at the initial level. **Positions 2 and 3** on further pullbacks, **same lot size**, maximum three. Total risk across all fills stays inside the 1% limit (a position-size calculator splits it). The three positions are **one trade** for the trade-count rule.
5. **Stop** beyond the ADR boundary from the first entry: **1.25 x ADR** (example: ADR 20 gives a stop of 25). Fixed alternatives stated: 50 (Gold), 60 (US30), 100 (Gold). [V]
6. **Target:** **75% of ADR**, or the opposite Asia extreme or POC. Break-even at 80% or 1:1.
7. **Do not enter** if price is already at or beyond full ADR. Skip inside days when both Asia extremes are taken. [S]
8. Context test: Asia low to Asia high; if price holds above and continues it is a trend day, if it closes back inside it is a range day. [S] ew_2bQi_j78

**Do not build** the "5/13 EMA cross" version. The transcripts have no mention of a 5 or 13 EMA. [S audit]

### S10. First pullback after a trend, Tier 2

**Idea:** buy (or sell) the **first pullback** that holds support after a strong move or a new high. [S] AzaqdQTwrSY, u1kDRw2_Uyo, cnuJ5Tuj0P0 (50 videos, mostly Gold)
**Definition of "first pullback"** [P]: the first retracement of **30-60%** of the last impulse leg, with no close beyond the level that started the move.
**Entry:** when support (or resistance) forms and **holds** (section 3.2), or on a body close away. A first pullback **into the Daily Flip** then continuing is also used. [S] EZ7g-5raVQk
**Gold example** [S] AzaqdQTwrSY: entry at the POC after a new high, **100-pip stop, 100-pip target**. **Second use** [S] u1kDRw2_Uyo: Asia low still untested, the first pullback is the continuation; if daily S1 breaks, **S2** is the target.
**Targets:** daily R1/R2, session high, VAH; VWAP or the 200 EMA are the logical targets for pullback trades. [S] KwvUBdZ5_TU. **Stop** otherwise not stated: test 100, structural, ACS multiples.
**Day type:** `trend`.

### S11. $5 grids (Gold only), Tier 3

Mark every **$5** level (50 pips). Price approaches a grid line, **rejects and holds**, trade. **Stop** up to **$2.50 (about 25-35 pips)**; stated values 30, 35, 47; one trader takes 1:1 with $5 each way. **Target:** the **next $5 line**. Also used as **confluence** stacked with Asia low, EQ and daily S1. [S] zP7eVtQDTZI, 9FbvuJX2eDs, lXWpqSyq5DM, irwpiARue4E

### S12. Tier 3 (build last)

- **Fibonacci quadrants scale-in** (Gold, US30): four equal positions at 0%, 25%, 50%, 75% of the way to the stop, one stop at 100%; stops 250 US30, 165 NAS, 50 Gold; target POC, Asia extreme, Daily Flip or ADR boundary. How the structural stop is chosen is a gap. [S, 9 videos]
- **Trend line third touch / counter-trend line break:** rules loose (bodies or wicks not stated). [S]
- **GBPJPY 30-minute breakout** (Playbook only): 30M candle closes beyond support/resistance, pending stop at its extreme, **30-pip stop**, 10-pip first target. One file. [V]

---

## 7. Strategy-to-instrument map (use as the default test matrix)

Videos where the strategy and the instrument are discussed together (within about 400 characters).

| Strategy | Gold | NAS100 | US30 | DAX | BTC | Run on |
|---|---|---|---|---|---|---|
| S1 Grabber | 51 | 36 | 34 | 3 | 0 | Gold, NAS100, US30 |
| S2/S3 Asia plays | 150 | 102 | 76 | 19 | 5 | Gold, NAS100, US30 |
| S4 Power Ranger | 2 | 8 | 4 | 0 | 0 | NAS100, US30 |
| S5 Pre-market ORB | 38 | 18 | 8 | 31 | 7 | Gold, DAX, NAS100 |
| S6 First-5-minute fade | Gold stated | not stated | not stated | not stated | | Gold first |
| S8 Pivot retest | 185 | 119 | 78 | 7 | 14 | Gold, NAS100, US30 |
| S9 513 | 13 | 6 | 7 | 4 | 1 | Gold, US30, NAS100 |
| S10 First pullback | 33 | 6 | 10 | 4 | 3 | Gold |
| S11 $5 grids | 5 | 2 | 0 | 2 | 0 | Gold |

**EURUSD, GBPUSD, USDJPY:** no strategy is ever given for them (EURUSD never appears; USDJPY twice; GBPUSD 51 videos, no setup). Leave them out. The earlier EURUSD asia_fade backtest (profit factor 0.70) tested a strategy on a pair the mentors never trade it on. **BTCUSD:** weak support. Test last.

---

## 8. Do not build

| Item | Reason |
|---|---|
| Three-box mechanical strategy | Never enumerated on stream. Members-only. |
| OES / OBS criteria beyond S6, and the 4-hour OES | Members-only ("join Project G"). Only partial hints. |
| Cracker | Legacy. The daily call and its two levels come from a proprietary indicator that cannot be reproduced. Build only if the levels become available as inputs. |
| Ranger colours (green, red, black, white) | Four named, none defined. |
| 9/25 EMA crossover, 5/13 EMA cross | 0 hits in the transcripts. |
| Genesis Wave, "10 is 10" TP, Range Fill as a setup | No rules, or speech noise. |
| IFVG, candlestick types 3 and 5 | Style the mentors compare against; thin. |
| Bonang CV/PRV maths, Iron 2000, Gold Sentinel | No formulas / commercial products. |
| CVD absorption, Thursday-80% / Monday-40% "edge" | One file or one mentor's journal, presented as a rule. |

---

## 9. Backtester requirements for these strategies

1. **Two modes** (user's standing request): (a) *all possible trades* mode, for improving strategies, no daily caps; (b) *rules mode*, following the live rules (two trades per day, 2% maximum loss per day).
2. **Parameter sweeps per strategy:** every [V] and [P] item above. Tune the section 3.2 definitions first, then stop and target, then the confluence count. Prefer a broad plateau of good cells over a single best cell. Hold out the last part of the data for validation (user chose a 70/30 split).
3. **Session logic** uses the DST-aware anchors in section 1. A bot built on fixed SAST times enters an hour early in winter.
4. **Sample warning:** the transcripts cover about 5.5 months (April-September 2026). The mentors' stated numbers are from that window. Backtest on the user's own three years of 1-minute data.
5. **Trade Inspector:** every trade records which level, which entry mode, day type, and which confluence types were present, so the user can check it on screen.
6. **Verdict labels** per strategy and instrument: looks real, not enough trades, falls apart on costs, only one lucky period.

---

## 10. Acceptance checks the agent should run for each strategy

For each strategy write tests on synthetic candles, in `trading-engine/tests/strategies/`:

1. **Positive case:** build the exact scenario in the step list and assert one entry, with the stated stop and target.
2. **Wick-only break** must not count as a close beyond a level.
3. **Close back inside** after entry triggers the kill rule.
4. **DST test:** the same setup on a US-summer day and a US-winter day must fire at the same New York clock time (15:30 vs 16:30 SAST).
5. **Trade limit:** a third trade in a session is refused in rules mode; a three-position scale-in counts as one.
6. **News window:** an entry inside the window is blocked.
7. **Grabber targets:** a long entered above EQ must never list EQ as a target; a short entered before price reaches EQ may.
8. **Break it on purpose:** flip one condition and confirm the test fails.
