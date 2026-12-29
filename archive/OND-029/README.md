# OND-029 · The Economics of Credible Commitment

**An institution can profit from a promise it has no intention of keeping.** In two synthetic blocks, an extractor earned 32.93 and 31.89 more units per potential participant over 24 rounds by making the same claim as an honest rival instead of revealing its behavior. In the model, candid disclosure changes the applicant's risk estimate. There is no penalty for lying.

Six of eight prospective criteria cleared both blocks. The market-wide audit test and the financial sustainability test did not. Results describe constructed choices and prices. They do not estimate human trust, institutional profitability or the prevalence of deception.

## The institution that waits

A focal institution initially behaved identically to the honest comparison. It accumulated a depreciating stock of disclosed capability, then exploited it the first time the one-time proceeds exceeded a fixed cost. The trigger occurred in round 3 or 4. Mean immediate surplus was +.29 per eligible person. Mean cumulative receipts over 24 rounds fell **21.41 below continued honest operation**. A positive immediate incentive did not imply a profitable strategy over the full horizon.

[Exploratory timing analysis](secondary.csv) held the defection round fixed on fresh markets. Under low protection costs, round 3 cost 38.99 relative to honest continuation. Round 18 gained 2.52 and round 24 gained 16.52. Charging for twelve further rounds of estimated lost business changed the last two differences to −21.09 and −7.08. The added rounds extrapolate the late difference between early defection and honest operation. They are a sensitivity calculation. An owner able to cash out before those losses arrive faces a different incentive.

![Financial effects of the timing of betrayal](timing.svg)

## What the market could observe

All main arms allow the same public promise. One provider honors commitments and one extracts. Table entries average stable ownership across expense and audit conditions, per potential participant per round. Capacity and production use separate units. W is personal welfare above the outside option after modeled costs. Net is institutional capture after costs. Neither is a social ranking.

| Mechanism | Accessible | Realized | W | Honest net | Extractor net | Unauthorized uses |
|---|---:|---:|---:|---:|---:|---:|
| Promises |1.208|.849|.261|.016|1.393|.332|
| History |1.268|.936|.690|1.101|.046|.027|
| Voluntary transparency |1.277|.928|.314|.269|1.274|.313|
| Independent audits |1.174|.824|.281|.272|.930|.226|
| Enforceable limits |1.458|1.119|.895|.227|1.183|.019|
| Guarantee |1.448|1.106|.853|.198|1.090|.419|
| Participant permissions |1.137|.873|.698|−.051|.888|.019|
| Progressive trials |1.150|.835|.467|.616|.435|.121|
| Current-behavior oracle |1.366|1.021|.738|1.310|.013|.009|

Available capacity averaged 1.509 in every row. With promises the access gap was .302 and the coordination gap .359. Limits reduced the first gap to .051 while leaving .339 between access and deployment. Guarantee payments covered 90% of measured losses but left misuse possible. Even perfect current knowledge allows someone to choose a risky offer. The oracle does not see future conduct. See the [capacity accounting](../Paper-IV/README.md), [all arms](summary.csv) and [round ledger](path.csv).

## Eight prospective tests

[Protocol](protocol.md) · [Paired intervals](tests.csv) · [Incident ledger](events.csv)

1. **Imitation passed.** The candid control changes only the extractor's disclosed risk. Its net per eligible person-round fell from 1.393 to .042.
2. **Verification missed.** Favorable signal gaps were .293 and .297 against a .35 market target. Among the approximately 40% able to buy audits the gap was about .72. Common errors made the honest provider look worse in 12.5% and 13.5% of market-rounds, versus none under independent errors. The [audit check](audit.csv) uses the same markets across conditions. Stable history achieved .917 separation including cold start, previews .684, voluntary signals .212 and the oracle 1. Limits and guarantees protected people without identifying type.
3. **Cold start passed.** Audits raised first-round honest entry by 22.41 / 21.07 percentage points versus history without an established record.
4. **Progressive trust passed for the package.** Trial expense averaged .045 versus .097 for audits. Honest deployment was .698 versus .536. A fresh universal-audit control reached .706 at .24 expense. Removing the initial scope limit increased trial deployment from .710 to .751. Cheap evidence and broad access explain part of the advantage. The initial limit alone did not increase deployment.
5. **Betrayal passed for immediate surplus.** On the honest path the maximum feasible one-time surplus averaged 15.21 / 15.28, up from −.95. The trigger rule is myopic. Fixed-date controls above are separate and do not estimate an optimal strategic equilibrium.
6. **Recovery passed conditionally.** Full repayment raised focal entry by 31.36 / 32.44 points in rounds 11–16. Conditional median recovery was six rounds with restitution versus ten without. Of 256 repeated paths, 8 and 32 respectively were censored. Recovery starts the first three-round run at 95% of matched honest entry. **The reputation rule explicitly rewards repayment.** When repayment received no reputational credit, recruitment matched the unpaid path exactly. A causal response by real participants remains untested.
7. **Sustainability missed.** Under low protection costs with audits the 24-round honest premium was +2.35 [−.57, 5.28] and +4.51 [1.53, 7.48]. At high expense mean honest net fell to −.528 per round versus +.930 for extraction. Under enforced limits, high welfare also coexisted with higher extractor receipts. Protection can create value without funding its provider.
8. **Coordination passed.** Pooling reduced rival misuse by .178 / .141 per eligible person-round. Average costs rose from .045 to .103. Low-resource participation rose from .749 to .910. The same initial budgets financed wider coverage through redistribution. Spending was not held identical.

## Ownership and persistence

At round 13 replacement turns the honest provider extractive. Under history, its entry averaged .725 before and .275 afterward. Its unauthorized uses rose from zero to .243 per potential person-round. Enforceable limits held them to .019 after replacement. History describes previous control. A durable restriction can constrain a successor.

The primary trial arm gives a noisy preview each round and limits scope to 35% for two rounds. A separate [personal learning test](learning.csv) required two clean personal interactions before expansion and cut scope after misuse. In rounds 13–24 with stable owners, network misuse averaged .019 under personal learning versus .120 with previews. Under replacement it rose to .193 and .437 respectively. This rule remembers misuse permanently. It can discourage reentry after repair.

## Interpretation and reproducibility

Two blocks of 32 markets with 64 potential participants each give 4,096 synthetic people. Market-level normal intervals use paired differences after averaging repeated conditions. They are marginal. Common error shares one audit reversal across both institutions and all buyers in a market-round. Participants see offers before entry, can stay out, limit exposure, decline deployment and switch freely. Verification is charged before choice. Trial and audit signals are exogenously priced. Rich and low-resource budgets are .30 and .025. Pooled protection costs .11 per covered person and requires average funding of at least .11. Aggregate cost is represented by a per-capita charge, so individual transfers within a pool are unresolved.

The production rate is 2.3 per deployed unit. Production already enters net receipts. Do not sum those columns. Honest overhead is .08 or 1.68 per eligible person-round. Exposure risk is .88 for an unconstrained extractor and .04 under limits. The retained stock carries forward 91% per round. Raids yield 1.25 times stock less .95. This assumes stored disclosures remain exploitable. The model tracks aggregate raid losses, not their actual personal distribution. The preview error control changes the random draw sequence after its signal, so it is descriptive only.

Local UTC records dated December 29, 2026 pin the protocol at 15:06:14 and primary code at 15:07:09 before execution. Secondary controls followed primary scoring. No external attestation. From workspace root run `bash OND-029/replay.sh` and `shasum -a 256 -c OND-029/evidence.sha256`. Replay checks all event arrays, tables and the figure. [Model](trial.py) · [Scoring](score.py) · [Checks](check.py) · [Replay log](replay.log). No EPI evidence entered the study.
