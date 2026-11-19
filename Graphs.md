> **\*2026 figures are UNOFFICIAL.** The Nevada Secretary of State (SOS) results site, silverstateelection.nv.gov, labels the Nov 3, 2026 general election results "Unofficial" (data release 90, last updated Nov 13, 2026 5:36 PM CST; pulled Nov 19, 2026). All 17 counties have reported, and the counties completed their canvasses by Nov 13. The statewide canvass by the Nevada Supreme Court is scheduled for Nov 24, 2026, so these pages will need a re-run after it. 2022 figures are the official results canvassed by the Supreme Court on Nov 22, 2022. **P** = Democratic share of ACTIVE registered voters in the SOS "Voter Registration by County & Party" report dated 11/1 of each election year (listed on nvsos.gov under "October 2022" and "October 2026"). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Every chart carries the source and the 2026 UNOFFICIAL label in its footer. Bars run left to right from the largest county to the smallest (Census Vintage 2025).

## 1. Slope chart: G, 2022 → 2026

![County G (S − P) in 2022 and 2026](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_Slope_G2022_to_G2026.png)

*Red = ceiling counties; blue = floor counties. Esmeralda and Elko are both, shown in red.*

## 2. ΔG by county, population order

![ΔG for all 17 counties, largest to smallest population](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_DeltaG_by_Population.png)

*ΔG for every county, largest population on the left, with the ceiling and floor counties marked.*

## 3. What ΔG is made of: ΔS vs ΔP

![ΔS and −ΔP for each county](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_DeltaG_Components_dS_vs_dP_by_Population.png)

*Blue: change in Democratic share of ballots. Orange: minus the change in Democratic active-registration share. ΔG = ΔS − ΔP.*

## 4. Democratic share of ballots and P, population order

![Democratic share of ballots and Democratic registration share by county](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_Stacked_Share_and_Registration_by_Population.png)

*Bars: Democratic share of ballots, with the 2026 gain (or drop) stacked on top. Markers: P in 2022 and 2026.*

## 5. Forward fit: NV-only constants

![G against P, 2022 and 2026, with fitted lines](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_Forward_Fit_G_vs_P_2022_2026.png)

*All-county and narrowed least-squares lines. Black outline = narrowed-out counties (Clark, Lincoln, Esmeralda).*

## 6. ΔG vs ΔP

![ΔG against the registration-share change](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_DeltaG_vs_DeltaP_Scatter.png)

*P fell in every county. Counties above the dotted line had a rise in S.*

## 7. Residual step and implied extra votes

![Residual and implied extra votes by county](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_Residual_and_Implied_Votes_by_Population.png)

*Top: residual = ΔG − |ΔP| (all 17 counties are loss counties). Bottom: implied extra votes (symmetric log scale).*

## 8. Over-ballot check

![Ballots against governor votes and against registration](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_Overballot_Check_by_Population.png)

*Left: ballots minus all governor votes (incl. None of These Candidates), as a share of ballots. Right: ballots as a share of 11/1 active registration. No county crosses either line.*

## Data behind the charts

- County table: [https://github.com/mbenson8989/Nevada-Election-Analysis/blob/main/data/NV_Governor_2022_2026_DeltaG_by_County.csv](https://github.com/mbenson8989/Nevada-Election-Analysis/blob/main/data/NV_Governor_2022_2026_DeltaG_by_County.csv)
- Fits, narrowed fits, floor and ceiling, over-ballot checks: [https://github.com/mbenson8989/Nevada-Election-Analysis/blob/main/data/NV_results_summary.json](https://github.com/mbenson8989/Nevada-Election-Analysis/blob/main/data/NV_results_summary.json)
- Verification (both passes, figure by figure): [https://github.com/mbenson8989/Nevada-Election-Analysis/tree/main/verification](https://github.com/mbenson8989/Nevada-Election-Analysis/tree/main/verification)

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Nevada Formula](Locked-Nevada-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
