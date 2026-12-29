# OND-035 · The Economics of Creating Demand

**Quality improvements moved more people across the feasibility frontier than invention did in these simulations.** Composition added the largest number of possible outcomes. Few were chosen. Lower prices generated the most additional purchases among fixed strategies. Competing harder brought nearly as many customers to the originating family as some productive investments, with almost no increase in market volume.

[Standing economic accounting requirement](../ECONOMIC-ACCOUNTING.md) · [Paper IV · The third map](../Paper-IV/THE-THIRD-MAP.md) · [Prospective Future Radio study](FUTURE-RADIO.md)

![Possibility, customer choice and improvement](frontier.svg)

## The three maps

A person can want an outcome before they know a method for achieving it. The simulator assigns willingness to pay to four underlying outcomes before showing any product. Seven recipes include substitutes, a composite of existing inputs and a technique unavailable at baseline. People can decline everything. The following are mean person–outcome pairs per population of 96 per period. Only additions relative to A0 count.

| Strategy | Newly possible | Affordable | Known and affordable | Chosen | Delivered successfully | Personally better off |
|---|---:|---:|---:|---:|---:|---:|
| Quality and reliability |27.59|18.30|12.56|5.98|5.85|5.83|
| Composition |32.09|13.92|9.17|1.31|1.08|1.08|
| Invention |20.44|6.27|4.11|.59|.47|.47|

The last column compares the chooser's realized utility with their actual baseline alternative after price and time. Provider costs enter market welfare separately. For invention, 19.85 additional possibilities per period went unused. This does not establish that those possibilities had no future value. It bounds what was exercised here.

For each portfolio and period, let J be a proposed set of distinct customer–outcome pairs. No one can take two options in a period. Exclude recipes missing a prerequisite, falling below minimum quality, exceeding the deadline or exceeding the customer's available time including preview and enrollment. Conditional on the installed portfolio, the exact resource cost in this additive model is

C(J) = portfolio expense + instruction and planning expense + reserved training + sum over J of the cheapest eligible production and onboarding cost.

Incompatible selections or absent recipes have infinite cost. J belongs to the feasible set when C(J) is within the shared budget. [Frontier records](frontier.csv) enumerate the individual projections by outcome, with mean minimum variable costs. The set of listed possibilities need not be jointly achievable. Affordability, awareness, preferences and sequential arrival further restrict actual adoption. Reliability affects expected and realized service. It is not a guaranteed outcome. The frontier is measured within the simulated catalog, not civilization at large.

## The five accounting levels

- **Individual.** Efficiency made 24.04 customers better off and 1.81 worse off on average per period. Demonstrations benefited 4.10 and cost attention for many more. A small time cost counts as a loss.
- **Institution.** Under competition, the originator's sales increased from 1.57 to 5.45.
- **Lineage.** Origin plus descendant sales increased from 2.98 to 15.81.
- **Market.** Total purchases rose from 19.37 to 19.85. Rival volume fell by 12.35. About 96.2% of apparent lineage growth disappeared in full accounting. Successful deliveries were nearly unchanged.
- **Civilization-scale question.** Quality raised the number of people for whom existing methods met their requirements. Invention and composition made previously unavailable outcomes possible. Neither automatically created sufficient realized benefit to pay for the investment.

| Strategy | Lineage sales | Market sales | Customer net | Lineage net | Market welfare |
|---|---:|---:|---:|---:|---:|
| A0 Baseline |2.98|19.37|37.62|5.55|73.46|
| A1 Competition |15.81|19.85|32.59|22.49|62.87|
| A2 Efficiency |26.91|30.37|73.51|19.15|99.37|
| A3 Quality |23.58|26.74|59.94|31.57|97.68|
| A4 Demonstration |7.80|23.21|37.38|5.72|71.44|
| A5 Unmet-needs research and teaching |10.36|24.98|40.97|.86|68.67|
| A6 Composition |4.25|20.51|36.56|−14.59|52.03|
| A7 Invention |3.54|19.86|35.86|−31.04|34.99|
| A8 Adaptive |25.62|29.05|67.66|14.76|89.10|
| A9 Hindsight oracle |26.58|30.37|71.04|26.88|105.23|

Each row is a per-period mean. Market welfare equals customer net plus lineage net plus rival net. Prices transfer money. Production and fixed expenses count once. The objective uses one unit per resource and .30 per customer time unit. It is a stated valuation convention, not a universally valid welfare measure.

## Eight prospective tests

Five met their full thresholds. [Protocol](protocol.md) · [Paired 95% intervals](tests.csv) · [All arms and controls](overview.csv)

1. **Displacement passed.** A1 gained 12.58 / 13.09 lineage purchases per period. More than half disappeared at the market boundary in both blocks.
2. **Accessibility passed.** Efficiency activated 6.13 / 6.66 known, technically feasible but previously unaffordable purchases per period. These are outcome-level activations. Some customers might otherwise buy a substitute.
3. **Demonstration failed the net test.** A4 helped 3.67 / 3.26 people per period choose an existing solution to a previously unrecognized possibility. Net market changes were −1.23 / −2.82. In fresh ample-budget cases, charging the demonstration launch only once changed mean net gain from −3.36 to +4.14. Under tight resources it remained negative.
4. **Composition failed.** It opened many possibilities but trailed efficiency and quality in both blocks. Even spreading its launch expense over six periods left a −2.58 difference from baseline in the ample-budget sensitivity.
5. **Creation failed the market test.** Adopters of new outcomes gained 1.01 / 1.20 personal utility units in total per period. Market welfare fell 38.66 / 38.30 after charging all attempts. This catalog assigns a high cost and narrow fit to invention. It cannot establish that invention generally loses money.
6. **Education passed for difficult tasks.** Adding instruction to otherwise matched research raised net value 12.85 / 11.31 at high complexity. It lost 15.93 on average at low complexity. The additional time and cost mattered when unaided use already worked.
7. **Saturation passed as diminishing returns.** The first efficiency step gained 25.91 and the second 7.56 in ample markets. The second remained positive. This test did not locate a zero-return threshold.
8. **Reinvestment passed for sponsor cash flow.** Across periods 2–6, A8 generated a 39.38 mean cumulative surplus after recurring eight-unit apprentice bills, relative to A0. In 82.8% of repeated environments the account never went negative after period one. The first period was excluded as registered. No learning benefit from the funded apprentice is credited.

### What financed the apprenticeship?

[Matched customer ledger](increment.csv) · [Period cash flow](cash.csv)

| Incremental lineage cash over five renewals | Units |
|---|---:|
| Change among existing lineage customers |−4.50|
| Margin from prior rival customers |+90.86|
| Margin from previously unserved customers |+64.02|
| Fixed, planning and apprentice bills |−111.00|
| Remaining balance |+39.38|
| Balance excluding captured rival margin |−51.48|

The last line is an accounting exclusion with choices held fixed. Reallocating capacity could change the result. The institution financed its program. The stronger claim that newly activated demand alone financed it failed this diagnostic.

## Sponsored Mathlete and Bottega diagnostic

An independent six-period synthetic test gives the sponsor eight task opportunities per network-period. The sponsor can pay at most nine units and retains half of verified value for its own surplus and opportunity cost. Production delivered to an additional paying customer cannot also support a sponsor claim. Only verified changes relative to paired baseline tasks count. An event supporting multiple claims receives the largest applicable valuation once. This is a conservative valuation convention.

| Sponsor use | Standalone valuation | Unique credit |
|---|---:|---:|
| Useful production |2.84|2.84|
| Entertainment |1.06|.53|
| Talent discovery |1.80|1.80|
| Demonstrated capability |2.07|1.31|
| Research and development |2.32|1.14|
| Prospective collaborators |1.75|.87|

The 11-unit bill includes 6 for apprentice pay, 2 for displaced staff capacity and mentoring, 1.2 for research, 1 for demonstration and .8 for administration, even on failure. Previously unserved sales contributed 1.60. Production-only sponsorship paid 1.42. A verified bundle paid 4.04. Naive stacking would have claimed 5.08 in sponsor payments. The verified bundle and sales together covered about 51% of spending. None of the 64 funds ended solvent. These are assumed sponsor valuations and separate customer and sponsor budgets, not actual contracts. [Channel receipts](sponsorship.csv) · [Fund ledger](fund.csv)

## Checks that constrain interpretation

- Pure advertising moved lineage sales to 14.16 while total sales stayed at 19.37. A no-utility product drew 29.36 initial purchases of the promoted recipe and none by period six. Transient enthusiasm drew 29.54 initially and 6.02 at the end. Sustained preference change was explicitly imposed in a separate arm, producing about 13.79 purchases each period. The model cannot infer real preference formation. [Repeated choices](reach.csv)
- Guaranteed invention failure kept market purchases unchanged and reduced welfare by 40.88. Efficiency with unchanged prices saved variable resources, left adoption unchanged and failed to recoup the investment. Unused resources are recorded without assuming productive reinvestment.
- Primary budgets of 138 and 380 had substantial slack. [Fresh stress cases](stress.csv) reduced the lower budget to 55. Efficiency still gained 9.85 under that limit, while quality lost 10.60. The amortized scenario refunds repeated launch costs without using released capacity elsewhere.
- A8 selects one strategy per environment with a regression trained on 64 separate pilot populations, using a needs survey, task complexity, readiness, average awareness and budget features. Its 256 choices were 162 efficiency and 94 quality. A9 selects from A0–A7 with future realized outcomes and no apprenticeship requirement. It is an upper bound within that menu. The two arms bear different obligations. A8 did not outperform the best fixed arm on welfare.

## Evidence and limits

Two independent blocks of 32 matched populations contain 6,144 synthetic people. The four scenarios and six periods reuse those people. Annual purchasing power, time and production allocations are fixed across policies without recycled income. One purchase per person per period is permitted. The arrival order is randomized, people choose among feasible offers by expected utility and realized outcomes use shared demand-specific draws. The same latent preferences and deterministic awareness are repeated unless a treatment changes them. Repeat purchases therefore cannot establish retention in human markets.

Marginal normal intervals average repeated scenarios within population. No familywise correction. Local UTC records on December 29, 2026 pin protocol at 16:12:36, primary code and forecasts at 16:14:12 in execution order before held-out scoring. The diagnostic script had a missing import, corrected before its results. The initial source is preserved. Local timestamps are not independent attestations.

Run `bash OND-035/replay.sh` and `shasum -a 256 -c OND-035/evidence.sha256` from workspace root. [Replay](replay.log) compares forecast arrays, individual outcomes, tables and chart. [Outcome summaries](cells.csv) are grouped by population. Synthetic personal arrays remain local. The [human pilot](FUTURE-RADIO.md) is a proposal only. No account connected, material produced, funds committed or participants contacted.
