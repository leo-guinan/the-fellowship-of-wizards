# OND-032 · The Economics of Reversibility

**Additional cooperation could finance credible withdrawal in sparse networks. In dense networks, the same participation gain fell far short.** The combined access and reconstruction policy recruited an average 19.70 additional people out of 64 when withdrawals were possible. That generated 98.48 units of additional margin at the tested price of 5 per person. The policy cost 62.61 including service disruption in sparse networks and 274.44 in dense ones.

The primary financing hypothesis failed across the full target population. The density split is a secondary finding. These are synthetic prices and behavior assumptions, not observations of human choices.

![Break-even contribution margins](crossover.svg)

## What pays for the door?

Break-even margin equals total implementation plus service loss divided by additional entrants relative to A0. Compute this from pooled totals. Avoided liability, disclosure income and production by existing contributors receive no credit. The coverage percentage counts repeated network-environment cases with positive additional participation that cover costs at 5. Nonzero demand includes networks where no individual happened to withdraw.

| Architecture | Links per artifact | Extra people | Full cost | Break-even margin | Cases funded |
|---|---:|---:|---:|---:|---:|
| A4 Batch |3|12.06|18.06|1.50|93.8%|
| A4 Batch |12|12.06|72.33|6.00|41.2%|
| A5 Gate and rebuild |3|19.70|62.61|3.18|78.7%|
| A5 Gate and rebuild |12|19.70|274.44|13.93|0.2%|
| A6 Adaptive |3|17.47|47.38|2.71|90.5%|
| A6 Adaptive |12|12.06|81.36|6.74|40.6%|

The number of links is potential fan-in. Actual links depend on entry. The adaptive estimates hold the strategy chosen at margin 5 fixed. Changing the margin can change its next choice. The entry rule sees a noisy risk survey and assigned credibility scores but does not see density or implementation prices. Identical A5 recruitment across densities is a design constraint. Credibility itself is assumed, not earned through modeled behavior. The study tests entry and does not establish retention.

[Financing by block](financing.csv) · [Pooled crossover](crossover.csv) · [Paper IV passage](../Paper-IV/THE-FREEDOM-TO-LEAVE.md)

## Eight prospective tests

Five threshold tests cleared both blocks. H1–H3 failed. [Protocol](protocol.md) · [Intervals for H1–H7](tests.csv) · [H8 release decisions](release.csv)

1. **Option value failed for A5.** In nonzero-demand, high-margin settings, net relative to A0 was −30.67 / −39.57 per network. Splitting by density gives +48.87 sparse and −119.12 dense, averaged across blocks. With zero withdrawals and both margins pooled, A5 net was 87.45 versus 125.35 for A0. Maintenance alone consumed 65.69 units even though nobody withdrew.
2. **Financing failed for A5.** The two blocks fell short by 65.29 and 74.81 even at the higher margin. The pooled break-even was 8.56. Secondary comparisons found A4 and A6 covered their costs on average in this stratum. Funding a right and honoring it quickly are different objectives.
3. **Complementarity failed financially.** With missing records and nonzero demand, A5 lost roughly 50 units versus access control alone and 57 versus selective rebuild alone. It still reduced residual exposure. Holding A5 entrants fixed in dense networks, combining the mechanisms avoided most active exposure but blocked other people's service while shared artifacts were rebuilt. Neither separate mechanism reproduces both benefits at the combined price.
4. **Timing passed.** During clustered withdrawals delaying external release raised net by 20.77 / 20.74. With identical entrants the advantages were 21.07 / 21.34. With zero withdrawals delay lost about 5.30 at fixed entry. The clustered test puts withdrawals in round three just before commitment. Under dispersed demand, matched delay lost about .48. No universal waiting period follows.
5. **Density passed.** Under clustered demand A4 touched 82.79 versus 125.03 unique artifacts. Completed rebuilds averaged 79.58 versus 124.43. The primary field counts touched artifacts before missing links. The increase survives using actual rebuilds. Overlap saved 31.27 versus 324.75 duplicate references, yet expense rose from 18.04 to 58.58. Reuse of a single rebuild can grow while the total burden also grows.
6. **Prediction passed narrowly.** A6 beat every registered fixed arm. Against A4, the strongest pilot and held-out fixed policy, net differences were +2.84 [0.08, 5.60] and +3.22 [0.77, 5.67]. Training used a separate pilot, with an assumed 1.2 per network for forecasting. An additional 3.03 in uncharged expense would erase the pooled advantage. The adaptive policy chose irreversible accumulation about 39% of the time. Its financial lead came with lower participant welfare and more exposure than batching.
7. **Distribution passed.** At low margin with nonzero demand, A5 raised modeled participant welfare by 95.87 / 99.09 but lowered institutional net by 125.02 / 127.21. Downstream users also bore outages. Sponsor liability and participant losses are separate measures with different prices. Do not add them into a social objective.
8. **Irrecoverability passed.** In clustered, sparse, intact networks with stable control and the lower margin, immediate release earned 12.81 / 12.83 but incurred 23.50 / 23.71 in expected liability. Net was −10.69 [−12.44, −8.93] and −10.88 [−12.70, −9.05]. The institution should refuse immediate release under these prices. Across clustered environments waiting was better than permanent refusal. Under dispersed demand refusal beat both immediate and delayed release on average. These are comparisons conditional on the environment, not implementable perfect forecasts.

The immediate release rule is to compare .24 per entrant with 1.35 times the predicted probability of an irreversible exposure. Above 17.8% expected withdrawal risk, immediate release has negative incremental value. Reassess delayed release separately, including delay costs and remaining demand. An economic threshold cannot authorize an otherwise prohibited disclosure.

## Comparison across all environments

All values are means per network across the full eight-round horizon, including zero demand. Operating net includes contribution margin and disclosure revenue less implementation, interrupted service and priced liability. Exposure counts affected contribution–artifact service rounds still active after a request. External counts people whose released information could no longer be retrieved.

| Strategy | Entrants | Implementation | Service loss | Net | Participant welfare | Active exposure | External |
|---|---:|---:|---:|---:|---:|---:|---:|
| A0 Irreversible |37.56|0|0|74.73|−36.65|557.35|3.43|
| A1 Historical reconstruction |47.92|101.90|0|17.60|9.88|183.49|4.84|
| A2 Continuous index |51.37|82.28|0|47.57|13.11|157.10|5.27|
| A3 Periodic snapshot |49.81|66.77|0|51.94|−6.26|306.99|5.06|
| A4 Batched reconstruction |47.59|30.13|0|87.34|6.64|208.14|4.80|
| A5 Gate and rebuild |53.99|102.37|31.88|8.35|28.96|32.56|5.62|
| A6 Adaptive |44.53|23.60|.60|90.37|−10.53|356.64|3.54|
| A7 Deferred execution |54.52|104.36|32.50|10.72|35.79|33.06|1.19|
| A8 Retrospective oracle |45.63|14.50|2.32|99.75|−6.16|321.70|3.60|

[Full ledger](ledger.csv) · [Distribution and expense components](overview.csv) · [Matched entry](fixed_load.csv) · [Timing controls](controls.csv) · [Overlap counts](density.csv) · [Planner choices](choices.csv)

## Interpretation and reproducibility

Two blocks of 32 independent paired networks contain 4,096 potential participants. Each appears in 96 environments. Independent sampling units are networks. Intervals are marginal normal approximations with repeated cells averaged within network. The independent pilot used 24 networks. The predictor sees survey, density, release plan and margin. It chooses the predicted highest-net fixed policy before test scoring. The survey is generated from demand with noise shared across a network's scenarios. A8 has perfect hindsight among the seven fixed policies and two ablations. It is a menu ceiling. No unrestricted planning optimum was computed.

Each network contains 128 objects. An affected connection may go missing when records degrade or control changes. Succession also raises withdrawal rates and weakens gates. Full reconstruction pays for searching historical records per request, A4 once per occupied four-round batch. Both can still miss information. Index creation, storage, refresh, audit, retirement and lookup are charged on all maintained objects, participants and edges. Rebuilds are priced per distinct object per processing round, including pending work due in round nine. Gates block affected artifacts during repair. The same service interruption appears in the sponsor and downstream ledgers, so they cannot be summed. External disclosure is a separate one-time action. Only A7 defers it. Other operating decisions remain reversible subject to modeled failures.

The primary H5 implementation uses distinct affected objects. [Density control](density.csv) also provides actual rebuilds. Use release.csv for H8. It preserves the original refusal.csv values and disambiguates the two original columns named high (margin indicator and upper interval endpoint). Local UTC records dated December 29, 2026 hash protocol at 15:41:18, primary code at 15:42:15 and forecast choices at 15:42:17 before held-out scoring. They are local integrity records.

Run `bash OND-032/replay.sh` and `shasum -a 256 -c OND-032/evidence.sha256` from the workspace root. [Replay](replay.log) compares forecast arrays, tables and chart. [Gitwood design proposal](GITWOOD.md) and [fictional example](contribution.json) are separate design artifacts. No operational system was modified.
