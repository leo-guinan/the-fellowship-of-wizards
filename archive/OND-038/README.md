# OND-038 — The economics of alternative imagination

December 29, 2026 • Codex synthetic study from author brief 2d1d07ae-6e8c-49c0-9a8c-f5be71a444ee. [The invitation](../Paper-IV/THE-INVITATION.md) preserves the author's passage. [Future Radio proposal](PARTNERSHIP.md) is a draft. No human decisions or purchases observed.

**When the public estimate was weak and participation cheap, seven voices added 2.114 collective units per proposal. The institution paying most of the bill lost 0.117.** A person deciding whether to commission the work could rationally decline a review that would benefit others under these assumptions.

## When to invite

Full panel minus statistical forecast, including costs. Each cell has 1,024 matched proposals. All figures in synthetic welfare units per proposal.

|Public signal / price|Individual|Institution|Outsiders|Successor|Collective|
|---|---:|---:|---:|---:|---:|
|Strong / low|−0.680|−0.934|+0.304|+0.283|−1.028|
|Weak / low|+1.152|−0.117|+0.799|+0.280|+2.114|
|Strong / high|−1.240|−2.886|+0.227|+0.223|−3.675|
|Weak / high|+0.510|−1.985|+0.653|+0.268|−0.553|

With weak forecasts the average gross gain covered 0.351 per seat. With strong forecasts adding reports reduced gross value by 0.096 per seat before costs. Our weighted average can dilute good evidence. An aggregator able to ignore inferior reports could avoid that loss. Neither threshold is universal.

### Fresh validation

After inspecting those cells we [froze three comparisons](followup.md) and regenerated 4,096 proposals on a new seed. [Results](validation.csv) include all projects, even those where no one was invited.

|Policy relative to forecast|Individual|Institution|Collective|
|---|---:|---:|---:|
|Invite the most expert only when weak|+0.099|−0.041|+0.190|
|Invite a random seat only when weak|+0.095|−0.015|+0.183|
|Use panel only when weak and cheap|+0.275|−0.021|+0.451|

All three collective gains cleared both screens. The expert advantage over random changed sign between blocks. No policy established positive institutional return. The quality regime and expert scores are free to observe here. The collective gains are the maximum average overhead these policies can absorb before breaking even. This replication uses the same generator and cannot validate the assumptions.

## The marginal invitation

We evaluated 524,288 coalition decisions on the first seed. Every coalition starts with the forecast. For every absent member we compare the action with and without that person on the same project, subtracting their incremental cost. All group sizes receive equal weight, then all groups of that size. Tied selections split evenly. [Size-specific values](invites.csv) • [randomized role averages](roles.csv)

|Selection criterion|Individual|Institution|Collective|
|---|---:|---:|---:|
|Random|−0.009|−0.212|−0.112|
|Reputation|+0.009|−0.193|−0.080|
|Expertise|+0.028|−0.169|−0.024|
|Access to unrepresented high-severity risks|−0.025|−0.229|−0.112|
|Actual new true flags†|+0.027|−0.237|+0.149|
|Actual standalone accuracy†|+0.148|−0.012|+0.471|
|Best realized marginal welfare†|+0.247|+0.173|+0.764|

† Requires unseen truth. Standalone accuracy is one minus mean squared probability error after adding the seat to the forecast. New flags exclude already raised concerns. The first four selectors can use information available before deliberation. They must invite someone. A random first invitation averaged −0.080, a seventh −0.178. Role averages sum to the panel difference by an asserted permutation identity. Occupational differences are sampling variation by design.

## Registered comparisons

[Protocol](protocol.md) • [paired screens](tests.csv) • [second seed](replication-tests.csv) • [diagnostics](diagnostics.txt)

|Question|Verdict|Interpretation|
|---|---|---|
|H1 Position|Pass|An access niche was represented 37.9 percentage points more often than other niches. Access priority is built into sampling.|
|H2 Representation|Pass|Varied methods raised distinct correct flags by 0.150 per case. Enforcing identical two-item inputs and one-item outputs yielded +0.202.|
|H3 Experience|Pass|Independent acquisition beat repeated shared analysis by 0.762 net.|
|H4 Centralization|Pass|A8 and A6 matched exactly in every case. This is an implementation equivalence under lossless handoff.|
|H5 Consequence|Failed|Exposure reduced unique true flags relative to the forecast by 0.017 per observer. Giving one risk priority displaces others.|
|H6 Composition|Failed|Combined advice beat even the best single outcome in 11.5% of cases but trailed that hindsight benchmark by 0.764 on average.|
|H7 Recruitment|Failed|Adaptive selection vs deeper analysis yielded +0.109 then −0.047.|
|H8 Economics|Failed|The panel gained 0.894 gross, cost 1.680 extra and lost 0.786 net on average.|

## What the arms do

[Full arm and cell accounts](arms.csv) use cells 0–3 in the order of the first table. A1 is the randomly designated inventor using public evidence. A2 is the calibrated public forecast. A3 repeats one source and method. A4 uses independent sources with a common method. A5 varies methods on one source. A6 composes different risk reports into a revised design. A7 applies one central method to the independent evidence, structurally equivalent to A4. A8 also inherits every prioritization procedure. A9 starts with seat zero and recruits twice using severity, uncertainty and disclosed access to uncovered risks. A10 draws three outside seats. Deep resamples the first seat's channels twice at 89% reliability. A11 sees all hazards for free.

All seven-seat arms reserve equal observation, interpretation and communication capacity within a proposal. A common evidence pool permits different reading quotas. The strict H2 check holds these fixed. The deeper comparator matches expenditure and may sample fewer distinct items. The seven competing futures are binary hazard scenarios with separate redesign recommendations recoverable from singleton decisions. No actual narrative generation or human creativity was tested.

## Mechanism and limits

[Implementation](study.py) draws seven independent hazards at 32% prevalence. Public binary signals have 93% or 60% accuracy and use Bayes' rule. Each extra seat reserves 0.06 or 0.42 units covering observation, interpretation, communication and coordination together. The public baseline costs 0.25. Individual and institution pay 20% and 80% respectively. These assumed shares drive incidence. True expenditures, human labor, energy and dollar conversion remain unknown.

Occupational labels are random permutations. Access determines which two or four fields are visible. Experience improves signal quality locally. A representational lens, objective and exposure independently prioritize reports under one or two communication slots. Decision authority is a continuous voting weight. The exposure toggle changes attention, without altering the realized welfare split. Affected people and beneficiaries are represented by these incentives, not by occupation. A shared procedure copies the first seat's prioritization. No seat has an occupational advantage.

A proposal can be abandoned or built with any subset of seven protections. Each costs three and removes 85% of its target loss. The model accepts positive expected surplus. It splits benefits and residual harms across the four parties. Technical assumptions, failure, experience, adoption, displacement, externalities and legacy are distinct risks. Legacy is bundled in the main test. [Later-period stress](legacy.txt) separates maintenance, accumulated dependencies, succession and irreversible consequences into four conditional events through year six. Panel mean successor loss fell from 0.482 to 0.320 and worst 5% mean from 7.11 to 4.46. This stress preserves conditional means and does not simulate changing governance or new decisions over time.

Following [standing accounting](../ECONOMIC-ACCOUNTING.md), individual and institution are separate. Lineage reuses the forecast once, with no separate historical credit. Market displacement is a modeled loss channel, with no endogenous prices or cash flows. Collective welfare is the equal-unit sum over the four parties in a fixed feasible set, without broader civilization claims. No willingness to pay follows from these values.

## Replay

Run sh replay.sh from OND-038 in a working copy with PYTHON pointing to Python with NumPy 2.5.5. Then run shasum -a 256 -c evidence.sha256. Local freezes are timestamped without external attestation. The first setup attempt had a malformed share row before scoring. The replication wrapper initially wrote into the primary directory. Corrected isolated replay regenerated both seeds from source.

The compressed archive stores groups indexed by coalition mask and proposal. Columns are action, person, firm, external, successor, gross, cost, person net, firm net and collective net. Action zero means decline, otherwise shift right one bit to recover the protection mask. Labels follow brief order. The checks include central equivalence, oracle dominance, cost decomposition through coalition efficiency and strict shared-input control.
