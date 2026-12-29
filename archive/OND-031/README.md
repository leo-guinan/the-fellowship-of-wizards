# OND-031 · The Economics of Revocation

**A participant could withdraw a contribution while preserving much of the value created with others.** In these synthetic networks, dependency-tracked rebuilding lost 5.6% of legitimate value. Whole-object deletion lost 37.2%. Both prevented 76.3% of affected future uses. Downstream refusal and delay limited both policies. A controlled access gate prevented 99.5% of uses while leaving the underlying information in place.

The experiment concerns withdrawal of future commercial permission. Preserving an archive is explicitly allowed in this scenario. The distinction would change if a participant also required erasure, or if the archive itself caused harm.

[Paper IV passage](../Paper-IV/PROMISES-OF-THE-DEAD.md) · [Prospective protocol](protocol.md) · [Primary intervals](tests.csv) · [Corrected bargaining analysis](review.csv)

## What survives withdrawal?

Each of 64 independently drawn networks contains 64 contributors, 32 group statistics, 32 fitted regression models, 32 derived decision rules, 32 four-person creative works and 32 recommendations. Either 64 or 384 downstream copies can include copies of copies. A creative work is represented by four identifiable components. No aesthetic quality or authorship judgment is modeled. One or sixteen people withdraw. Downstream cooperation probabilities are .42 and .94. Each network sees every condition and policy.

| Policy | Original use stopped | Affected objects retaining information | Legitimate value lost | Downstream uses stopped or licensed | Rebuild expense |
|---|---:|---:|---:|---:|---:|
| A0 Permanent permission |0%|100%|0%|0%|0|
| A1 Complete deletion where honored |76.3%|15.7%|37.2%|51.0%|0|
| A2 Broad prohibition on future use |76.3%|100%|37.2%|51.0%|0|
| A3 Purpose-specific withdrawal |76.3%|100%|18.4%|51.0%|0|
| A4 Dependency-tracked rebuilding |76.3%|15.7%|5.6%|51.0%|32.88|
| A5 Expiring permissions |89.8%|100%|21.1%|78.7%|0|
| A6 Participant-controlled access |99.5%|100%|22.4%|98.8%|0|
| A7 Negotiated retention |37.4%|100%|20.3%|72.1%|0|

The first column counts actual cessation even when someone later agrees to retention. Under A7, 88.3% of affected uses were stopped or newly authorized. Reporting that as 88.3% withdrawal would misstate the result. Downstream figures pool affected use opportunities, while the other percentages average network scenarios equally. Remaining information measures retained lineage. It does not estimate whether someone can infer a fact from other records.

A1 removes whole affected objects at complying sites. A2 bars new consultations, including historical access, without erasing records. A3 keeps archival consultation available but suspends affected commercial objects. A4 rebuilds them from remaining contributions. Original-record deletion alone is a separate diagnostic. The 15.7% residual under A1 and A4 reflects noncompliant downstream copies. A6 assumes remote authorization checks can block 96% of otherwise refusing sites. Offline copies can evade those checks.

## The cost of knowing where a contribution went

![Search passes and expense](search.svg)

Every direct edge and every transitive contributor-to-object association carries creation .006, storage .0007 per period for twelve periods, refresh .0015 for six cycles, audit .003 and retirement .001. Lookup adds .018 per request and indexed hit. Updates cost .009 per affected contributor association at a complying site. Notices, action and recomputation are separate charges. All index entries count, including those of people who never withdraw. The units are assumed resource prices, not elapsed compute or currency.

| Downstream objects | Requests | Index upkeep alone | Full indexed cost | Separate scans | One batch scan |
|---|---:|---:|---:|---:|---:|
|64|1|69.59|78.66|52.68|52.68|
|64|16|69.59|145.87|787.99|102.26|
|384|1|141.40|158.51|105.57|105.57|
|384|16|141.40|284.43|1,586.58|193.19|

With sixteen requests the primary comparator searches once per request while consolidating rebuilds. The secondary comparator scans once for the whole batch. Two search passes cost 147.97 and 286.09, giving the index only a small advantage. Further price changes could reverse it. The batch calculation holds response delay fixed. Waiting to collect a batch could allow additional unwanted uses. Scanning assumes underlying provenance can be recovered on demand from existing inputs; if records are missing, a complete scan may be infeasible.

[Full cost ledger](ledger.csv) · [Budget components](budget.csv) · [All batch sizes](search.csv) · [Artifact categories](assets.csv)

## Eight prospective questions

Paired normal intervals use 32 independent networks per block, averaging repeated cells first. The directional thresholds cleared in both blocks after correcting the bargaining measure. H3 is conditional on the search comparator. The results test constructed mechanisms. They do not establish universal prices or human behavior.

1. **Persistence.** After deleting original records alone, 63.0% / 65.8% of affected derived objects would have different outputs if rebuilt. Root deletion stopped only 4.2% of all affected uses. Provenance overstates output changes for threshold decisions. Across repeated scenarios only 1,416 of 8,536 affected rules changed.
2. **Granularity.** Restricting commercial use while preserving archive consultation saved 18.6 / 19.0 percentage points of legitimate value versus deletion, at identical unauthorized use. Archive consultation is worth four modeled service units per object weight. Future value counts six uses multiplied by the retained share of contributors.
3. **Dependencies.** Frequent requests favored indexing over separate scans. Batching reversed that verdict. Dropping 8% of index associations reduced average protection from 76.3% to 72.2% and increased retained information from 15.7% to 20.2%. Full index maintenance remains charged in that imperfect-record control.
4. **Accumulation.** Increasing downstream objects from 64 to 384 raised indexed expense per frequent request from 9.12 to 17.78. At one request the corresponding costs were 78.66 and 158.51.
5. **Expiration.** With poor compliance, expiring permissions improved prevention by 21.5 / 21.2 points over the broad ban. An assumed 83% of otherwise refusing sites honor expiry. Renewal failures interrupt some legitimate service. Lease infrastructure averaged 86.02 units across network sizes, compared with 150.53 for participant controls.
6. **Participation.** A6 raised simulated initial cooperation from 37.5% to 87.0% under forecasts trained on separate networks. With mistaken beliefs the comparison narrowed to 56.8% versus 82.1%. The decision rule explicitly rewards credible future withdrawal. Historical graphs stay fixed in this test. It does not estimate the value of a changed contributor population.
7. **Irreversibility.** Removing sixteen contributions changed 12.9% / 19.3% of earlier recommendations in retrospective reconstruction. The historical decisions were treated as already executed. This identifies counterfactual disagreement. It does not establish that every difference harmed someone or that remediation is impossible.
8. **Compensation.** The initial scorer counted agreements as mutual gains. Its transfer formula let some accepted contracts leave the institution worse off after the .12 fee. The preserved H8 rows in tests.csv are acceptance only. The corrected test charges both sides explicitly. Mutual gains covered 44.3% [35.1%, 53.6%] and 58.1% [48.8%, 67.4%] of offers under equal network-condition weighting, above the 10% bar. Pooling 1,088 offer instances without duplicating fanout or compliance conditions, 686 were accepted and 584 benefited both parties. The remaining 102 failed the mutual test. Net issuer gain across all attempts was 176.20 and consenting participant gain 389.08. These are standalone licensing payoffs. Shared outputs still require authorization from every affected person. [Contract accounting](contracts.csv)

## Stakeholder consequences

| Policy | Participant impact | Originating institution | Downstream value | Total withdrawal expense |
|---|---:|---:|---:|---:|
| A0 |−282.90|2,531.49|1,442.34|0|
| A1 |−77.42|946.92|1,059.72|600.33|
| A2 |−77.42|946.92|1,059.72|600.33|
| A3 |−77.42|1,428.82|1,269.90|600.33|
| A4 |−77.42|2,217.62|1,385.51|166.87|
| A5 |−33.53|1,328.28|1,168.71|687.08|
| A6 |−1.92|1,271.54|1,105.31|751.71|
| A7 |−46.86|1,406.14|1,230.77|596.44|

Per-network scenario means using separate searches where applicable. Participant impact includes exposure harm plus consenting contract gains. Harm prices unauthorized use by mean stakes of requesting contributors, including those in mixed-consent objects. Originating institutions pay all withdrawal costs, including downstream processing, and retain local service value and licensing receipts after payments. Downstream value is legitimate service retained. Custodians do not earn credit for prohibited use. No shared operating overhead or human time estimate is implied. Zero means no modeled incremental charge. [Architecture metrics including batched costs](architecture.csv)

## Reproduction and limits

Local UTC receipts on December 29, 2026 record protocol hashing at 15:32:07 and primary code at 15:33:20 before scoring. The audit preserves the original scorer and reports corrected H8 separately. No external timestamp authority. From workspace root run `bash OND-031/replay.sh` and `shasum -a 256 -c OND-031/evidence.sha256`.

[Model](model.py) · [Audit](audit.py) · [Reconstruction check](validate.py) · [Replay](replay.log). All 128 ideal selective outputs matched independent full rebuilds, including regression refits using augmented least squares. Partial compliance is a modeled availability mask over ideal outputs. This validates the simulation's reference calculations, not a deployed erasure system. No human, legal or real-world deletion guarantee follows.
