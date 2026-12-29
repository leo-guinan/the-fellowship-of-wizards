# OND-033 · The Economics of Staying

**Under financial barriers, 99.3% stayed. When the same people could leave freely, 66.7% stayed.** With a different set of incentives, an institution offering adaptive work, development and authority retained 91.9% without artificial barriers. These are modeled choices among existing members. The comparison across institutions includes different histories and member selection.

[Paper IV · The open door](../Paper-IV/THE-OPEN-DOOR.md) · [Frozen protocol](protocol.md) · [Paired decisions](twins.csv) · [Test intervals](tests.csv)

![The freedom test and three paths after departure](freedom.svg)

## The freedom test

Two blocks each contain 32 independent institutions with 48 potential participants, 3,072 people in total. Everyone makes 24 annual choices among exclusive membership, joint membership, another institution, independent work and founding or running a competitor. Entry is optional. Founder activity and knowledge are stylized personal states. Competitors do not recruit others in a general equilibrium market.

An institution's opening year is drawn uniformly from years 5–10. Both paths share all pretest choices and shocks. The test removes artificial penalties on exit, restores visibility of competing offers and leaves real onboarding, founding costs, lost use of institution-specific skills and existing relationships intact. A1 models exit fees and forfeiture of earned deferred pay. A2 bundles loss of reputation, history, usable work and permission control with obscured alternatives. Revocation and attribution enter as economic penalties. No information systems or individual legal permissions are executed. The remaining arms already allow departure. Their immediate zero gaps follow from that design.

For members at the end of the previous year, let S and F be affiliation in the control and open paths. Joint membership counts. R observed = mean(S), R free = mean(F). Captive-only is P(S and not F). Freedom-only is P(F and not S). Their difference equals R observed − R free. Reported rates weight institutions equally. Exclusive retention excludes joint membership. Output ratios cover everyone, including new entrants. They compare test-year focal production with the paired control.

| Surprise test | Observed | Free | Captive-only | Freedom-only | Exclusive free |
|---|---:|---:|---:|---:|---:|
| A0 Baseline |58.9%|58.9%|0|0|44.5%|
| A1 Financial barriers |99.3%|66.7%|32.6%|0|51.3%|
| A2 Lost history and access |98.1%|67.8%|30.3%|0|53.9%|
| A3 Escalating pay |85.0%|85.0%|0|0|75.1%|
| A4 Mastery and same pay |88.0%|88.0%|0|0|79.9%|
| A5 Ownership |64.4%|64.4%|0|0|50.3%|
| A6 Decision authority |71.4%|71.4%|0|0|58.5%|
| A7 Guaranteed portability |70.9%|70.9%|0|0|57.9%|
| A8 Reciprocal investment |91.9%|91.9%|0|0|84.6%|
| A9 Retrospective oracle |91.9%|91.9%|0|0|84.6%|

A9 picked A8 in all institutions. It maximizes the smaller of mean annual sponsor net and personal welfare above a 1.6 reservation level, using equal modeled units and the open path. This is a normative choice over nine complete policies. It cannot optimize individual decisions. [Oracle choices](oracle.csv)

**Warning changed the result.** The institution warned two years ahead raises pay by .24 and spends .14 per potential member each year from preparation onward. The prepared control makes the same investment without opening. A1 free retention rose to 76.6%, A2 to 77.3%. Focal output retained rose from 76.4% to 83.7% for A1 and 76.6% to 83.8% for A2. Preparation cost money. A2 cumulative sponsor net per potential participant fell from 9.03 to 6.80. These comparisons include changes to the pretest cohort. Warning is a modeled investment response, not an isolated effect of knowledge. [Both timings](summary.csv) · [Event-time panel](freed.csv)

**Both directions matter.** There were no freedom-only continuers under the primary, uniformly severe barriers. A fresh heterogeneous-friction test found 17.95% / 21.95% captive-only and 1.12% / .69% freedom-only under A2. Removing the preference for future security eliminated the latter group. This is a consequence of the utility assumptions. [Sensitivity](sensitivity.csv)

## Eight prospective questions

Paired normal intervals average within institution first and have no multiplicity correction. Five tests cleared their full criteria. H3 and H5 failed. H7 passed in paired potential outcomes but its explicitly randomized check missed the threshold in one block.

1. **Captivity passed.** Under A1, 31.5% / 31.8% of pretest members stayed only under constraint and lost welfare cumulatively over the next three choices. A stricter check found 21.5% / 22.8% worse off in each of the three years. [Persistence](persistent.csv)
2. **Credible exit passed conditionally.** Permanent protection raised A2 continuation by 11.8 / 9.7 points compared with a one-year waiver having identical immediate rights. The model gives people heterogeneous utility from future security. Removing that term removes this channel. Against the actually constrained control, total retention fell. These comparisons answer different questions.
3. **Development reversed.** After the wage premium expired, focal membership under A4 was 5.44 / 4.78 points below A3. Final skill averaged 2.47 versus 1.86. Founding occurred for 88.7% versus 67.4%. Lifetime focal output also rose from 30.28 to 35.72 and outside output from 40.21 to 50.39 per potential participant. The simulator gives outside opportunities strong returns to mastery. These extreme founding rates have no human calibration.
4. **Ownership passed for the package.** A5 increased lifetime membership by 5.66 / 5.62 points. Old dividends follow participants and cancel from current assignment rankings. Expected claims on new work and incentives for durable contributions change choices. The experiment does not isolate a retention effect of unconditional payments alone.
5. **Portability failed its second requirement.** Removing reputation and history penalties alone lowered retention by 13.0 / 14.2 points but reduced counted network participation by 1.58 / 1.66 years. Independent work grew by the same amount. Competitor founding rose from about 9% to 56%. This comparison changes earlier selection and leaves other A2 barriers in place. [Lifetime outcomes](lifetime.csv)
6. **Reciprocity passed.** A6 increased lifetime focal affiliation by 14.1 / 13.7 points versus A0. Authority is represented by preference fit and production benefits, not an implemented voting system.
7. **Return has mixed evidence.** The initial implementation evaluated both potential exit treatments for every first leaver instead of assigning one treatment randomly. Four-year return increased 6.66 / 6.25 points. The amendment randomized half the potential participants within each fresh institution to support at first exit, with no effect before departure. Assigned outcomes rose 7.68 points [3.84, 11.52] and 5.68 [1.49, 9.88]. The second interval missed the registered three-point lower bound. Support makes future opportunities more attractive by design. [Paired](exit.csv) · [Randomized](randomized.csv)
8. **Sustainability passed within the model.** All 64 A7 institutions ended solvent, averaging 8.01 cumulative units per potential person after exit support and guarantee costs, versus 7.06 for A0. This is a terminal balance test. Financing, liquidity shocks and insolvency during the period are separate questions. [Balances](fiscal.csv) · [Annual flows](annual.csv)

## Follow the three who left

The first three preselected by ID among surprise A2 captive-only leavers were in market 0 of block 33101. All left for another institution in year five and returned in year six. The first returned through joint membership. These cases are separate from the fictional count in the passage.

| Participant | Skill gain through year 24 | Output while away | Teaching years away | Founded | Years collaborating while away with a surviving tie |
|---|---:|---:|---:|---|---:|
|11|.29|15.74|3|No|1|
|14|.59|43.56|2|Yes|3|
|15|1.06|26.95|0|Yes|4|

Teaching is an activity indicator. The model does not identify named learners, the subject taught or the particular former colleague involved. Skill gain includes years back inside. [Complete paths](trajectories.csv) use codes 0 original, 1 joint, 2 other, 3 independent and 4 founder. Use trajectories.csv rather than the original follow.csv, which has duplicate institution headers.

Across all **759** paired A2 captive-only leavers, cumulative production at the original institution fell from 46.12 to 19.48 per person after opening. Outside production rose from 12.06 to 36.63, including 14.16 in founded enterprises. Outside work offset much, but not all, of the original institution's lost output. Personal welfare rose from 42.50 to 48.02. These are selected subgroup means through year 24, not population effects. [Paired legacy ledger](legacy.csv)

## Gitwood · twenty years after a discovery

The same 1,365 year-four members received a common discovery opportunity in each contract. Results average the two block estimates. Disclosure, collaboration and investment are measured at discovery. Departure is ever leaving over the ensuing twenty years. Return is conditional on departure. Royalties are cumulative while unaffiliated, including later spells away. Transmitted value also includes joint work.

| Contract | Disclose | Collaborate | Durable investment | Depart | Return | Royalties away | Transmitted value |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ends at departure |46.8%|24.0%|19.2%|97.4%|95.7%|0|2.63|
| Continues |72.0%|55.7%|52.6%|99.9%|98.8%|3.94|5.43|
| Applicability decay |60.3%|39.0%|34.3%|99.9%|98.8%|1.49|4.25|
| Portable shared credit |78.9%|67.9%|67.5%|99.9%|96.4%|5.61|12.59|

The discovery rule assigns different expected future benefits to each contract. Applicability decays exponentially at heterogeneous rates. Portable credit increases modeled downstream use and pays a separate downstream share. These response assumptions help generate the rankings. High annual offer noise makes almost everyone leave eventually. The example measures a mechanism, not an observed employment forecast.

A fresh control gave every originator the same initial contribution of three units. Continuing and decaying dividends produced identical time away, about 11.5 years, versus 8.56 for termination and 14.18 for transferable credit. The latter paid 7.29 while away. Unconditional income changed who received the value without necessarily changing employment. [Contract summaries](gitwood.csv) · [Annual royalty flows](royalties.csv) · [Equal discovery](equal_discovery.csv)

## Evidence

Local UTC records on December 29, 2026 pin the [protocol](protocol.md) at 15:51:31 and [model](model.py) and [primary scorer](run.py) at 15:53:15. The [amendment](sensitivity.md) preceded fresh checks after primary scoring. No external timestamp attestation. Run `bash OND-033/replay.sh` and `shasum -a 256 -c OND-033/evidence.sha256` from workspace root. [Replay](replay.log) checks state matching, exit costs, paired decompositions, ledgers and figure. The simulation does not establish human preferences, real institutional conduct or the social value of an employment relationship.
