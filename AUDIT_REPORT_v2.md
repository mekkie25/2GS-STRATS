# 2GS strategy audit (v2.0, 9 December 2026)

**Scope.** I read `MASTER STRATEGY 2.txt` (v1.9) and the Freebluff dossier PDF in full. I inventoried the other strategy files and sampled them. I then tested claims against the raw transcript (`merged all.txt.gz`, 417 videos) with about 40 targeted searches. Every claim marked "checked" has a video link with a timestamp that is accurate to about 30 seconds. The companion file `STRATEGY_SPEC_v2.json` is the bot-facing version of the same findings.

**What I did not do.** I did not read the 900 KB `2GS STRATEGIES FROM TRANSCRIPTS.txt` or the 167 KB `Master Playbook` line by line. I checked their structure and searched for items v1.9 might have dropped. I did not re-verify every number in v1.9. v1.9's own seven search rounds covered many of them, and I only re-tested the ones that looked doubtful.

---

## 1. Bottom line

1. **v1.9 is a good base. Keep it.** Its core rules hold up: Grabber, ORB, Cracker call-and-levels, "body close", EQ, 1% risk. Most of its "[CONFIRMED]" tags are accurate.
2. **It has real errors that would hurt a bot.** The biggest ones are time zones (section 4, items 1 and 2) and a few strategies that do not exist in the transcript at all (section 4, item 6).
3. **The mentors say they trade two things: a liquidity model and the open range** ([6Qxd6I8COnc @1:35:03](https://youtu.be/6Qxd6I8COnc?t=5703)). The rest is variants, modules, or older models. That gives you a build order: Grabber family first, opening-range family second.
4. **Several of the most important rules cannot be recovered from the streams.** The three-box strategy, the OES criteria and the Cracker's daily levels are all members-only. Section 7 says how to close each gap.

---

## 2. Facts about the corpus that change how you read every file

| Fact | Detail |
|---|---|
| **Text is duplicated** | 414 of 417 videos contain the whole transcript twice (a plain version, then a timestamped copy). The real size is about 23 million characters, not 52.8 million. |
| **Mention counts in v1.9 §10 are exactly 2× too high** | Grabber 618 → **309**; Pivots 2,874 → **1,437**; OES/OBS 342 → **171**; 513 170 → **85**. Video counts are correct, and the ranking of strategies by frequency still holds. Any "stops stated N times" figure should be halved. |
| **The window is about 5½ months, not two years** | The 98 titles that carry a date run from **8 Apr to 16 Sep 2026**. Another 30 titles say "2026" without a date and only 2 say 2025. I cannot prove the 319 undated videos are in the same window, but nothing contradicts it. Backtest on your own market data, because the transcripts only show how the mentors traded this one period. |
| **Several strategies are members-only** | "Join Prodigy and you'll find out what OBS is" ([Emdt8NMD8Dk](https://youtu.be/Emdt8NMD8Dk?t=4951)). |

---

## 3. The ten files and how far to trust them

| File | What it really is | Verdict |
|---|---|---|
| `MASTER STRATEGY 2.txt` (v1.9) | Merge of six AI files plus seven transcript search rounds | **Best base.** Fix items in section 4. |
| `# MASTER STRATEGY FILE v1.txt` | Earlier version of the same merge | Superseded. Retire. |
| `2GS STRATS BY FREEBLUFF.pdf` | Independent dossier built from the transcript, with timestamps | **Most useful second opinion.** Three over-reads, see section 5. |
| `STTRATEGY LIST.txt` | 38 "entry variant" templates | Source of several invented variants. Use as a cross-check only. |
| `Master Playbook All Strats Merged.txt` | 24-section extraction | Useful detail. Includes banter and name-only items. |
| `2GS STRATEGIES FROM TRANSCRIPTS.txt` | About 8 separate AI playbooks stacked together, so the same strategy appears many times, mostly "Not stated" | Little new content. KGO's liquidity model section is empty. |
| `1ST 2GS STRATEGY LIST.txt` | Reads like generic AI trading advice ("non-negotiables", "confidence score 9.8/10") | **Lowest reliability.** Several "rules" are not in the transcript (section 6). |
| `STRATEGY LIST 2 (FROM CLAUDE NOT COMPLETE).txt` | Index of strategy families, never finished | Superseded by v1.9. |
| `merged all.txt.gz` | The raw transcripts | The ground truth. |
| `README.md` | 12 bytes | Empty. |

`MERGED_STRATS_FROM_TRANSCRIPTS` and `NOTEBOOK_LM_STRATEGY_EXTRACTION`, which v1.9 lists as sources, are **not in the repo**. A few v1.9 items are tagged "ONE FILE" because of them, and I could not check those files.

---

## 4. Corrections to v1.9

1. **Asia hours are not fully resolved.** v1.9 declared the 00:00–05:00 version "not supported by the transcripts". The transcripts do support it. A viewer says Asia is now midnight because of the daylight-saving change, and the other mentor replies that the indicator is "still set for 1 to six" ([IrCyH6HZqWA](https://youtu.be/IrCyH6HZqWA?t=1611)). The standard window, 01:00–06:00 UTC+2, is stated in several videos ([k9ZKoYqSDDE](https://youtu.be/k9ZKoYqSDDE?t=6405), [EZ7g-5raVQk](https://youtu.be/EZ7g-5raVQk?t=2655)). **Make the window a parameter and test both.**
2. **"NY open 15:30" is only true in US summer time.** A mentor says the US daylight-saving change moved the NY session to 3:30 ([H9cKCTubm_0](https://youtu.be/H9cKCTubm_0?t=835)). Every video is from April to September, so all quoted times are US-DST times. **Today (9 Dec) the NY open is 16:30 SAST.** A bot built on fixed SAST times would enter an hour early. Anchor to 09:30 America/New_York and 08:00 Europe/London.
3. **Counts are doubled** (section 2).
4. **Power Ranger "RESOLVED 40 stop / 120 target" is too strong.** That example exists ([2Aat5Y4FFLQ](https://youtu.be/2Aat5Y4FFLQ?t=5782)). A second live example uses a **50-pip stop, 2.5R target and a buy limit**, not a stop order ([iSQHoGUtiyo](https://youtu.be/iSQHoGUtiyo?t=3683)). A third day was closed at 1.5R. Treat stop 40–50, target 2.5–3R and limit-vs-stop entry as parameters.
5. **SuperTrend ATR length is no longer a gap.** One mentor states "factor 1.25, ATR length 10" ([-nE6jJV5N4s](https://youtu.be/-nE6jJV5N4s?t=10063)). The ORB mentor states only the factor, 1.6 ([VQu6vbQ_c7I](https://youtu.be/VQu6vbQ_c7I?t=3406)). Use ATR length 10 as the default and test it.
6. **Remove things that do not exist in the transcript.**
   - **9/25 EMA crossover:** 0 hits for "25 EMA", 3 for "9 EMA".
   - **513 "Version 2" (5/13 EMA cross):** 0 hits for "5 EMA" and 0 for "13 EMA". The real 513 is an ADR-based three-position scale-in with a position calculator ([i65fyX_y9yw](https://youtu.be/i65fyX_y9yw?t=31337), [1WHHS1WAkpI](https://youtu.be/1WHHS1WAkpI?t=2057)).
   - **Genesis Wave:** 11 mentions, no rules.
   - **"10 is 10" fixed TP1:** the hits are mostly banter or speech noise. The real rules are "50 is 50" and "100 is 100".
   - **Range Fill as a named setup:** 2 mentions. Gap-fill talk is real (44 mentions) but the mentors say it is not timed.
7. **"KGO's model" is not name-only.** It is one of the two strategies the mentors say they trade. It is probably the Grabber family: a worked "liquidity model" trade sells, aims for the Asia lows and runs about 1:3 ([W5Yt5o4byDA](https://youtu.be/W5Yt5o4byDA?t=2942)). That link is an inference, not a stated fact.
8. **Cracker is legacy.** The mentor who built it says it "still works" but "what we've been using now moving forward" has a higher win rate ([Rn5j-kPGM28](https://youtu.be/Rn5j-kPGM28?t=2989)). Its two daily levels come from a proprietary indicator that went through at least five versions ([hbWENXlT4LM](https://youtu.be/hbWENXlT4LM?t=2170)). A bot cannot compute them. Drop it to tier 3 unless you can obtain the levels.
9. **Numeric risk limits exist.** v1.9 listed "no numeric daily loss limit". Found: the prop contract caps risk at **2% per trade per instrument** and allows re-risking after a loss ([U_bPsqm1-2Q](https://youtu.be/U_bPsqm1-2Q?t=2225), [-yhHeTPjwco](https://youtu.be/-yhHeTPjwco?t=1839)); Vault Fund has a **5% daily drawdown** ([mpLP_GYlXDY](https://youtu.be/mpLP_GYlXDY?t=4411)). These are prop rules. The mentors' own default is 1% and two trades a session ([x_KGdDFsae8](https://youtu.be/x_KGdDFsae8?t=2591)).

---

## 5. Corrections to the Freebluff dossier

1. **"No trade when EQ and the daily pivot are within about 20 pips."** This is a misreading of one remark. The mentor says he dislikes price getting that close to another level and then reversing, calling it "trappy" ([iSQHoGUtiyo](https://youtu.be/iSQHoGUtiyo?t=3590)). That is not a filter. It also conflicts with the mentors' habit of stacking nearby levels as confluence.
2. **"5% daily limit used by the senior trader, 2% max on Vault Fund."** Mixed up. 2% is the per-instrument contract cap, 5% is the Vault Fund daily drawdown, and the "daily limit" sizing method is Bonang's, who uses no stop loss. See section 4, item 9.
3. **"The new strat and the Power Ranger are used interchangeably."** Inferred, not stated. The mentor who built the Cracker presents the three-box strategy as its replacement. The Power Ranger is another mentor's version of the ORB ([EKmnr4tIj-c](https://youtu.be/EKmnr4tIj-c?t=2627)).
4. **Intra-range stop "about 30 pips."** I could not find a stop stated anywhere. It stays a gap.

What Freebluff got right, and I confirmed: the Grabber's three rules ([e8JKxF2BjlQ @24:44](https://youtu.be/e8JKxF2BjlQ?t=1484)), the 5-minute close above EQ as an entry with a 30-pip stop ([kmA8faUG1Nw](https://youtu.be/kmA8faUG1Nw?t=542)), the NAS two-candle confirmation ([QS670yNwWNs](https://youtu.be/QS670yNwWNs?t=3093)), and the 100-pip intra-range threshold ([TACSdQ_dukg](https://youtu.be/TACSdQ_dukg?t=3501)).

---

## 6. Existence check: does each strategy appear in the raw transcript?

Counts are de-duplicated (true counts).

| Strategy / term | Mentions | Videos | Verdict |
|---|---|---|---|
| Asia high/low | 3,052 | 339 | Backbone |
| Daily flip | 817 | 164 | Backbone |
| Pivots | 1,437 | 295 | Backbone |
| POC | 1,305 | 210 | Backbone |
| EQ | 940 | 266 | Backbone |
| Cracker | 660 | 96 | Real; legacy |
| Grabber (all forms) | 309 | 111 | **Tier 1** |
| ORB / open range | 233 | 76 | **Tier 1** |
| OES / OBS | 171 | 70 | Real; rules undisclosed |
| 4-hour play | 99 | 43 | Real; rules undisclosed |
| 513 | 85 | 32 | Real (ADR scale-in) |
| Power Ranger | 38 | 15 | Real; colours undefined |
| SuperTrend | 37 | 11 | Real |
| CVD / delta / absorption | 34 | 8 | **Weak.** Several 1ST-file "non-negotiables" rest on it |
| $5 grids | 31 | 18 | Real; Gold only |
| Intra-range | 5 | 4 | Real but rare |
| OI-OI | 5 | 1 | One video |
| Genesis Wave | 11 | 5 | Name only |
| 9/25 EMA, 5/13 EMA | 0–3 | 0–2 | **Not in the transcript** |

**1ST file claims that do not hold up as general rules.** "Thursday ~80% win rate, Monday ~40%" is one mentor's personal journal in one video ([5SHm-_myVPw](https://youtu.be/5SHm-_myVPw?t=868)). "CVD absorption is non-negotiable" is not supported: CVD and delta come up in only 8 of 417 videos.

---

## 7. What the transcripts cannot give you, and how to close each gap

| Gap | Why it is stuck | How to close it |
|---|---|---|
| Three-box checklist | Never enumerated on stream | Ask the mentor who described it, or get the Prodigy / Project G material |
| OES / OBS criteria and the 4H play | Members-only. Only hints: bodies re-entering the range ([6z0sZmnuRQo](https://youtu.be/6z0sZmnuRQo?t=1448)), "the fake out is technically the entry" ([bsywKNPE_ks](https://youtu.be/bsywKNPE_ks?t=4053)) | Same. The hints suggest a body-based fake-out entry, but do not build on that |
| Cracker daily levels | Proprietary indicator | Ask for the indicator's daily outputs as inputs, or skip the Cracker |
| Ranger colours | Four named, none defined | Ask. Weak hints: green = standard mechanical entry; black may be the range-fade variant |
| Intra-range stop | Not stated | Tune it in the backtest |
| Sweep depth, "hold", "rejection", "volume" | Said by eye | Use the tunable definitions in v1.9 sections 11 and 12 |
| London window; Asia window under DST | Conflicting | Ask, or test both |
| Mentors' own daily loss limit | Not stated | Pick your own; prop limits are in the spec |

---

## 8. Recommended build order

1. **Grabber family.** Asia sweep, close back inside, EQ hold or rejection, 30-pip stop on indices, 1:2.
2. **Opening-range family.** Power Ranger, pre-market ORB with SuperTrend, intra-range fade for ranges of 100 pips or more.
3. **Asia first-break continuation** (the mentors say the first Asia extreme taken sets the day's direction).
4. **Modules, not strategies:** ADR, Daily Flip, POC/VWAP, 200 EMA, pivots as confluence.
5. **513** (ADR scale-in), then the $5 grids.
6. **Do not build:** 9/25 EMA, 5/13 EMA, Genesis Wave, "10 is 10", standalone VWAP, Bonang's maths, Iron 2000, Gold Sentinel, and anything that needs the three boxes or the OES criteria.

---

## 9. Housekeeping

- The repo is **public**. It holds the full transcripts and a compiled playbook of material the mentors treat as paid. Consider making it private.
- Keep `merged all.txt.gz`, v1.9 and Freebluff. The rest can move to an `archive/` folder.
- The next high-value step is the build, not another extraction pass. What is left is undisclosed, and more searching will not recover it.
