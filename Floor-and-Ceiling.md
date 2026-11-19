> **\*2026 figures are UNOFFICIAL.** The Nevada Secretary of State (SOS) results site, silverstateelection.nv.gov, labels the Nov 3, 2026 general election results "Unofficial" (data release 90, last updated Nov 13, 2026 5:36 PM CST; pulled Nov 19, 2026). All 17 counties have reported, and the counties completed their canvasses by Nov 13. The statewide canvass by the Nevada Supreme Court is scheduled for Nov 24, 2026, so these pages will need a re-run after it. 2022 figures are the official results canvassed by the Supreme Court on Nov 22, 2022. **P** = Democratic share of ACTIVE registered voters in the SOS "Voter Registration by County & Party" report dated 11/1 of each election year (listed on nvsos.gov under "October 2022" and "October 2026"). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## How to read floor and ceiling counties

Look for the pattern at both ends. The ceiling counties have the highest ΔG. The floor counties are the most Republican baseline, where there were the fewest Democrats to move.

- **The ceiling**, the single county with the highest ΔG, is **Clark** at +10.49.
- **The floor by ΔG**, the single county with the lowest ΔG, is **Lincoln** at +1.45. Its S fell 1.65 points while its P fell 3.10.

## Terminology

- **Ceiling counties** are the five largest ΔG: Clark +10.49, Esmeralda +7.77, White Pine +7.55, Elko +7.14, Washoe +6.60. Their ΔS: Clark +4.73, Esmeralda +4.05, White Pine +3.17, Elko +5.75, Washoe +3.51. Their ΔP: Clark −5.76, Esmeralda −3.73, White Pine −4.38, Elko −1.39, Washoe −3.09.
- **Floor counties** are the most Republican baseline: the five lowest 2022 P. Eureka 5.95% (ΔG +1.77), Esmeralda 10.10% (ΔG +7.77), Lincoln 11.35% (ΔG +1.45), Lander 11.43% (ΔG +6.41), Elko 12.35% (ΔG +7.14). Read by 2022 Democratic share of ballots instead, the five lowest are Eureka, Lincoln, Esmeralda, Lander, White Pine. Read by ΔG instead, the five lowest are Lincoln, Eureka, Douglas, Pershing, Churchill.
- **Esmeralda and Elko** are both a floor and a ceiling county: a very low 2022 Democratic registration share and one of the five largest ΔG.
- **Non-loss counties** had no drop in Democratic active registration: none in Nevada.
- **Loss counties** (residual step): all 17.
- **Narrowed-out counties** distort the forward fit and are flagged below: Clark, Lincoln, Esmeralda.

## Ceiling and floor detail

Largest to smallest population.

| County | Group | Population | P 2022 | P 2026\* | S 2022 | S 2026\* | G 2022 | G 2026\* | ΔG | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|---|
| Clark | Ceiling | 2,407,226 | 35.47% | 29.71% | 50.81% | 55.54% | +15.34 | +25.83 | +10.49 | +35,442 |
| Washoe | Ceiling | 509,386 | 31.77% | 28.68% | 48.60% | 52.10% | +16.83 | +23.42 | +6.60 | +7,329 |
| Elko | Floor and ceiling | 54,815 | 12.35% | 10.96% | 18.01% | 23.75% | +5.66 | +12.80 | +7.14 | +878 |
| White Pine | Ceiling | 8,661 | 15.68% | 11.30% | 17.68% | 20.85% | +2.00 | +9.55 | +7.55 | +99 |
| Lander | Floor | 5,872 | 11.43% | 9.45% | 14.22% | 18.64% | +2.78 | +9.19 | +6.41 | +89 |
| Lincoln | Floor | 4,320 | 11.35% | 8.25% | 12.20% | 10.55% | +0.85 | +2.30 | +1.45 | −33 |
| Eureka | Floor | 1,867 | 5.95% | 4.87% | 7.75% | 8.45% | +1.80 | +3.58 | +1.77 | +6 |
| Esmeralda | Floor and ceiling | 729 | 10.10% | 6.37% | 14.07% | 18.11% | +3.97 | +11.74 | +7.77 | +16 |

## Regional constants

Not computed for Nevada. With 17 counties, any regional split leaves groups of one to a few counties (Clark alone cast 67.9% of 2026\* ballots), too few to fit a line. The narrowed fit below is the robustness check instead.

## Counties narrowed out of the fit

Rule: Cook's distance > 4/n (0.235) or |externally studentized residual| > 2.5, in either year's fit.

| County | P 2022 | P 2026\* | G 2022 | G 2026\* | Cook's D 2022 | Cook's D 2026\* | Studentized residual 2022 | Studentized residual 2026\* | Distance from line 2022 | Distance from line 2026\* |
|---|---|---|---|---|---|---|---|---|---|---|
| Clark | 35.47% | 29.71% | +15.34 | +25.83 | 0.555 | 0.065 | −1.36 | +0.49 | −2.40 | +1.06 |
| Lincoln | 11.35% | 8.25% | +0.85 | +2.30 | 0.135 | 0.316 | −1.66 | −2.72 | −3.47 | −5.60 |
| Esmeralda | 10.10% | 6.37% | +3.97 | +11.74 | 0.002 | 0.403 | +0.15 | +2.58 | +0.34 | +5.31 |

Narrowing changes the constants little. 2022 goes from m +55.62, b −1.99 to m +60.25, b −2.39. 2026\* goes from m +78.59, b +1.43 to m +76.91, b +1.62. Clark is flagged for leverage (the highest P in 2022), not for a large miss. The narrowed counties stay in every table; they are only left out of the narrowed fits.

## Over-ballot check

| Check | 2022 | 2026\* |
|---|---|---|
| Counties where Dem + Rep governor votes > ballots cast | 0 | 0 |
| Counties where all governor votes (incl. None of These Candidates) > ballots cast | 0 | 0 |
| Counties where ballots cast > active registered voters (11/1 report) | 0 | 0 |
| Counties where ballots cast > all registered voters, active + inactive (11/1 report) | 0 | 0 |
| Counties where ballots cast > registered voters in that election's turnout report | 0 | 0 |
| Smallest margin, ballots − (Dem + Rep) | Eureka, 45 votes | Esmeralda, 35 votes |
| Smallest margin, ballots − all governor votes | Esmeralda, 2 votes | Esmeralda, 2 votes |
| Highest turnout of active registration (11/1 report) | Lincoln, 75.80% | Douglas, 69.71% |
| Ballots with no governor vote, county median (range) | 0.35% (0.16% to 0.67%) | 0.41% (0.26% to 0.70%) |
| None of These Candidates, share of all governor votes (statewide) | 1.46% | 1.48% |

**No over-ballot anomalies in Nevada in either year.** Nevada allows same-day registration, so a county could in principle exceed its 11/1 active count; none did.

## Data sources

| Data | Source | URL |
|---|---|---|
| 2022 general election (official) | NV SOS official 2022 results archive (XML data files), "The Nevada Supreme Court accepted the results of the election on November 22, 2022" | https://www.nvsos.gov/silverstate2022gen/ |
| 2022 general election, signed canvass (Pass B) | "2022 Official General Election Abstract of Votes" (signed canvass, 27 pages) | https://www.nvsos.gov/home/showpublisheddocument/11241/638059319239170000 |
| 2026 general election (UNOFFICIAL) | NV SOS results site, election 2a6d1aef, data release (manifest) sequence 90, generated 2026-11-13 23:36:19 UTC (5:36 PM CST); re-checked unchanged Nov 19, 2026 | https://silverstateelection.nv.gov/ |
| Registration 11/1/2022 (active) | SOS Voter Registration by County & Party, "October 2022", Active PDF | https://www.nvsos.gov/home/showpublisheddocument/11160/638029789387570000 |
| Registration 11/1/2022 (all statuses) | Same report, Total Excel | https://www.nvsos.gov/home/showpublisheddocument/11166/638030049020570000 |
| Registration 11/01/2026 (active) | SOS Voter Registration by County & Party, "October 2026", Active PDF | https://www.nvsos.gov/home/showpublisheddocument/22048/639292191123370000 |
| Registration 11/01/2026 (all statuses) | Same report, Total Excel | https://www.nvsos.gov/home/showpublisheddocument/22054/639292191131070000 |
| 2026 certification status | SOS 2026 Canvass Information page (still shows the June primary canvass on Nov 19); statewide canvass set for Nov 24, 2026 (NRS 293.395) | https://www.nvsos.gov/elections/election-information/2026-election-information/2026-canvass-information |
| County population, July 1, 2025 (sort order only) | U.S. Census Bureau Vintage 2025 estimates | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Nevada Formula](Locked-Nevada-Formula) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
