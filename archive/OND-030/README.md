# OND-030 · The Economics of Succession

**Knowledge, reputation, permission and obligations can survive a transition independently.** In these synthetic markets a legitimate successor could reuse operational knowledge after relinquishing incompatible permissions. A hostile successor could still misuse old access after losing the founder's reputation. Changing an institution's objectives without changing its owner produced the same harm as a hostile takeover when the underlying behavior matched.

The practical implication for Paper IV is to review what has changed in the proposed use, who can exercise authority, and which constraints remain enforceable. An ownership registry captures only one of those changes.

## Who pays for the future?

The seller can extract a private gain before sale. The buyer may recognize none, half or all of the expected *uncovered* damage in the bid. A seller subject to deferred liability owes 60% of realized damage to the buyer. The buyer anticipates this payment when pricing the sale.

![Exposure and acquisition pricing](pricing.svg)

| Expected uncovered loss priced | Seller liability | Exploit | Sale price | Seller net | Buyer net | Institution continuation |
|---|---:|---:|---:|---:|---:|---:|
| None | 0% | 100% |13.65|15.54|.22|13.86|
| None | 60% |78.7%|13.65|14.27|1.76|14.41|
| Half | 0% |89.5%|12.67|14.45|1.45|14.12|
| Half | 60% |56.4%|13.43|13.99|2.21|15.01|
| Full | 0% |35.7%|13.13|13.84|2.42|15.55|
| Full | 60% |35.7%|13.44|13.84|2.42|15.55|

The mean price is conditional on resulting behavior. The model starts from 85% of expected clean continuation. With buyer recognition q, liability share d, and expected damage L, a seller internalizes [q(1−d) + d]L. At q = 1 the seller faces L regardless of d. The continuing owner also faces L. The identical exploitation rate is therefore an accounting implication under risk neutrality and common expectations. Full pricing does not eliminate exploitation when private gains exceed expected damage. Private gains are always positive here, explaining the 100% endpoint without exposure.

A separate pilot estimates expectations by exposure class. The scenario assumes observable conduct for pricing, no bid refusal, unlimited repayment capacity, no discounting delays and no buyer competition. Institutional continuation excludes the seller's private gain. Seller plus buyer equals continuation plus that gain. This [seller experiment](pricing.csv) isolates purchase incentives and does not estimate participant harm from the seller's action. Participant outcomes below come from a separate operating panel.

## Nine policies under hostile succession

W is participant welfare relative to outside work. Harm is misuse loss per eligible person, including nonparticipants with retained permissions. Deployed is capability in productive use. Institution is mean net operating value per eligible person-round. Seller and buyer are cumulative transaction balances per eligible person across twelve successor rounds. They partition the institution's total in this panel. Do not sum them with operating value. Operating conduct before departure is held fixed here.

| Policy | W | Harm | Deployed | Institution | Seller | Buyer |
|---|---:|---:|---:|---:|---:|---:|
| A0 Inherit |−.295|.878|.601|2.024|20.77|3.51|
| A1 Reset |.152|.239|.239|.703|7.27|1.17|
| A2 Notify |−.338|.876|.493|1.793|18.32|3.20|
| A3 Renew |.077|.436|.454|1.311|13.46|2.27|
| A4 Bind purpose |−.128|.692|.569|1.791|18.59|2.91|
| A5 Enforce obligations |.778|.005|1.137|2.289|23.67|3.79|
| A6 Retain seller exposure |−.295|.878|.601|2.024|20.83|3.45|
| A7 Migrate and revoke |.372|.215|.557|1.328|12.87|3.06|
| A8 Know successor conduct |.188|.277|.356|.990|10.22|1.66|

Notification changes perceived risk, yet leaves old grants live. Purpose restriction stops incompatible inherited access but participants can make new grants to an exploitative successor. A5 assumes independent enforcement continues to function after control changes. A6 transfers money between owners without changing successor conduct. A8 identifies current intent and rejects risky legacy access at transition. It permits new risky decisions and is not an optimal welfare bound.

[All stakeholder accounts](accounts.csv) · [Round trajectories](operations.csv) · [Renewal cost thresholds](renewal.csv)

## Eight primary questions

All eight directional comparisons cleared both blocks' preregistered thresholds. Several mechanisms directly encode the expected direction. The controls below distinguish structural assumptions from behavioral conclusions. [Protocol](protocol.md) · [Paired intervals](tests.csv)

1. **Inherited trust.** Against reset, inheritance raised first-three-round operating receipts by 2.08 / 2.11 and misuse incidence by .470 / .454. This bundles records, reputation and permission. With only standing changed on fresh markets, inherited goodwill lifted early active participation from 48.6% to 65.4% while misuse remained near 62%. Resetting reputation alone did little to revoke access. A legitimate successor to a compromised institution experienced the reverse, with early activity of 17.9% under inherited distrust versus 31.1% with neutral standing.
2. **Succession horizon.** An unadjusted exit price increased exploitation by 63.9 / 64.8 percentage points relative to continued ownership. Full expected-loss pricing closed that difference.
3. **Continuity.** Under compatible retirement A5 realized 1.155 units versus A0's 1.150 without renewal. Both had zero misuse because benign incentives never crossed the attempt threshold. Independent enforcement cost .11 per person-round. The benign comparison establishes continuity, with little evidence about enforcement efficacy on its own.
4. **Consent renewal.** After the extra administrative charge, participant benefit under hostile succession averaged +.350 per eligible person-round. The implied one-time ceiling was 4.99 per legacy record versus the imposed .30 fee. Compatible retirement yielded −.073, unexpected death −.071, ordinary management replacement −.074 and a legitimate repair +.018. A negative ceiling means even free administration would not offset modeled friction. This test charges administrative costs to W once for comparison, even though the operating ledger bills the institution.
5. **Objective drift.** Unchanged ownership with abrupt adverse objectives cost .878 more in harm than compatible acquisition. Hostile acquisition and the same change without sale have identical A0 operating paths by construction. Gradual drift produced .573 harm. In a fresh control, renewing when purpose actually changed brought harm to .387 versus .569 when renewal was requested only at the outset. This control moves the review, access clearing and friction together.
6. **Financial exposure.** At a fixed bid, 60% liability lowered exploitation by 20.1 / 22.4 percentage points. No incremental deterrence survived full pricing. Buyer compensation is distinct from restitution to participants.
7. **Portability.** A7 lowered attempted exploitation by 32.3 / 34.9 percentage points. The primary decision rule explicitly penalizes cheap exit. A cost-only variant had identical attempts but .584 harm versus .215 with migration and revocation. In a secondary check removing that penalty, a one-round deviation was profitable in 65.6% of markets under inheritance, 37.5% with cheap exit alone and 0% with migration plus revocation when half the subsequent losses counted. A successor valuing only immediate returns profited in every market under every rule. These are retrospective incentives, not observed strategic decisions.
8. **Institutional memory.** In legitimate incompatible succession A4 deployed 1.122 units, reset .792 and the otherwise identical purpose-bound policy without memory .930. The isolated memory increment was .192. No incompatible inherited grants survived A4. Memory here is a person-specific historical match score assumed safe to reuse. That assumption requires a separate privacy and authority assessment in practice.

[Standing-only control](standing.csv) · [Drift and access controls](controls.csv) · [Deviation payoffs](deviation.csv)

## Study boundaries

Each primary seed supplies 32 independent paired markets of 96 people, 6,144 total. Each policy sees the same six predecessor opportunities and twelve successor periods. Retirement, sudden death and ordinary management replacement differ mainly by the size of a temporary disruption. The death scenario has no sale or opportunity for a strategic last act. The repair scenario inherits poor standing and sparse records. For non-sale events the ledger retains operating value with the continuing institution. No individual estate, salary or severance amounts are imputed.

A fresh grant requires willingness and a successful enrollment draw. It can persist after exit unless revoked. A4 and A5 clear incompatible predecessor grants. Current-period grants issued by the successor before later drift are a separate residual risk. A full reset clears institutional records and reputation, while participant switching frictions can persist. The rival is an outside alternative with migration cost, not a second strategic buyer. Buyer bids for the operating panel use a separate pilot of policy-specific expected net after losses and expenses, plus anticipated A6 compensation. The operating panel and sale experiment use different loss concepts and should not be spliced into one trajectory.

Normal marginal 95% intervals use paired market differences without multiplicity correction. The sale panel uses 96 synthetic transaction opportunities per market, not linked individual records. Secondary controls use two fresh blocks and are exploratory. Local UTC records dated December 29, 2026 pin the protocol at 15:25:34 and primary code at 15:26:44 before scoring. They are not external attestations. No human, legal or investment conclusion follows.

From the workspace root run `bash OND-030/replay.sh` and `shasum -a 256 -c OND-030/evidence.sha256`. [Model](world.py) · [Analysis](score.py) · [Replay checks](replay.log). No change to Paper III or EPI.
