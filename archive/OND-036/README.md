# OND-036 — The economics of imagination

December 29, 2026 • synthetic study by Codex from the author's brief 1b798c7d-4b4d-41a5-ab3f-ae6283d836b2. [The theatre](../Paper-IV/THE-THEATRE.md) is an editorial draft. No people, sales or sponsor agreements observed. OND-035 remains frozen. Its ratios compare different units and cannot track individual transitions. Here each primary opportunity has a single person and offer.

## What did people turn down?

Mean counts per 1,024 decisions across 96 synthetic markets. Read each row as an exhaustive partition. The model knows private value even for people who never hear about the offer.

|Experience|Adopt|Worthwhile but unaware|Worthwhile, aware, declined|Positive value outweighed by other priorities, declined|Nonpositive value, declined|
|---|---:|---:|---:|---:|---:|
|Facts|313.21|68.38|100.70|189.00|352.72|
|Trial|273.64|68.38|30.81|237.61|413.56|

Most nonadoption here was sensible. Trial reached the same people, prevented 112.61 bad purchases and introduced 3.16 new ones. It recovered 69.89 worthwhile choices even as sales fell. Primary welfare dropped from 417.20 to 232.61 because time and experimentation consumed 822.14 units. A9, which adds trial only near the estimated decision threshold, reached 517.93. Trial also suppresses novelty and improves recall, so this comparison identifies a package.

## Registered results

[Protocol](protocol.md) • [paired screens](tests.csv) • [all arms](summary.csv) • [episode ledger](episodes.csv) • [additional diagnostics](results.txt)

|Question|Verdict|Evidence|
|---|---|---|
|H1 Personalized signal|Passed|48.14 extra correct value classifications vs facts. Personalized noise was halved by design.|
|H2 Reversibility|Passed|109.46 fewer net regrets vs facts.|
|H3 Narrative mechanism|Conditional pass|Neutral versions identical. Holding the factual audience fixed, recall of 35%, 60%, 85% produced 605.59, 665.35, 725.97 correct classifications. Either format gets the same effect.|
|H4 Commercial failure|Inconclusive|Only one qualifying episode in block one and none in block two. Passive reach was too low for this comparison.|
|H5 Repetition|Passed|Social surplus at 1, 2, 4, 8 exposures was 650, 497, 41, −979. Replays repeat costs, decay enjoyment and supply no fresh evidence by construction.|
|H6 Independence|Passed for this package|Final trust .734 vs .631 and welfare 718 vs 202. Sponsor filtering floors the signal at +1 and leaves novelty intact. Independence alone is unidentified.|
|H7 Financing|Failed|0/96 sponsor funds survived. Suppressing negatives mechanically eliminates this buyer's only payable signal.|
|H8 Formation|Failed|Identical post histories force chance accuracy under balanced labels. A noisy before/after measure reached 69.2% in a separate diagnostic.|

For H8 the same final value follows either a stable preference or a one-unit increase from a lower baseline. The panel classifies increases above 0.5 with independent measurement noise SD 0.7 at each date. This is a constructed identification limit. The panel assumes no drift or elicitation effects. The main simulation holds preferences fixed.

**Exploratory H4 repair.** Against sponsor coverage, episodes with weak relative sales delivered mean peer gains after production of 5.94 and 5.23 per qualifying market's average episode. Selection on sales limits interpretation. With checkout closed for the first episode and sharing unchanged, peer gains alone less full production averaged +4.03 (SE 1.44), positive in 57/96 markets. This is an imposed inability to sell. Neither analysis rescues the registered test. The original stopping assertion is preserved in initial.py.

## Who pays?

- **Individual.** Independent coverage gave 314.08 enjoyable nonpurchase experiences and 116.91 purchases where enjoyment fell below time cost per market. Gross enjoyment 387.39 less time 261.96 plus durable surplus 236.93 and later choice gains 356.04 yields 718.40. Knowledge is the reduction in squared prediction error, never added to welfare. Deliberate inflation by three units produced 446.89 sales and −113.50 welfare.
- **Institution.** The artist's production budget is 112 for eight independent episodes. A research buyer saves one unit per correctly canceled test and loses 1.5 per erroneous cancellation. Auditing costs 0.12 each. At 0.45 per verified success, receipts 53.46 less audits 18.41 leave 35.05 toward production. The buyer keeps 66.83 − 53.46 = 13.37. Even paying one unit leaves a mean deficit of 11.61. At cost 3 and fee .75, 83/96 funds survive, but the buyer's mean balance turns negative. At cost 3 and fee .45 only 57 survive despite positive mean cash. No tested combination establishes reliable mutual viability. Sponsor underwriting would cover a deficit as a transfer. Exposure has no assigned cash value.
- **Lineage.** The summary combines discovery cash and a hypothetical 0.5 margin per incremental sale versus passive. Fees assume an external buyer. Consolidating that buyer replaces fees with net test savings before audit. Inventor development costs are sunk and unknown. No margins finance H7.
- **Market.** One slot per choice. Outside value represents displaced activity. Social totals include primary welfare, peer decisions net of transmission, research savings, provider margin and real audit and production costs. Later and peer gains are changes vs prior-only choices with no additional seller margins. Fees cancel. Each peer and research test is separate. No explicit rival sales or market expansion estimate.
- **Civilization.** Fixed 128 people × eight deadlines per market plus one peer and later decision per offer. No new feasible offers. Durable value is a modeled payoff after novelty fades. Continued use, real attention prices, energy and human labor remain unknown.

## Reading and replay

A0 passive, A1 advertising, A2 facts, A3 narrative, A4 personalized, A5 trial, A6 peer, A7 independent, A8 filtered sponsor, A9 adaptive, A10 paid perfect primary information. A10 does not optimize collective welfare. Awareness gates purchases. Viewing depends on trust and attention. Imagine counts retained signals as a proxy. Trial failures incur extra cost. Trust updates after a random check, purchase or trial. Peer sharing is probabilistic. Counts in summary are totals averaged across markets, trust is summed except finalTrust. Avoided is net versus passive. All values are arbitrary model units. Uncertainty reflects simulated markets only.

Run from OND-036 with NumPy 2.5.5 in a fresh copy. Run python extra.py > results.txt to regenerate all CSVs and diagnostics. Compare using shasum -a 256 -c evidence.sha256 with the sibling Paper-IV file present. Protocol timestamp is local and unauthenticated.

## Future Radio pilot amendment for review

Preserve the [earlier pilot](../OND-035/FUTURE-RADIO.md) separately. For the next pilot randomize matched factual audio, a scene conveying the same claims at equal duration, and the scene with optional reversible practice. Record prior expectations and competing commitments before exposure. Randomize baseline elicitation in a subset to detect priming. Measure enjoyment before revealing the offer, delayed unaided recall, actual bookings, declined alternatives, 30-day use and regret, and 90-day renewal. Keep a randomized delayed-access group to estimate drift. Seek separate permission for anonymized feedback. Randomize access to that feedback among independent decision makers and record avoided tests, mistakes and actual payments. Require a positive buyer balance and recurring production coverage together. Keep negative reviews publishable regardless of financing. No enrollment or release authorized.
