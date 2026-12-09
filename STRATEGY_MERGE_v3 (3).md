# 2GS strategy merge v3.3 (9 December 2026)

Continues `AUDIT_REPORT_v2.md` and `STRATEGY_SPEC_v2.json`. Read those first for the evidence links. This file adds three things they did not do: (1) a cross-file overlap check, (2) a strategy-to-pair table for the bot's eight instruments, (3) the v1.9 items that the v2 spec dropped.

**How it was built.** I downloaded all ten repo files and counted each strategy in every AI-written file. I then counted, in the raw transcript (417 videos), how many videos mention each strategy within about 400 characters of each instrument. The counts are video counts, so the doubled text does not affect them. Every number here is a count I ran, not a figure copied from a summary file.

---

## 1. Overlap across the AI files

Count of mentions per file (the strategy name only, case-insensitive). A zero means the file never names it.

| Strategy | v1 master | Strategy list (38 variants) | 1ST list | Stacked playbooks | Playbook | List 2 | Verdict |
|---|---|---|---|---|---|---|---|
| Grabber | 23 | 18 | **0** | 276 | 31 | 29 | In 5 of 6. **Core** |
| Cracker | 20 | 47 | 6 | 268 | 26 | 22 | In all 6. Real, legacy |
| Opening range / ORB | 19 | 46 | 12 | 93 | 30 | 15 | In all 6. **Core** |
| Power Ranger | 7 | 8 | **0** | 37 | 12 | 7 | In 5 of 6. Core, thin |
| OES / OBS | 14 | 38 | 8 | 388 | 34 | 12 | In all 6. Rules undisclosed |
| 513 | 8 | 11 | 4 | 134 | 21 | 9 | In all 6. Real |
| Pivots | 36 | 38 | 19 | 343 | 68 | 18 | In all 6. Module |
| Daily Flip | 27 | 33 | 6 | 310 | 54 | 26 | In all 6. Module |
| POC / value area | 26 | 39 | 12 | 61 | 33 | 21 | In all 6. Module |
| VWAP | 31 | **0** | 34 | 129 | 53 | 16 | In 5 of 6. Module only |
| SuperTrend | 9 | 19 | 4 | 8 | 22 | 10 | In all 6. Part of ORB |
| $5 grids, Fibonacci scale-in, trend line, candlestick types | 3-4 | 0-3 | 0 | 5-43 | 14-39 | 3-5 | Playbook only. One-file items |
| Iron 2000, Gold Sentinel, Bonang | 1-2 | 0-8 | 0 | 57-105 | 14-19 | 3-12 | Commercial or undisclosed. Skip |

**What this says.** Every file agrees on the same short list: Grabber, opening range (ORB and Power Ranger), Cracker, OES, 513, plus the level modules (pivots, Daily Flip, POC, VWAP). Everything past that appears in the Playbook alone. The 1ST list never names the Grabber or the Power Ranger, which fits the audit's finding that it is generic. Nothing in the other files contradicts the v2 spec's tiers.

---

## 2. Strategy-to-pair table

Videos where the strategy and the instrument appear together (within about 400 characters). Videos that mention each instrument at all: Gold 391, NAS 378, US30 343, DAX 180, Bitcoin 171, GBPJPY 66, GBPUSD 51, USDJPY 2, EURUSD 0.

| Strategy | Gold | NAS100 | US30 | DAX | BTC | Use on |
|---|---|---|---|---|---|---|
| Grabber | 51 | 36 | 34 | 3 | 0 | **Gold, NAS100, US30** |
| Cracker | 53 | 28 | 40 | 1 | 2 | US30, Gold, NAS100 (legacy) |
| ORB / open range | 38 | 18 | 8 | 31 | 7 | **Gold, DAX, NAS100** |
| Power Ranger | 2 | 8 | 4 | 0 | 0 | **NAS100**, then US30 |
| OES / OBS | 33 | 6 | 3 | 0 | 1 | Gold only (rules unknown) |
| 513 | 13 | 6 | 7 | 4 | 1 | Gold, US30, NAS100 |
| Asia sweep / fake-out | 150 | 102 | 76 | 19 | 5 | Gold, NAS100, US30 |
| ADR | 80 | 57 | 67 | 10 | 2 | Gold, US30, NAS100 |
| VWAP | 68 | 28 | 19 | 45 | 23 | DAX and Gold (module) |
| 200 EMA | 102 | 54 | 71 | 20 | 4 | Gold, US30, NAS100 |
| First pullback | 33 | 6 | 10 | 4 | 3 | Gold |
| $5 grids | 5 | 2 | 0 | 2 | 0 | Gold only |
| Fibonacci scale-in | 5 | 1 | 5 | 1 | 0 | Gold, US30 |

**For the eight instruments in the bot:**

| Instrument | Verdict |
|---|---|
| XAUUSD (Gold) | Every strategy. The mentors' main market. |
| NAS100, US30 | Grabber, Power Ranger, Cracker, ORB, Asia plays. |
| DAX | ORB and VWAP only. Grabber and Cracker barely appear. |
| BTCUSD | Weak. 171 videos mention it but no strategy is tied to it. Test last. |
| EURUSD, GBPUSD, USDJPY | **No strategy is ever given for these.** EURUSD never appears. USDJPY appears twice. GBPUSD appears in 51 videos with no setup. |

**Plain consequence.** The December EURUSD asia_fade backtest (29% win rate, profit factor 0.70) tested a strategy on a pair the mentors never trade it on. That result says nothing about the strategy. Run backtests on Gold, NAS100, US30 and DAX first.

---

## 3. Items the v2 spec dropped from v1.9

The v2 spec kept the build-order items and left out several v1.9 sections that your bot docs still refer to by number. They are restored here with a checked status.

| v1.9 | Name | Transcript check | Status now |
|---|---|---|---|
| 3.15 | First pullback after a trend | 190 mentions in 50 videos, mostly Gold | **Real.** Stop never stated, so tune it. Tier 2 |
| 3.20 | Fibonacci quadrants scale-in | 56 mentions in 9 videos (Gold, US30) | Real but rare. Tier 3 |
| 3.22 | Trend line third touch | "third touch" 29 mentions; trend line 564 mentions in 76 videos | Real. Rules loose (bodies or wicks not stated). Tier 3 |
| 3.11 | Sweep-then-reverse family | Same pattern as the Grabber and Asia fade | **Merge into S01 and S03.** Not separate |
| 3.17 | "50 is 50" | 175 mentions in 43 videos, mostly Gold | Fixed 50-pip stop and target on Gold. Tier 3, test as a stop/target mode, not a strategy |
| 3.18 | IFVG | 4 hits for "ifvg" | Style the mentors compare against. Do not build |
| 3.21 | Candlestick types / "10 is 10" | Audit found the hits mostly speech noise | Do not build |
| 3.16 | 513 | 30 videos, real (ADR scale-in) | Kept as S05. Drop the 5/13 EMA "Version 2" |
| Playbook 21 | DAX 15-minute opening range with VWAP inside or outside | "vwap inside/outside" appears twice | Treat as an ORB variant on DAX. One file, tier 3 |
| Playbook 21 | GBPJPY 30-minute breakout | 8 hits | One file. Tier 3, last |

I re-ran the audit's two biggest removals on the raw text and agree: "25 EMA", "13 EMA" and "5 EMA" return zero hits, so the 9/25 and 5/13 crossovers stay deleted.

---

## 4. Build order for the bot (final)

1. **Grabber** on Gold, NAS100, US30. Asia sweep, close back inside, EQ hold or rejection.
2. **Opening range** on Gold, DAX, NAS100 (30-minute box with SuperTrend); **Power Ranger** on NAS100 and US30.
3. **Asia first-break** plays on the same three markets.
4. **Modules** (not strategies): ADR, Daily Flip, POC and value area, 200 EMA, pivots, VWAP (DAX).
5. **513**, then **first pullback**, then **$5 grids** (Gold).
6. Tier 3 last: Fibonacci scale-in, trend line third touch, DAX/GBPJPY variants, Cracker if the daily levels ever become available.
7. **Do not build:** OES, the three boxes, the 9/25 and 5/13 crossovers, Genesis Wave, "10 is 10", Iron 2000, Gold Sentinel, Bonang, IFVG.

---

## 5. Things the bot must get right

- **Session times.** Anchor to 09:30 New York and 08:00 London, not fixed SAST. Today the NY open is **16:30 SAST**. The mentors' 15:30 is US summer time.
- **Asia window.** Make it a parameter and test 01:00-06:00 and 00:00-05:00 SAST.
- **Stops and targets.** Every number is a starting value to tune, as in v1.9 section 12.
- **Sample size.** The transcripts cover about 5.5 months (April to September 2026). Test on your own three years of data.

---

## 6. What cannot be recovered from the transcripts

Same list as the audit, unchanged after this pass: the three-box checklist, the OES criteria, the Cracker daily levels, the Ranger colours, the intra-range stop, sweep depth, and the mentors' own daily loss limit. The paid group mentioned most often is "Project G" (3,312 hits for "project g" or "prodigy" in the raw text), so that is where the missing rules are.

## 7. Open decisions for you

1. **Keep or retire the weaker files.** Recommend archiving everything except `MASTER STRATEGY 2.txt`, the Freebluff PDF, `merged all.txt.gz`, the audit and this file.
2. **Make the repo private.** It is public and holds the full transcripts and a compiled playbook of paid material.

---

## 8. Transcript deep-dive on the most complete strategies (v3.1)

**Method.** I did not read the 52M characters. I searched them with scripts on my side, kept only rule-like passages near each strategy name, and read the best matches. About 25 queries, 12 strategies. Video IDs are YouTube IDs (`youtu.be/ID`). Most results confirm the audit. The items below are **new or sharper**.

| Strategy | New detail | Video |
|---|---|---|
| **Power Ranger** | The mentor chose 1:3 because 16-17 months of his own backtests showed it was the most profitable reward-to-risk for this strategy. That is the real evidence behind 40 stop / 120 target. | 2Aat5Y4FFLQ |
| Power Ranger | A second mentor backtested it while ignoring bank holidays, so his stats include thin-volume days. He expects losing streaks: "three losses in a row, then a break even... true to the stats". Plan for a low win rate. | jwtuRGd4wZU, gPyx2Q9jbJs |
| Power Ranger | Whether it works in London is untested ("half-heartedly looked at it... didn't seem to be working"). Run it on the New York open only. | 7eYCFpO6rWA |
| **Pre-market ORB** | A mentor describes the Gold version: mark the box at the 03:00 open, place a buy stop a couple of pips above and a sell stop below. If one side fakes out, the other side drives. This is a two-sided pending-order version, which v1.9 does not have. Time zone not stated (SAST assumed). | pHbrhaQq1Zg |
| ORB | After a fake-out the second trade goes the other way, with the stop on the SuperTrend and no target (trail only). Matches v1.9. | VQu6vbQ_c7I |
| **Grabber** | "A-tier Grabber": the first candle moving away from EQ is the confirmation; the safer entry is a second candle that holds. A stop above the high is "a 30". One mentor will not trade US30 in London. | tbSYRXaRRok, rCFVedZGNKE, zBmMxh0pd2o |
| **ADR** | Worked example: stop = 1.25 x ADR, target = 75% of ADR. Confirms the numbers in S-M1. | lXWpqSyq5DM |
| **EQ** | Three different videos define it the same way: 50% of the previous daily range (fib from previous high to low). The "Asia range midpoint" in the Grabber summaries is a variant, so test both. | Y3NFGZEk7Vw, 6AdEy9P1MQo, rCFVedZGNKE |
| **Asia first break** | Re-confirmed with a week of examples (Monday, Tuesday, Friday all continued in the direction of the first Asia break). One mentor also says Gold has done this lately. | tx3I58imzr4, WUJHAa07nc0 |
| **First pullback** | Worked example on Gold: first pullback after a new high, entry at the POC when support forms, **100-pip stop and 100-pip target** (1:1). A second use: after the Asia low is untested, the first pullback is a continuation setup, and S2 is the target if S1 breaks. Stops vary, so tune it. | AzaqdQTwrSY, u1kDRw2_Uyo |
| **$5 grids** | Stops stated as 30, 35 and 47 pips; one trader takes it 1:1 with 5 dollars each way. Also used as **confluence**: the grid line stacked with Asia low, EQ and daily S1. The target is the next $5 line. | zP7eVtQDTZI, 9FbvuJX2eDs, lXWpqSyq5DM |
| **Daily Flip** | Used for bias flips: below the flip the bot stays short, then closes shorts and flips long the moment price holds above the flip with POC support. One mentor closes all trades at the flip. | TbW-82JCy0g, cnuJ5Tuj0P0 |
| **DAX** | "DAX really respects the Asia structure." A mentor sells a rejection wick inside the VWAP value area. London VWAP and current-day VWAP are separate levels. | xxXD_ecyqm0, wc0z4q_JAZw |
| **Gold in London** | Confirmed as one mentor's rule ("a no-go"; moves at the COMEX open). A second mentor calls it "a chop fest as of late". Test Gold sessions separately. | Hct3c3pkFTs, rx4m-virL-w |
| **Time shift** | A mentor explains the London open being an hour late as daylight saving. Supports the audit's point that every mentor time is a US/UK summer time. | Y-DqmjxvDPE |

**What the deep-dive did not find.** Nothing that fills the audit's unrecoverable list (three boxes, OES criteria, Cracker levels, Ranger colours, intra-range stop, sweep depth). The mentors do not say them on stream.

**Changes to the build list.**
1. Power Ranger: keep 40 stop / 120 target as the default, since it rests on the mentor's 16-17 month test. Keep 50 / 2.5R as the test alternative.
2. Add a two-sided pending-order mode to the pre-market ORB test list.
3. First pullback: add 100 / 100 as its first test value on Gold.

---

## 9. Second deep-dive (v3.2): day type, break-even and numbers

Same method as section 8 (searches on my side, about 30 more queries across the transcript). The most useful result is that the mentors **do** classify the day before choosing a trade. That is what your bot needs to pick which strategy to run.

### 9.1 Day-type rules the mentors state

| Rule | Source | Video |
|---|---|---|
| Price trades from one Asia extreme to the other. If it **holds beyond** the far extreme and continues, it is a **trending day**. If it **closes back inside** the Asia range, it is a **range-bound day**. The mentor says they have taught this "forever". | Stated | ew_2bQi_j78 |
| If Asia lows **and** Asia highs are both taken and price cannot get away from them, it is a choppy day. Need to hold above Asia highs (or below the lows) for any momentum. | Stated | rHCT_UD-sTE |
| **Asia expansion** means London is the correction and New York is the continuation. **Asia range** means London expands into the NY open, and NY is then the correction. | Stated | Hct3c3pkFTs, dBzIhJ8qDGM, j1kgRznKTDk |
| A break and hold through daily R2 means a trending day. | Stated | HUmsIZAL7gk |
| On a range day, if the high of the day is in and price reverses, the target is the untested low of the day. | Stated | x_KGdDFsae8 |
| US bank-holiday Mondays have low volume, so expect chop on the indices. | Stated | WDENZh8k3AY |
| Fridays: expect pullbacks, reversals and fake-outs. Do not expect continuation. Month end adds chop. | Stated (many videos) | 6KVsWnhqkvw, ymkKNlnOzks, _IwRV5PoOEQ |
| **Treat each instrument on its own.** One mentor warns against trading NAS because US30 drove up: "NASDAQ is also independent". | Stated | i65fyX_y9yw |

**Suggested way to use this in the bot (my reading, not a mentor rule; test it).**

| Day type | How the bot detects it | Strategies to run |
|---|---|---|
| Trend day | Price holds beyond the far Asia extreme after taking the first one | Asia break continuation, first pullback, 513, ORB |
| Range day | Price closes back inside the Asia range | Grabber, Asia fade, intra-range |
| Chop day | Both Asia extremes taken with no hold; US holiday; Friday; month end | Skip, or smaller size |

### 9.2 Break-even depends on the target

Found in two videos and not stated this way in v1.9. **If the plan is 1:1, move to break-even at about 80% of the way** (UVtnl5fKtpM). **If the plan is 1:2, move to break-even once price reaches 1:1** (oWj6ZtGWAXc, 1WHHS1WAkpI). So the break-even trigger is a function of the target, not a separate setting. Test "80% when target is 1:1" and "1:1 when target is 1:2 or more" as one rule.

### 9.3 Numbers and stops

| Item | Detail | Video |
|---|---|---|
| Asia fade on Gold | Fake-out, test of the daily pivot, break back in. **100-pip stop.** | Ospdsixmg3Y |
| Opening-range trade on Gold | 80-pip stop, after a fake-out of the range. | Jab3gfHOd0g |
| Pullback targets | The logical targets for a pullback trade are VWAP or the 200 EMA. | KwvUBdZ5_TU |
| 513 context | Two-week bootcamp backtest. Take Asia lows, trade to Asia highs. Same hold-or-close-back-inside test as the day-type rule above. | ew_2bQi_j78 |
| SuperTrend | Both settings re-confirmed: factor 1.25 with ATR length 10 (stops), factor 1.6 (ORB). | -nE6jJV5N4s, VQu6vbQ_c7I |
| Prop risk | Example on a funded account: maximum loss per day 5%, risk 2% per position, so up to two full-size positions at once. | 5lui6kicAVc |
| News | A prop firm's news rule: 3 minutes before and after. Before news, mentors avoid breakout trades. | k9ZKoYqSDDE, bsywKNPE_ks |
| Outside ORB test | A non-mentor trader's two-month ORB test on London showed an average 1.4 reward-to-risk (shown on stream). Not the mentors' own data. | 7AcRagciqxw |

### 9.4 What this changes in the build list

1. **Add a day-type classifier first**, ahead of the strategies. It uses only Asia high, Asia low and what price does after taking the first one.
2. Make break-even a function of the planned target (section 9.2).
3. Add Friday and US-holiday flags as reduce-or-skip filters.
4. Run each instrument on its own signals. Do not copy a signal from US30 to NAS100.

---

## 10. Third deep-dive (v3.3): gaps closed and gaps that stay open

About 20 more searches, aimed at the gaps the audit listed. Only some of them returned anything new.

### 10.1 New

| Item | Detail | Video |
|---|---|---|
| **First-5-minute-candle fade (OES version A)** | A mentor gives away "my old gold strat": mark the high and low of the **first 5-minute candle after the open**, in **London and New York**. Whichever side breaks first, **trade the opposite**, target **1:1**. He claims an **86% hit rate over five years**. That figure is self-reported and the data is not shared; he says he will automate it. The stop is not stated. He does not call it OES, so the link to OES is still an inference. This is the first stated source for v1.9 section 3.7. | UBeqn0mqVLc |
| **Trades per day** | "One trade idea, and then multiple positions if you scale in." So a scale-in counts as **one trade**. A mentor's plan: two trades a session, a second chance after a first loss, done after two losses. | v3VwFq9Ot5I, mZkNsG8DiSY |
| **Asia-high body-close entry** | Entry on a bodily close above the Asia high after a test. Technical stop of 50 (a close back inside the range invalidates it), safer stop of 100 beyond the structural lows because of the volume that day. The 1:1 almost hit at once; the target was the previous daily high and daily R1. | 4-Xs5Q93NEE |
| **Sweep depth (weak)** | A second-hand remark that "20 pips past the liquidity is where it will be swept", from a student's coded algo, said in a joking exchange. Low confidence. Use it only as one test value. | HUmsIZAL7gk |

### 10.2 Searched again, still not found

Power Ranger entry-order type (stop or limit), intra-range stop, and the numeric meaning of "volume" and "hold". The mentors judge these by eye. The v1.9 section 11 definitions stay as the way to turn them into numbers.

### 10.3 Verdict

Further searching has hit diminishing returns: each extra round of about 20 searches now finds one or two new items and mostly re-confirms what is already here. The remaining gaps are not missing from the search; the mentors do not state them. Treat them as parameters and let the backtest decide.

**Ready to implement (rules known well enough to code, with unknown numbers left as tunable settings):**
1. Day-type classifier (section 9.1)
2. Grabber (S01)
3. Asia first-break continuation and fake-out fade (S03)
4. Opening-range family: pre-market ORB with SuperTrend (S02b) and Power Ranger (S02a)
5. First-5-minute-candle fade (10.1, test on London and New York)
6. Pivot break-and-retest, with one other confluence (S04)
7. 513 scale-in (S05) and first pullback
8. Modules: ADR, Daily Flip, POC and value area, 200 EMA, VWAP
9. $5 grids on Gold

**Not ready:** the three boxes, the OES criteria beyond 10.1, the Cracker levels.
