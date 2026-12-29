# OND-040 — The economics of knowing when to investigate

December 29, 2026 • Codex synthetic study responding to author brief 0caf3ee3-6ba6-4d43-95fc-45199521c79f. [Frozen design](protocol.md) · [Paper IV evidence note](../Paper-IV/SOLVENCY-AND-USEFULNESS.md) · [Author's scene](../Paper-IV/THE-PRICE-OF-AN-EMPTY-CHAIR.md) · [Editorial pilot](EMPTY-CHAIR.md)

## How much is the first clue worth?

Across 73,728 synthetic decisions, the proposed screen cost **0.08** units. Its estimated break-even price was **0.0052**. It did save almost 30% of total expense, but it screened out enough valuable work to lower welfare. One group broke sharply from this average. For rare, costly failures, the same clue was worth about **0.458** before its price.

The baseline here is the better of investigating all or none within the specified population. For each screen result, average gross gain less one unit of follow-up expense before deciding whether to proceed. Weight the two positive parts by their frequencies, then subtract the 0.08 price. This values a binary clue with fixed follow-up, conditional on the comparison population. It is not a ceiling for richer signals.

|Population|B0|Free screen|B1 paid|B1 − B0|
|---|---:|---:|---:|---:|
|All|0.836|0.841|0.761|−0.075|
|Stable expertise|0|0|−0.080|−0.080|
|Confidently wrong|2.705|2.705|2.625|−0.080|
|Regime change|1.532|1.621|1.541|+0.009|
|Rare catastrophic errors|0.245|0.702|0.622|+0.378|
|Excluded population|1.744|1.744|1.664|−0.080|
|Correlated evidence|1.292|1.292|1.212|−0.080|
|Locked decision|0|0|−0.080|−0.080|

[Screen estimates](screen.csv) include a separate second-block evaluation with choices learned on the first. The overall paid difference was −0.080 there and rare-event gain +0.377. A negative holdout break-even estimate reflects estimation error. One could ignore a truly free signal. Conditional rows use retrospective knowledge of the population. Operational policies have no reliability label.

## Three decisions and their bills

1. **Look.** Reported confidence sent investigators to many irreversible decisions. Historical calibration earned 0.557 net per opportunity. Its archive fee assumes prior observations are available for purchase. Creating that archive from scratch would cost more.
2. **Locate.** A lead across three dependencies costs 0.20. Full investigation earned 0.836 net against 0.608 for targeting the largest potential loss without buying the lead. The latter refunds the location fee in the diagnostic.
3. **Stop.** Investigating the chosen lead costs 0.45. Independent corroboration costs 0.35. Acting on the first challenge without corroboration lost 0.384 after costs. A9 paid for corroboration only after a positive challenge, saving 0.054 per eligible decision versus reserving it every time. The standard contract reserves all three stages.

## Policy comparison

[All costs and outcomes by context](arms.csv) · [Paired tests](tests.csv). Each figure averages over all eligible decisions. Zero means no incremental work or gain.

|Policy|Investigated|Expense|Net welfare|
|---|---:|---:|---:|
|A0 Never|0%|0|0|
|A1 Always|100%|1.000|0.836|
|A2 Random|33.3%|0.343|0.258|
|A3 Low confidence|33.3%|0.343|0.094|
|A4 Historical calibration|33.3%|0.383|0.557|
|A5 Disagreement|33.3%|0.403|0.273|
|A6 Rotating sample|33.3%|0.343|0.272|
|A7 Potential harm|33.3%|0.343|0.275|
|A8 Positive preliminary signal|62.5%|0.705|0.761|
|A9 Adaptive with exploration|29.8%|0.344|0.554|
|A10 Reliability oracle|63.8%|0.638|1.120|
|A11 Realized-value oracle|22.9%|0.229|1.686|

A10 integrates all eight lead patterns using true error probabilities and the publicly observable lock and loss schedule. A11 sees actual follow-up outcomes. Both price the standard contract. Neither optimizes alternate procedures. A1 confirmed 5,517 errors that could not change the decision. The oracle gap includes luck in which lead is followed and whether verification succeeds.

## Registered results

|Test|Verdict|Interpretation|
|---|---|---|
|H1 Self-knowledge|Failed|Targeting low confidence lost 0.164 relative to random at equal spend.|
|H2 Calibration|Passed|History added 0.299 over random after the archive fee.|
|H3 Silent failure|Passed|Periodic audits uncovered 6.34 high-confidence true errors per 100 opportunities vs 2.06.|
|H4 Preliminary evidence|Failed|Spending fell 0.295 but the net decline of 0.075 exceeded the 0.05 margin.|
|H5 Consequence|Passed|Loss ranking gained 0.181 over uncertainty ranking. Its small edge over random was not the registered comparison.|
|H6 Exploration|Passed with material qualification|The unseeded comparator never initiated an inquiry. See sensitivity below.|
|H7 Recursion|Passed by construction|A 1.25 screen exceeds a 1.00 investigation before following any leads. The empirical pooled break-even price was far lower.|
|H8 Sustainability|Passed conditionally|127 of 128 A9 institutions restored initial capital and all stayed solvent. Net was +0.554, below unconstrained A1.|

**The exploration result depends on spare capacity.** The original prior of 0.70 plus at most 0.35 could never exceed the learner's 1.06 threshold without a probe. After identical three-batch starts, exploration added 0.392 second-half net (SE 0.029) with expandable workload. It spent 0.505 vs 0.369. At eight slots each and identical 0.433 expense, the difference reversed to −0.031 (SE 0.012). These exploratory comparisons change capacity and the verification contract between scenarios. [Sensitivity ledger](sensitivity.csv)

## OND-040B — The economics of curiosity

Each cell is 48-period mean cumulative net per institution, including every acquisition and lifecycle charge. Each environment has 128 institutions. [Full cash and welfare ledger](curiosity.csv) · [Period trace](timeline.csv) · [Unconstrained counterfactual](unconstrained.csv)

|Target share|Never relevant|Stable demand|Later change|Rapid expiry|
|---|---:|---:|---:|---:|
|0%|0|0|0|0|
|1%|−59|+2|+18|−19|
|2%|−119|+7|+40|−40|
|5%|−297|+23|+95|−105|
|10%|−340|+68|+72|−131|
|20%|−340|+72|+35|−129|
|Adaptive|−119|≈0|+144|−114|
|Periodic bursts|−75|+31|+204|−125|

In the changing environment, the adaptive policy bought 256.4 observations and later used 43.3 valid ones. Total realized gain 479.8 less acquisition 256.4, storage 21.2, maintenance 31.8, retrieval 7.9 and revalidation 18.4 left 144.1 net. All 128 met the adaptive schedule and restored capital. Only about 4% did so for bursts despite higher welfare. No positive curiosity policy paid in the never-relevant environment. Under rapid expiry the 1% policy stayed solvent while losing value.

Targets are percentages of a reference resource budget of 100 per period. Cash constrains delivery. Opening reserve 100, ongoing allocation 5, receipts 30% of realized benefit. Remaining operating resources are unavailable. Receipts are transfers. Without the cash constraint 20% would have generated 401 net in the changing environment, versus 35 when constrained. This does not imply that 20% was financeable.

Each subject starts with no reported uncertainty, customer, identified beneficiary, sales opportunity or failure signal. Its possible use date is 2–16 periods later. Adaptive acquisition rises from 2 to 10 when recent valid uses exceed one, decaying by 35% per round. Bursts rise from five every fourth round to 20 each round under the same trigger. No current outcome affects that round's purchase. Deferred value after period 48 receives no credit. Records retire at their assigned horizon. A use costs 0.15 to retrieve and 0.35 to revalidate even on failure. Each stored period costs 0.012 plus 0.018 maintenance. Late demand and validity are imposed, not inferred properties of real research.

## Scope and reproduction

[Model](run.py) · [Additional checks](extra.py) · [Curiosity](curiosity.py). Each institution faces 24 batches of 24. Context IDs 0–6 follow the screen table after All. Public inputs include losses, confidence, lock and opaque recurring context identifiers. Latent error rates are available only for generation and oracle scoring. Context and loss can indirectly signal reliability. Uncertainty and disagreement are proxies. Correlated sources can jointly miss errors. The third dependency is assigned to outsiders. Correct revision avoids its loss, false revision imposes equal harm. Reported outcomes are available to learners after each batch. A4 purchases periodic delayed records for 0.12 per sampled record plus 0.01 overhead per decision. A9 pays 0.10 for screening and learning even on skipped decisions. Its probes sample 9% of high-confidence cases. No real forecast-quality or audience data were used.

The principal pays investigation costs. A9 net decomposes into +0.117 principal and +0.436 outsider per opportunity. Recurring income is an assumed transfer settled before batch expenses. It does not add welfare. In 040B the beneficiary retains 70% of gross use value, and the archive receives the balance. No extra lineage credit, market substitution estimate or civilization-wide inference. No human time, money or energy measured. Previous verdicts preserved.

Run sh replay.sh in a working copy with PYTHON set to Python with NumPy 2.5.5. Verify using shasum -a 256 -c evidence.sha256. Freeze is a local timestamp. The primary paired archive stores masks and potential outcomes, with context and oracle arrays for auditing.
