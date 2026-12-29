# OND-039 — The economics of representation

December 29, 2026 • Codex synthetic study from author request 57e632e7-65de-476e-9f69-0e62b96fca09. [Author's scene](../Paper-IV/THE-EMPTY-CHAIR.md) • [Future Radio proposal](EMPTY-CHAIR.md)

**The fund could survive while the investigations destroyed value.** In the unknown-beneficiary stress test, mandatory pools funded every round at every station. The resulting investigations lost 11.35 collective units per station over 48 rounds. Funding and decision quality need separate tests.

## Registered experiment

128 simulated stations × 48 decisions. Common draws across architectures. Each decision starts with calibrated risk estimates for a commissioning firm, user, bystander and future successor. One inquiry may revise one protection. Values below are incremental welfare per eligible decision relative to taking no additional evidence. A positive gross intervention can still lose after costs.

|Arm|Funded|Net|Who controls the inquiry|
|---|---:|---:|---|
|A0|64.1%|−0.069|Firm selects, pays, can suppress, controls changes|
|A1|21.4%|−0.032|Independent selection, other powers stay with firm|
|A2|14.2%|−0.022|Visible affected parties prioritized, firm retains other powers|
|A3|25.2%|+0.005|Voluntary pledges, independent selection, open findings|
|A4|100%|−0.162|Compulsory pool, independent selection|
|A5|97.7%|−0.157|Subscribers, independent editor|
|A6|100%|−0.162|Sponsor pays, independent editor|
|A7|7.8%|−0.015|Seed fund with verified positive discovery payments|
|A8|97.8%|−0.175|Subscriber fund with future trustee|
|A9|100%|−0.167|Mixed payers and nomination, protected publication|
|A10|—|+2.801|Free perfect information across all four channels|

[Protocol](protocol.md) • [paired screens](tests.csv) • [stakeholder accounts](arms.csv) • [16 combinations of powers](powers.csv)

|Screen|Verdict|Interpretation|
|---|---|---|
|H1 Insulation|Pass|Giving the firm 65% exposure to others' losses moved external inquiries from zero to 28.2%. Insulated weights and cost thresholds structurally exclude those targets here.|
|H2 Nomination|Failed|Independent nomination reduced true missed hazards uncovered by 4.02 percentage points under the firm's financing rule.|
|H3 Financing|Failed|Of 2,203 proposals A0 declined, voluntary contributions financed 108. Three gained net value and 105 lost.|
|H4 Free riding|Pass|Removing withholding raised positive investigations from 4.74% to 11.23% of eligible cases. Negative ones rose from 20.48% to 48.55%. Full pledges reduced mean net to −0.012.|
|H5 Publication|Pass for disclosure|Removing sponsor veto disclosed another 48 true omissions over 6,144 decisions. Raw discovery was identical.|
|H6 Capture|Pass|Concentrated sponsor selection eliminated 46 external discoveries relative to protected selection. This is a stress scenario with imposed sponsor preferences.|
|H7 Posterity|Failed joint test|Successors gained 0.172. Present parties lost 0.191. The 0.25 sacrifice margin did not clear uncertainty in both blocks.|
|H8 Sustainability|Failed|Four of 128 subscriber funds completed all rounds and restored capital. Average net was negative.|

The veto and capture controls deliberately vary different powers. A6 assumes independence for its baseline. Neither this comparison nor a contractual statement establishes actual independence. In powers.csv the four digits switch firm to independent nomination, firm to pooled payment, veto to open publication, and firm to shared amendment authority. Silencing a report also prevents its use here. Private internal action despite suppression remains untested.

## Hearing, believing and changing

[Aggregation ledger](aggregation.csv) and [supplement](diagnostics.txt). Same targets, evidence and initial verification bills. All values include the investigation. Zero is the unchallenged forecast.

|Rule|Strong forecast|Weak forecast|
|---|---:|---:|
|Equal weight|−0.734|−0.453|
|Historical reliability estimate|−0.542|−0.412|
|Conditional expertise|−0.570|−0.361|
|Hear with no automatic change|−0.533|−0.529|
|Revise on corroboration|−0.479|+0.155|
|Preserve dispute and buy late review|−1.140|−0.327|

Historical estimates use 100 simulated prior judgments per observer in the supplement. The ledger's history row uses latent skill as a proxy. Conditional weighting adjusts skill for task fit. Dispute preservation includes an extra review costing 0.34 and halves the modeled harm effect on late changes. It does not isolate the cost of keeping a record. Long-term archive value is unknown. The strong-forecast result suggests testing eligibility before commissioning.

## OND-039B — Financing the unknown beneficiary

Every target lacks advance personal exposure recognition. A public risk category is still observable. An investigation may find no consequence, help a different party or protect someone who cannot pay yet. A shared two-unit opening reserve faces six forced failures in rounds 17–22. Benefits disappear during those rounds while costs remain. Each row funds a separate station universe. No revenue stacking.

|Source and ultimate modeled payer|Inquiries / 48|All six failures funded|Full service and restored capital|Net investigation value / station|
|---|---:|---:|---:|---:|
|Subscriptions • current listeners|46.94|96.9%|0.8%|−11.11|
|Underwriting • sponsor|47.40|96.9%|46.1%|−11.21|
|Insurance • premium payers|48.00|100%|94.5%|−11.35|
|Pool • current community|48.00|100%|100%|−11.35|
|Later gifts • identified current beneficiaries|4.07|0%|0%|−0.91|
|Royalties • downstream licensees|19.51|33.6%|23.4%|−4.14|
|Entertainment • audience margin|47.62|96.1%|64.8%|−11.32|

[Fund metrics](funds.csv) • [round cash flows](cash.csv). The same noisy audit identified 92% of gross beneficiary instances in fully funded runs, yet only 13% of its positive attributions were correct. Positive gains are rare and successor attribution is noisy. This diagnostic counts parties with positive gross changes, including firms saving unnecessary expense. It does not identify dollar shares. Attribution noise is assumed. Retrospective gifts additionally require current liquidity, willingness and actual benefit. They ceased entirely before the failure streak ended.

Rates are assumed independently for each mechanism. Insurance is a prepaid inquiry entitlement, with no separate damage payout. Entertainment margins are independent of investigation results. No willingness to subscribe, premium adequacy, commercial application demand, entertainment utility or actual sponsorship is estimated. Upfront income continues even if service fails. Receipts after outcomes require an investigation. These differences and unequal funding levels prevent causal ranking of business models.

## Follow-up on fresh draws

After inspecting the primary results, [a separate freeze](follow.md) limited service to weak forecasts at 65% of the original subscription inflow. The same decision rule faced 6,144 new cases. [Holdout ledger](holdout.csv).

|Priority|Forced failures|Mean net per eligible calendar round|Full eligible service and capital restored|Joint screen|
|---|---|---:|---:|---|
|General|No|+0.080|86.7%|Passed|
|General|Six|+0.037|86.7%|Failed|
|Unidentified only|No|+0.036|89.1%|Failed|
|Unidentified only|Six|−0.002|89.1%|Failed|

The general rule still allows unknown beneficiaries. Solely prioritizing them did not establish positive welfare. The stress holds subscriptions fixed, so cash survival is unchanged. Forecast strength is freely observable by assumption. These are new draws from the same model. No primary verdict changes.

## Audit boundary

[Source](run.py) and [funds](funds.py) define all rates. A protection costs 2.5 against a 4–13 loss. Binary hazards have 29% prevalence. Public signal reliability is 94% or 65%. Selection prioritizes severity times posterior variance, with private, sponsor or trustee multipliers. Firm financing requires weighted priority at least equal to the bill. Visibility probabilities are 100%, 66%, 36%, zero. Future parties cannot pay. Present pledges reflect risk and liquidity with 57% withholding. Representatives may overlap with beneficiaries and payers. Identity is a bookkeeping label, with no direct behavioral effect. Strategic distortion is stylized as probabilistic inflation and concealment, not an equilibrium model. Observing costs 0.32 plus 0.27 when checked. A 94%-reliable verifier is available 78% of the time. Triggered changes require agreement. Unchanged decisions count as failed amendments even when they might provide reassurance.

Individual, firm, outsider and future net accounts sum to collective welfare. Current fund expenses are attributed to their payer class, with unspent reserves retained within that class. A7 consolidates the seed financier and reward payer. Verified payments replenish its reserve and are transfers. A9 assumes a 50/40/10 firm/user/outsider cost split. A10 relaxes the single-inquiry constraint. No compounding lineage credit, external market displacement, civilization-wide valuation or actual time, energy or dollar estimates. Initial oracle assertion caught a sign error on avoided false alarms before results were emitted. Corrected oracle dominance and welfare identities are asserted on replay.

Run sh replay.sh with PYTHON set to a Python executable with NumPy 2.5.5 in a working copy, then shasum -a 256 -c evidence.sha256. The two freezes are local timestamps. See [paired outcomes](paired.npz) for the primary draws and net contrasts.
