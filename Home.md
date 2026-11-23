> **[Resources](Resources): shareable graphics, including the Guarantee Clause graphic for X and mobile.**

> **\*2026 figures are UNOFFICIAL.** The Nevada Secretary of State (SOS) results site, silverstateelection.nv.gov, labels the Nov 3, 2026 general election results "Unofficial" (data release 90, last updated Nov 13, 2026 5:36 PM CST; pulled Nov 19, 2026). All 17 counties have reported, and the counties completed their canvasses by Nov 13. The statewide canvass by the Nevada Supreme Court is scheduled for Nov 24, 2026, so these pages will need a re-run after it. 2022 figures are the official results canvassed by the Supreme Court on Nov 22, 2022. **P** = Democratic share of ACTIVE registered voters in the SOS "Voter Registration by County & Party" report dated 11/1 of each election year (listed on nvsos.gov under "October 2022" and "October 2026"). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki). That audit is where the ΔG method and the reverse step come from. This wiki applies the same arithmetic to all 17 Nevada counties (16 counties plus Carson City, an independent city). Nevada has party registration, so it uses the registration baseline, as the North Carolina, Kansas and Pennsylvania analyses do. Data: Nevada Secretary of State results and voter registration statistics ([nvsos.gov](https://www.nvsos.gov/elections/voters/voter-registration-statistics), [silverstateelection.nv.gov](https://silverstateelection.nv.gov/)). Population comes from the U.S. Census Bureau. Compiled Nov 19, 2026. Code and data: [Nevada-Election-Analysis](https://github.com/mbenson8989/Nevada-Election-Analysis).

## Pages

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](Reverse-Math): Clark → the six largest counties → all 17 counties, then solved backward for implied extra votes
3. [Locked Nevada Formula](Locked-Nevada-Formula): the equation, a blank template, a worked example and the Nevada-only constants
4. [Floor and Ceiling Counties](Floor-and-Ceiling): the floor and ceiling counties, the counties narrowed out of the fit, and the over-ballot check
5. [Graphs](Graphs): slope chart, ΔG by population, the ΔS and ΔP components, forward fit, residuals and the over-ballot check

## Statewide at a glance

| Measure | 2022 | 2026\* | Change |
|---|---|---|---|
| Democratic active registered voters (11/1 report) | 605,540 | 586,192 | −19,348 |
| All active registered voters (11/1 report) | 1,853,980 | 2,103,151 | +249,171 |
| **P**: Democratic share of active registration | 32.66% | 27.87% | −4.79 pts |
| Democratic governor votes | 481,991 | 568,433 | +86,442 |
| Total ballots cast | 1,023,617 | 1,103,949 | +80,332 |
| **S**: Democratic share of ballots cast | 47.09% | 51.49% | +4.40 pts |
| **G** = S − P | +14.43 | +23.62 | ΔG +9.19 |
| All governor votes incl. None of These Candidates | 1,019,071 | 1,099,014 | +79,943 |
| None of These Candidates | 14,866 | 16,228 | +1,362 |

Candidates: 2022 Steve Sisolak (D, incumbent), Joe Lombardo (R), Brandon Davis (Libertarian), Ed Bridges (Independent American), None of These Candidates. 2026\* Aaron D. Ford (D), Joseph Lombardo (R, incumbent), Danielle Ford (no party), None of These Candidates.

## County results in brief

- **Democratic active registration fell in all 17 counties** (605,540 → 586,192 statewide), while all active registration rose +249,171. P fell in all 17 counties, from −1.08 (Eureka) to −5.76 (Clark).
- **The Democratic share of ballots (S) rose in 14 of 17 counties.** County ΔS ranges from −1.65 (Lincoln) to +5.75 (Elko), with a median of +3.00. It fell in Douglas, Pershing, Lincoln.
- **ΔG is positive in all 17 counties.** The county median is +5.38 (range +1.45 Lincoln to +10.49 Clark). Statewide, ΔG = +9.19: S rose +4.40 and P fell 4.79 points.
- **Ceiling counties** (largest ΔG): Clark (+10.49), Esmeralda (+7.77), White Pine (+7.55), Elko (+7.14), Washoe (+6.60). **Floor counties** (most Republican baseline, lowest 2022 P): Eureka (5.95%), Esmeralda (10.10%), Lincoln (11.35%), Lander (11.43%), Elko (12.35%). Esmeralda and Elko are in both groups. See [Floor and Ceiling Counties](Floor-and-Ceiling).
- **Residual step:** because all 17 counties lost Democratic active registrants, all 17 run the residual step. With P falling everywhere, each county's residual equals its ΔS: from −1.65 (Lincoln) to +5.75 (Elko), median +3.00. There are no non-loss counties.
- **Solved backward (hypothesis):** implied extra votes sum to +45,618 across the 17 counties (+48,616 on pooled statewide numbers). Clark accounts for +35,442. Three counties are negative: Douglas (−118), Pershing (−28), Lincoln (−33). See [Bottom-Up Reverse Math](Reverse-Math).
- **NV-only constants** (G = m × P/100 + b, 17 counties): 2022 m = +55.62, b = −1.99 (R² 0.79); 2026\* m = +78.59, b = +1.43 (R² 0.83). No other state's constant is used. See [Locked Nevada Formula](Locked-Nevada-Formula).
- **Over-ballot check:** in both years, no county has more ballots cast than registered voters (active or all-status, 11/1 reports), no county has Democratic + Republican governor votes above ballots cast, and no county has total governor votes (including None of These Candidates) above ballots cast. The closest margin is Esmeralda, with 2 ballots to spare against all governor votes in each year. **No over-ballot anomalies.**

## Verification: two independent passes over the raw SOS files

- **Pass A** read structured files with structured parsers: the SOS's official 2022 results archive XML (`USandNV.xml`, `VoterTurnout.xml`) with an XML parser; the 2026 results site's data release (manifest sequence 90) JSON; registration from the 11/1 ACTIVE County & Party PDFs (PDF table extraction) and the TOTAL Excel files.
- **Pass B** used separate code on different files, text and regex only: 2022 votes and turnout from the **signed official canvass** (the 2022 Abstract of Votes, a scanned PDF with the SOS's text layer); 2026 votes and turnout from the **rendered results pages** as a reader sees them (the governor's results-by-county table and each county's Voter Turnout view); registration from the text of the ACTIVE and TOTAL PDFs.
- **Result:** 408 figure comparisons (17 counties × 24 figures). **407 matched, 1 mismatched.** Every figure used in a calculation or check (374 of 374) matched in both passes, and every statewide sum matched the SOS's published statewide total (16 of 16).
- **The one mismatch is a registered-voter count that no calculation uses.** Washoe's 2022 "registered voters" line reads 308,612 in the signed canvass and 304,222 in the results archive XML (the SOS's 2022 turnout report has the same 304,222). P uses the 11/1 registration report instead, and Washoe's ballots (194,754) are below both figures.
- **2026 independence limit:** until the state canvass, the SOS results site is the only statewide 2026 source. Both passes come from that one SOS release, through different files and parsers, so Pass B confirms the transcription, not the count itself.

## Read this before using the numbers

- **P is registration, not votes.** Nevada's active rolls grew by about a quarter of a million between the two 11/1 reports while Democratic active registration fell, so P dropped in every county. ΔG = ΔS − ΔP, so a falling P raises ΔG even where S barely moved (Lincoln: ΔS −1.65, ΔG +1.45).
- **None of These Candidates** is a ballot line in every Nevada statewide race. It is counted in total governor votes, which is used only in the over-vote check. It does not enter S, whose denominator is total ballots cast, and it is not counted as Democratic or Republican.
- **A residual is not evidence of altered votes.** Candidate choice (2026 was an open-seat challenge to an incumbent), crossover voting, turnout and registration changes all move these numbers. The arithmetic cannot separate them.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Locked Nevada Formula](Locked-Nevada-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
