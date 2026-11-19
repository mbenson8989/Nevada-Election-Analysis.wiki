> **\*2026 figures are UNOFFICIAL.** The Nevada Secretary of State (SOS) results site, silverstateelection.nv.gov, labels the Nov 3, 2026 general election results "Unofficial" (data release 90, last updated Nov 13, 2026 5:36 PM CST; pulled Nov 19, 2026). All 17 counties have reported, and the counties completed their canvasses by Nov 13. The statewide canvass by the Nevada Supreme Court is scheduled for Nov 24, 2026, so these pages will need a re-run after it. 2022 figures are the official results canvassed by the Supreme Court on Nov 22, 2022. **P** = Democratic share of ACTIVE registered voters in the SOS "Voter Registration by County & Party" report dated 11/1 of each election year (listed on nvsos.gov under "October 2022" and "October 2026"). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels: one county, then the six largest, then the whole state. It is then solved backward for implied extra votes. Denominator: Democratic governor votes ÷ total ballots cast. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Clark County (the ceiling county)

| Step | Value |
|---|---|
| Democratic share of ballots (S) | 50.81% (2022: 347,397 of 683,687) → 55.54% (2026\*: 416,208 of 749,358): **+4.73 points** |
| Democratic active-registration share (P) | 35.47% (467,644 of 1,318,389) → 29.71% (454,038 of 1,528,360): **−5.76 points** |
| ΔG = ΔS − ΔP | 4.73 − (−5.76) = **+10.49 points**, the largest in Nevada |
| Reverse step: ΔG − registration-share loss | 10.49 − 5.76 = **+4.73** (the residual) |
| Implied extra votes | 416,208 − 50.81% × 749,358 = **about +35,442** |
| Registration-scaled gap (Nebraska "gap in votes", for comparison) | 416,208 − 347,397 × (454,038 ÷ 467,644) = about +78,918 |

Clark is the largest county (2,407,226 people, 67.9% of 2026\* ballots) and has the largest ΔG. Its Democratic active registration fell by 13,606 while its active rolls grew by 209,971, so P fell 5.76 points; its S rose 4.73 points.

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | P 2022 | P 2026\* | S 2022 | S 2026\* | ΔS (pts) | ΔP (pts) | ΔG (pts) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|
| Clark | 2,407,226 | 35.47% | 29.71% | 50.81% | 55.54% | +4.73 | −5.76 | +10.49 | +35,442 |
| Washoe | 509,386 | 31.77% | 28.68% | 48.60% | 52.10% | +3.51 | −3.09 | +6.60 | +7,329 |
| Lyon | 65,088 | 16.14% | 13.81% | 25.16% | 28.17% | +3.00 | −2.33 | +5.33 | +738 |
| Carson City | 58,571 | 26.59% | 23.63% | 41.36% | 44.22% | +2.86 | −2.97 | +5.83 | +722 |
| Nye | 57,336 | 17.45% | 14.66% | 27.83% | 28.30% | +0.47 | −2.79 | +3.26 | +101 |
| Elko | 54,815 | 12.35% | 10.96% | 18.01% | 23.75% | +5.75 | −1.39 | +7.14 | +878 |

ΔG is positive in all six. Together they cast 94.7% of 2026\* ballots. All six lost Democratic active registrants, so all six run the residual step below. Douglas, the seventh-largest county, is the only large county where S fell (−0.40).

## Step 3: all 17 counties

| Group | Counties | S 2022 | S 2026\* | P 2022 | P 2026\* | ΔS | ΔP | Pooled ΔG | County median ΔG (range) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 48.45% | 52.91% | 33.46% | 28.51% | +4.46 | −4.96 | +9.42 | +6.21 (+3.26 to +10.49) | +45,210 |
| Other 11 counties | 11 | 25.45% | 26.30% | 16.83% | 14.18% | +0.85 | −2.64 | +3.49 | +4.83 (+1.45 to +7.77) | +408 |
| All Nevada counties | 17 | 47.09% | 51.49% | 32.66% | 27.87% | +4.40 | −4.79 | +9.19 | +5.38 (+1.45 to +10.49) | +45,618 |

- ΔG rose in 17 of 17 counties and fell in 0. The county-level SD of ΔG is 2.50 points, against an SD of ΔS of 2.23.
- **County size.** ΔG against log population: r = 0.40 (p = 0.11), not significant with 17 counties. ΔS: r = 0.31 (p = 0.22); ΔP: r = -0.24 (p = 0.35).

## Residual step: all 17 counties lost Democratic active registrants

| County | Population | Dem active reg 2022 | Dem active reg 2026\* | P change | ΔG | Residual = ΔG − \|ΔP\| | Implied extra votes |
|---|---|---|---|---|---|---|---|
| Clark | 2,407,226 | 467,644 | 454,038 | −5.76 | +10.49 | +4.73 | +35,442 |
| Washoe | 509,386 | 96,628 | 94,573 | −3.09 | +6.60 | +3.51 | +7,329 |
| Lyon | 65,088 | 6,943 | 6,159 | −2.33 | +5.33 | +3.00 | +738 |
| Carson City | 58,571 | 9,957 | 9,452 | −2.97 | +5.83 | +2.86 | +722 |
| Nye | 57,336 | 5,918 | 5,495 | −2.79 | +3.26 | +0.47 | +101 |
| Elko | 54,815 | 3,445 | 3,272 | −1.39 | +7.14 | +5.75 | +878 |
| Douglas | 50,111 | 8,006 | 7,241 | −2.48 | +2.08 | −0.40 | −118 |
| Churchill | 25,851 | 2,115 | 1,976 | −2.12 | +3.22 | +1.10 | +107 |
| Humboldt | 17,267 | 1,323 | 1,196 | −2.02 | +5.38 | +3.36 | +191 |
| White Pine | 8,661 | 820 | 611 | −4.38 | +7.55 | +3.17 | +99 |
| Pershing | 6,421 | 525 | 380 | −3.91 | +2.29 | −1.62 | −28 |
| Lander | 5,872 | 406 | 344 | −1.99 | +6.41 | +4.42 | +89 |
| Mineral | 4,407 | 710 | 547 | −4.62 | +4.83 | +0.21 | +4 |
| Lincoln | 4,320 | 324 | 235 | −3.10 | +1.45 | −1.65 | −33 |
| Storey | 4,260 | 643 | 571 | −2.57 | +5.63 | +3.06 | +75 |
| Eureka | 1,867 | 70 | 62 | −1.08 | +1.77 | +0.70 | +6 |
| Esmeralda | 729 | 63 | 40 | −3.73 | +7.77 | +4.05 | +16 |

Each county's P fell, so each residual equals that county's ΔS. There are no non-loss counties in Nevada.

## Solving backward: implied extra votes (hypothesis)

For each county, implied extra votes = 2026 Democratic votes − (2022 Democratic share of ballots × 2026 ballots). That is how many more Democratic votes the county cast than it would have at its 2022 share on 2026 turnout.

| Measure | Votes |
|---|---|
| Sum of the 17 county figures | +45,618 |
| Statewide, pooled: (51.49% − 47.09%) × 1,103,949 ballots | +48,616 |
| Raw rise in Democratic votes | +86,442 = 48,616 share gain + 37,826 from more ballots at the 2022 share |
| Offset need for the 4.79-point registration-share decline: switched / added votes | 52,874 / 99,203 |
| Same, with a 1-point cushion | 63,914 / 117,707 |
| Same, with a 2-point cushion | 74,953 / 135,542 |
| Comparison: registration-scaled gap (Nebraska "gap in votes"), county sum | +102,048 |

Offset need, as in the Kansas and Iowa pages: switched votes = s × N; added votes = s × N ÷ (1 − p + s), where s is the statewide registration-share decline (plus any cushion), N is 2026\* ballots and p is the 2026\* Democratic share of ballots.

> **Hypothesis label.** Turning the residual into "implied extra votes" and calling them injected, switched or offset votes is a hypothesis the arithmetic cannot test. The same number reflects candidate choice, crossover voting, turnout changes and any other cause. Registered Democrats are not the only people who vote for Democrats.

## What the arithmetic cannot tell you

- **Most of ΔG is the registration change.** Statewide, ΔG +9.19 = ΔS +4.40 + 4.79 from the fall in P. In 10 of 17 counties the registration change is larger than the change in S.
- **ΔG on ΔP across counties:** ΔG = -0.924 × ΔP +2.38 (R² 0.20). The slope is imprecise with 17 counties (SE 0.475).

![ΔS, −ΔP and ΔG for each Nevada county](https://raw.githubusercontent.com/mbenson8989/Nevada-Election-Analysis/main/NV_DeltaG_Components_dS_vs_dP_by_Population.png)

*Blue: ΔS. Orange: −ΔP. Black tick: ΔG. Largest county on the left.*

## Full county table (17 counties, largest to smallest population)

P = Democratic active registered voters ÷ all active registered voters (SOS reports dated 11/1/2022 and 11/01/2026). S = Democratic governor votes ÷ total ballots cast. Every figure here matched in both verification passes. Full CSV: [NV_Governor_2022_2026_DeltaG_by_County.csv](https://github.com/mbenson8989/Nevada-Election-Analysis/blob/main/data/NV_Governor_2022_2026_DeltaG_by_County.csv).

| County | Population 2025 | Dem active reg 2022 | Active reg 2022 | P 2022 | Dem gov 2022 | Ballots 2022 | S 2022 | G 2022 | Dem active reg 2026\* | Active reg 2026\* | P 2026\* | Dem gov 2026\* | Ballots 2026\* | S 2026\* | G 2026\* | ΔG |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Clark | 2,407,226 | 467,644 | 1,318,389 | 35.47 | 347,397 | 683,687 | 50.81 | +15.34 | 454,038 | 1,528,360 | 29.71 | 416,208 | 749,358 | 55.54 | +25.83 | +10.49 |
| Washoe | 509,386 | 96,628 | 304,147 | 31.77 | 94,646 | 194,754 | 48.60 | +16.83 | 94,573 | 329,768 | 28.68 | 108,924 | 209,054 | 52.10 | +23.42 | +6.60 |
| Lyon | 65,088 | 6,943 | 43,017 | 16.14 | 5,960 | 23,684 | 25.16 | +9.02 | 6,159 | 44,589 | 13.81 | 6,926 | 24,589 | 28.17 | +14.35 | +5.33 |
| Carson City | 58,571 | 9,957 | 37,442 | 26.59 | 9,822 | 23,747 | 41.36 | +14.77 | 9,452 | 40,006 | 23.63 | 11,160 | 25,236 | 44.22 | +20.60 | +5.83 |
| Nye | 57,336 | 5,918 | 33,912 | 17.45 | 5,813 | 20,890 | 27.83 | +10.38 | 5,495 | 37,475 | 14.66 | 6,103 | 21,569 | 28.30 | +13.63 | +3.26 |
| Elko | 54,815 | 3,445 | 27,900 | 12.35 | 2,923 | 16,234 | 18.01 | +5.66 | 3,272 | 29,867 | 10.96 | 3,629 | 15,278 | 23.75 | +12.80 | +7.14 |
| Douglas | 50,111 | 8,006 | 40,493 | 19.77 | 9,014 | 29,256 | 30.81 | +11.04 | 7,241 | 41,887 | 17.29 | 8,879 | 29,200 | 30.41 | +13.12 | +2.08 |
| Churchill | 25,851 | 2,115 | 15,546 | 13.60 | 2,223 | 9,896 | 22.46 | +8.86 | 1,976 | 17,212 | 11.48 | 2,301 | 9,766 | 23.56 | +12.08 | +3.22 |
| Humboldt | 17,267 | 1,323 | 9,852 | 13.43 | 1,201 | 6,125 | 19.61 | +6.18 | 1,196 | 10,485 | 11.41 | 1,305 | 5,683 | 22.96 | +11.56 | +5.38 |
| White Pine | 8,661 | 820 | 5,229 | 15.68 | 612 | 3,462 | 17.68 | +2.00 | 611 | 5,406 | 11.30 | 649 | 3,113 | 20.85 | +9.55 | +7.55 |
| Pershing | 6,421 | 525 | 3,196 | 16.43 | 384 | 1,782 | 21.55 | +5.12 | 380 | 3,036 | 12.52 | 344 | 1,726 | 19.93 | +7.41 | +2.29 |
| Lander | 5,872 | 406 | 3,551 | 11.43 | 316 | 2,223 | 14.22 | +2.78 | 344 | 3,642 | 9.45 | 377 | 2,023 | 18.64 | +9.19 | +6.41 |
| Mineral | 4,407 | 710 | 3,104 | 22.87 | 613 | 1,896 | 32.33 | +9.46 | 547 | 2,997 | 18.25 | 558 | 1,715 | 32.54 | +14.28 | +4.83 |
| Lincoln | 4,320 | 324 | 2,855 | 11.35 | 264 | 2,164 | 12.20 | +0.85 | 235 | 2,850 | 8.25 | 209 | 1,981 | 10.55 | +2.30 | +1.45 |
| Storey | 4,260 | 643 | 3,546 | 18.13 | 678 | 2,575 | 26.33 | +8.20 | 571 | 3,670 | 15.56 | 720 | 2,450 | 29.39 | +13.83 | +5.63 |
| Eureka | 1,867 | 70 | 1,177 | 5.95 | 61 | 787 | 7.75 | +1.80 | 62 | 1,273 | 4.87 | 68 | 805 | 8.45 | +3.58 | +1.77 |
| Esmeralda | 729 | 63 | 624 | 10.10 | 64 | 455 | 14.07 | +3.97 | 40 | 628 | 6.37 | 73 | 403 | 18.11 | +11.74 | +7.77 |

---
**Related:** [Home](Home) · [Locked Nevada Formula](Locked-Nevada-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
