# OND-037 — The economics of possible futures

December 29, 2026 • synthetic study by Codex from author brief 1e08266e-7594-456d-ac56-0b3d98a27051. [Paper IV draft](../Paper-IV/THE-FUTURE-THAT-NEVER-HAPPENED.md) • [Commission pilot](COMMISSION.md) • [Protocol](protocol.md)

**The most valuable second account was the one that could see what the first missed.** An exploratory decomposition gave 1.47 units of gross improvement for a single story, 1.71 with another estimate sharing its blind spot, 2.28 by restoring missing risk information alone and 2.53 with both changes. The model assigns the second source access to the missing information. It cannot tell us whether artists will find it.

## Decision frontier

Mean per project across 16,384 paired twelve-period futures. Each row faces the identical path. Gain is realized payoff above unaided choice, before representation expense. Retention divides mean gain by A9 mean gain. It can exceed 100% for the oracle.

|Representation|Gain|Cost|Net|Retention|
|---|---:|---:|---:|---:|
|A0 Unaided|0|0|0|0%|
|A1 Description|0.90|0.33|0.57|28%|
|A2 Forecast|2.45|1.00|1.45|78%|
|A3 Story|1.47|0.65|0.82|47%|
|A4 Two accounts|2.53|1.30|1.23|81%|
|A5 Passive simulation|1.83|1.80|0.03|58%|
|A6 Interactive simulation|2.74|2.18|0.56|87%|
|A7 Prototype|3.04|3.70|−0.66|97%|
|A8 Progressive|2.78|2.42|0.36|88%|
|A9 Complete simulation|3.14|4.40|−1.26|100%|
|A10 Free perfect information|3.35|0|3.35|106%|

A2 had the highest mean net among implementable arms. A4 was the cheapest tested arm above 80% on a pooled point estimate. That exploratory result is close to the cutoff. The registered test was A3. Only 25.6% of individual projects had positive A3 net, despite a positive average. An unchanged decision still incurs the expense.

## Futures avoided

Paired accounting per project compares each new action with the original choice on the same realized path. For a new cancellation count avoided baseline loss **or** forfeited baseline gain. For every other transition count the change in payoff. Deduct all exploration expense once. Gross released capital and regret against the best available alternative are diagnostics, excluded from the sum.

|A3 component|All|High build cost|
|---|---:|---:|
|Canceled implementation spending, memorandum only|2.172|3.164|
|Loss prevented|0.489|0.689|
|Benefit forfeited|−0.218|−0.185|
|Other decision changes|1.200|0.792|
|Exploration|−0.650|−0.650|
|Net|0.820|0.645|

Of 1,676 new cancellations, 1,056 avoided a loss and 620 surrendered a gain. Even a loss avoided may have had a better redesign. The best alternative forgone across new cancellations averaged 0.355 per eligible project. Across all projects, restarting previously abandoned proposals contributed 0.614 and switches between implementation and redesign contributed 0.585. The city moving matters as much as the city disappearing.

## Registered screens

[Paired estimates and uncertainty](tests.csv) • [full factorial marginal summaries](summary.csv) • [audit and sensitivity output](audit.txt)

|Test|Result|Interpretation|
|---|---|---|
|H1 Compression|Failed|A3 cost 15% of A9 but missed the 80% retention target.|
|H2 Fidelity|Passed|The A9 advantage rose from 0.87 to 2.48 under omission.|
|H3 Agency|Passed|Targeted probes added 0.91 gross. Disabling them reproduced passive choices exactly.|
|H4 Plurality|Passed|Under omission A4 reduced average downside by 0.20 across all cases. It also costs twice as much as A3.|
|H5 Prevention|Failed|At high build cost cancellations alone fell 0.147 short after expenses.|
|H6 Escalation|Passed|A8 exceeded A9 net by 1.61. It escalated 56.2% and reached full simulation for 12.5%. A2 beat both.|
|H7 Manipulation|Passed|Optimistic distortion raised confidence by 0.143 and reduced gross payoff by 4.25 in salient cases.|
|H8 Transfer|Passed conditionally|Reusing risk evidence added 0.773 on a new project sharing the hazard. Independent hazards reversed this to −0.564.|

## What the simulation assumes

Each market contains all 128 combinations once with fresh draws. Annual return has a shared normal mean centered on 2.3 and independent shocks of SD 0.5 or 1.5. A 35% hazard imposes a nonrecoverable loss of 12 or 36. Implementation costs 12 or 24. Modification sacrifices 10% of returns and costs four extra to avert 85% of hazard loss. Delay loses three periods, costs 90% of build plus one and leaves 45% of hazard loss. Abandonment yields zero. No discounting. Complete simulation estimates the underlying rate and hazard with small error. Only the oracle sees realized shocks.

Each decision maker maximizes estimated payoff. Noise multipliers and attention prices vary by case. [Code](study.py) fixes the error and cost schedule for each medium. Hidden dependencies replace the hazard signal with the prior in affected arms. A6 can inspect them when the top two actions are within five units. A8 uses the observable missing-data flag and margin. A4 combines independent noisy views, with no requirement that they disagree. Optimistic spin adds 0.8 to the rate and suppresses hazard evidence in salient cases. Confidence is a saturating function of the estimated lead, not self-report. A7 is a higher precision signal with trial expense. No artistic mechanism is inferred from these labels. Matched factual and narrative controls agree exactly. H8 charges 0.05 for reuse after the first experience is sunk.

**Limitation of timing.** No nonoracle arm chose delay under constant predicted annual returns. The oracle did so in 0.44% of cases. In an exploratory alternative, a survey costing 0.5 reveals the hazard and permits walking away before spending. Settlement also assumes perfect knowledge of remaining returns at that point, an optimistic extra assumption. Delay then occurred in 10.3% of unaided choices and 7.3% with A3. A3 net remained positive at 0.73. This changes the contract and information together.

## Accounting boundary and replay

Individual outcomes are modeled per project. Institution production and attention costs are charged even for failures. Actual cash, labor, energy and solvency remain unknown. Lineage credit is limited to H8's separate reuse contrast. Market substitution, spillovers, private capture and civilization-wide scaling are unmeasured. The feasible menu stays fixed. No entertainment credit or extrapolation to dollars. Uncertainty describes simulation draws only.

Run ../.local/vqc/.venv/bin/python audit.py from this directory with NumPy 2.5.5 and redirect stdout to audit.txt in a working copy. Verify with shasum -a 256 -c evidence.sha256. The local freeze timestamps the design, without external attestation. [Paired archive](paired.npz) stores truth, paths, factorial flags in protocol order and arm matrices in the names order in study.py. Actions 0–3 mean abandon, implement, modify, postpone. The audit checks payoffs, expenses and decomposition for every row. The original OND-036 evidence remains unchanged.
