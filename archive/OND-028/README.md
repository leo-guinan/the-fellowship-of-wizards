# OND-028 · The Economics of Trust

**Could a protected institution recruit people its rival never saw?** Yes, in these synthetic markets. Under accurate initial perceptions, 79.5% of highly capable people with high privacy stakes stayed outside for all 36 rounds when both institutions were extractive. In the paired market, 76.8% of the entire subgroup had stayed outside that comparison market yet disclosed and accepted work at the protected institution. With changing outside options and private learning, the corresponding figures were 29.7% and 29.7%.

These are pooled person counts within matched environments. The main tests instead weight markets equally. The effect depends heavily on how often people reconsider staying outside. The model gives capable participants stronger economic reasons to conceal themselves by design. No human recruitment or measured real-world profitability is implied.

[Prospective protocol](protocol.md) · [Primary intervals](tests.csv) · [Matched population audit](reach.csv) · [Sensitivity intervals](dynamic/tests.csv)

## Who enters the denominator?

Two primary blocks each contain 32 markets of 128 potential participants, 8,192 people in total. Each faces the same 16 combinations of switching cost, judgment error, protective expense and need for evidence across policies. Repeated scenarios do not increase the independent sample size. In rounds 1–6 both institutions extract. From round 7 the focal institution either continues (XX), protects (PX), makes a promise (MX), or protects and then violates the commitment in round 15 (BX). X and P are single-provider controls. Each comparison reuses people and shocks.

Participants can stay outside before any institution observes them, apply without sensitive disclosure, disclose, reject an offer, leave, or switch. A rejected offer still exposes an applicant. Application occurs before the offer surprise. Exit counts active-to-inactive transitions. Switching counts accepted changes from the last provider, including after a gap. Applications and active work are separate. Capability is latent to the evaluator's simulated institutions until disclosure. The selection test assumes perfect capability measurement for those who disclose. Outside options and exposure risk are private. There is no mandatory registry.

| Competing regime | Never applied over 36 rounds | Applied per round | Accepted per round | Welfare above outside work | Network production | Focal net | Rival net |
|---|---:|---:|---:|---:|---:|---:|---:|
| XX |46.5%|53.5%|52.6%|.120|1.797|.854|.897|
| PX |11.9%|88.1%|86.1%|.634|3.187|1.260|.631|
| MX |31.1%|68.9%|67.7%|.037|2.420|1.642|.761|
| BX |11.9%|79.9%|78.2%|.534|2.867|.968|.690|

Round means cover rounds 7–36, including outsiders, equally weighting all primary environments. Production excludes outside work. Welfare subtracts the participant's outside alternative, entry, disclosure, switching and misuse costs. Institutional net includes output, extraction receipts and institutional costs. Extraction recovers 62% of participant loss. Do not add these measures. [Round ledger](path.csv) · [Unique participation](selection.csv)

## Eight tests

Block estimates below use paired market-level contrasts with marginal normal 95% intervals. Seven criteria cleared both blocks, including a constructed aggregation control. H3 failed.

1. **Participation.** Protection increased the share newly entering either institution after launch by 34.44 / 34.91 percentage points relative to XX. The denominator includes everyone originally eligible. In the static baseline the control has zero first-time arrivals after launch because its conditions never change. This amplifies the contrast.
2. **Hidden talent.** In accurate markets, the recruitment lift for highly capable people with high privacy stakes exceeded that for other highly capable people by 23.11 / 25.38 points. Both traits use thresholds above .70 on independent uniform draws. This measures selection into opportunities. It does not demonstrate subsequent development.
3. **Selection failed.** The true high-capability share minus the share among unique XX disclosers was +1.18 / −1.82 points. Neither block demonstrated the required undercount. Across accurate markets, high capability averaged 29.75% in the population, 24.32% among applicants and 30.07% among disclosers. Selection into disclosure offset selection into application. An institution can miss many people and still estimate the prevalence of talent reasonably well.
4. **Commitment.** Focal acceptance under protection exceeded promises by 22.56 / 22.11 points overall. With mistaken beliefs the gap shrank to 1.3 points. Promises then produced mean participant welfare of −.102 versus +.546 under protection. Across all cells MX gave the focal institution higher average net receipts than PX.
5. **Reputation.** A public breach reduced next-round focal applications by 73.66 / 73.73 points under accurate beliefs and low friction. Median recovery among observed recoveries was 15 rounds after breach. Recovery starts the first three-round run at or above 95% of paired PX entry. Four of 256 repeated market-environment paths did not qualify by round 36. There are 64 distinct markets here. The imposed excess perceived risk decays by a factor of .82 per round. This is a scenario-specific recovery time, not an estimated human forgetting rate.
6. **Accumulation.** In a separate two-fragment experiment, neither contextual indicator alone predicts vulnerability. Together they identify it exactly. Expected targeting returns are negative without linkage. Linking caused mean participant losses of .325 / .324. Blocking linkage prevented them. A policy trained on independent pilot frequencies reproduced this result. The dependence is constructed and does not estimate how often real records have this property. [Pilot check](link_check.csv)
7. **Competition.** The incremental protection premium in focal acceptance under competition versus monopoly was 14.91 / 14.36 points larger with low switching costs than high. Switching costs persist across inactive gaps. They do not apply to first-time entrants. Protection changes both market entry and migration.
8. **Sustainability.** With low costs, accurate beliefs and low friction, protection improved cumulative focal net by 54.00 / 52.69 units per eligible person over 30 post-launch rounds versus continuing extraction. The pooled cumulative advantage first turned positive in round 8. In five of sixteen environments protection never overtook unchanged extraction and trailed the live rival at round 36. [Cumulative economics](economics.csv)

![Application rates after policy change and breach](entry.svg)

## Boundary cases and sensitivity

Overhead costs 3.5 at launch and .09 or 1.37 each protected round per eligible person. In the expensive, high-friction, mistaken-belief setting without a sensitive requirement, protected cumulative net was 2.27 versus 32.79 for the rival and 30.88 for continuing extraction. A matching advantage does not ensure financial sustainability. When sensitive evidence was genuinely useful, withholding reduced generic offer value by .76 and output by 1.25. XX application fell from 59.5% to 47.5%. PX application fell from 88.9% to 87.4%. These are imposed technology differences.

The [exploratory extension](sensitivity.md) used 8,192 fresh participants with changing outside options and private learning jointly. New participation gains fell to 9.83 / 9.33 points. The disproportionate recruitment effect remained 21.53 / 17.72 points. H3 again failed. These two changes were bundled so their individual contributions remain unresolved. The primary model uses stable perceptions except for public news. Promises can retain customers despite repeated violations in that model. The simulation excludes institutional price responses, capacity constraints, coordination between institutions and endogenous enforcement investment.

## Evidence and editorial status

[Model](trial.py) · [Analysis](analyze.py) · [Checks](check.py) · [Recovery ledger](recovery.csv) · [Replay log](replay.log)

Local UTC receipts on December 29, 2026 record the protocol at 14:46:50 and model and analysis hashes at 14:47:44 before execution. The extension was separately recorded after primary analysis. These are local records without external attestation. From the workspace root run `bash OND-028/replay.sh` and `shasum -a 256 -c OND-028/evidence.sha256`. Replay compares primary and sensitivity event arrays, tables and figure. Raw arrays stay local.

This study is a candidate for *The Fellowship of Wizards*. The [proposed Paper III cutoff](../Paper-III/SCOPE-027.md) and [author's closing](../Paper-III/CLOSING-027.md) are separate private drafts. The cutoff pins reports and manifest files for audit. It does not certify their claims or approve publication.
