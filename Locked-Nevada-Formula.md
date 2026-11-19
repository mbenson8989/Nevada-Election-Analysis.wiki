> **\*2026 figures are UNOFFICIAL.** The Nevada Secretary of State (SOS) results site, silverstateelection.nv.gov, labels the Nov 3, 2026 general election results "Unofficial" (data release 90, last updated Nov 13, 2026 5:36 PM CST; pulled Nov 19, 2026). All 17 counties have reported, and the counties completed their canvasses by Nov 13. The statewide canvass by the Nevada Supreme Court is scheduled for Nov 24, 2026, so these pages will need a re-run after it. 2022 figures are the official results canvassed by the Supreme Court on Nov 22, 2022. **P** = Democratic share of ACTIVE registered voters in the SOS "Voter Registration by County & Party" report dated 11/1 of each election year (listed on nvsos.gov under "October 2022" and "October 2026"). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## Nevada fitted equation (final)

```
Nevada equation:  ΔG = +2.38 + 0.92 × (Dem registration-share drop, points)
Four decimals:    ΔG = +2.3834 + 0.9241 × (Dem registration-share drop, points)
```

| Item | Rounded | 4 decimals |
|---|---|---|
| Constant (intercept) | +2.38 | +2.3834 |
| Multiplier (slope) | 0.92 | 0.9241 |
| Intercept standard error | 1.51 | 1.5141 |
| Slope standard error | 0.48 | 0.4752 |
| R² | 0.20 | 0.2013 |

Fitted by ordinary least squares across all 17 counties (n = 17): 2022 to 2026\* governor race, **active** registration (SOS County & Party reports dated 11/1/2022 and 11/01/2026), S denominator = total ballots cast, locked gap formula. Registration-share drop = P 2022 − P 2026, in points. 2026 figures are UNOFFICIAL. Computed separately in Pass A (numpy least squares) and Pass B (closed-form, pure Python); both give the same values.

**What it means:** across Nevada's counties, each 1-point drop in Democratic registration share goes with about 0.92 points of ΔG, starting from about +2.38 when the share does not fall. The fit explains about 20% of the county-to-county differences in ΔG, and with 17 counties the slope is imprecise (standard error 0.48).

**Worked example: Washoe.** P fell from 31.77 to 28.68, a drop of 3.0915 points. Predicted ΔG = +2.3834 + 0.9241 × 3.0915 = +5.24. Actual ΔG = +6.60\*. Difference from the fitted line (actual − predicted) = +1.36\*. This difference is not the line-11 residual in the template below, which is ΔG minus the registration-share drop (+3.51\* for Washoe).

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast × 100. Ballots cast is the county total turnout (2022: the canvass turnout report; 2026\*: the SOS results site Voter Turnout figure).
- **P** (Democratic registration share) = Democratic ACTIVE registered voters ÷ all ACTIVE registered voters × 100, from the SOS "Voter Registration by County & Party" report dated 11/1 of the election year (the "Active" PDF listed under "October 2022" / "October 2026" on nvsos.gov). Inactive voters are left out of both counts.
- **G** = S − P
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (P2026 − P2022)
- **Reverse step (residual).** Run it only where Democratic active registration fell. Residual = ΔG − |P2026 − P2022|: the vote-share movement left after subtracting the expected loss from the registration-share decline.
- **Solved backward: implied extra votes** = D2026 − (S2022 ÷ 100) × ballots2026
- **Registration-scaled gap** (the Nebraska wiki's "gap in votes" line, for comparison) = D2026 − D2022 × (DemReg2026 ÷ DemReg2022)

### Why these files

- **Registration month.** The SOS posts monthly County & Party reports. The report listed as "October" is dated 11/1 (11/1/2022 and 11/01/2026), one week before the 2022 general and two days before the 2026 general. It is the last report before each election and the same calendar date in both years. The report listed as "November 2022" is dated 11/30/2022, after the election, and no November 2026 report is posted yet, so the 11/1 reports are used for both years.
- **Active, not total.** "Active" is the SOS's own status for voters entitled to vote without further action. The all-status counts (active + inactive) from the TOTAL reports are kept in the data CSV and used in the over-ballot check.
- **None of These Candidates.** Nevada prints this line on every statewide race. It is counted in total governor votes (14,866 in 2022, 16,228 in 2026\*), which is used only in the over-vote check. It is not part of S, since S divides by ballots cast, and it is not counted as a Democratic or Republican vote.

## Blank template

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (county total turnout) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic active registered voters (SOS County & Party report, 11/1) | ______ | ______ |
| 5 | All active registered voters (same report) | ______ | ______ |
| 6 | P = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 |  | ______ |
| 9 | Registration-share change = P 2026 − P 2022 |  | ______ |
| 10 | Did Democratic active registration fall? (line 4: 2026 < 2022) |  | Yes / No |
| 11 | If yes: residual = line 8 − \|line 9\| |  | ______ |
| 12 | Implied extra votes = line 1 (2026) − line 3 (2022) ÷ 100 × line 2 (2026) |  | ______ |
| 13 | Registration-scaled gap = line 1 (2026) − line 1 (2022) × (line 4 2026 ÷ line 4 2022) |  | ______ |
| 14 | Fitted G for this county = m × (line 6 ÷ 100) + b, NV constants for that year | ______ | ______ |
| 15 | Distance from the NV line = line 7 − line 14 | ______ | ______ |

## Worked example: Clark (ceiling county)

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 347,397 | 416,208 |
| 2 | Total ballots cast | 683,687 | 749,358 |
| 3 | S | 50.81 | 55.54 |
| 4 | Democratic active registered voters | 467,644 | 454,038 |
| 5 | All active registered voters | 1,318,389 | 1,528,360 |
| 6 | P | 35.47 | 29.71 |
| 7 | G | +15.34 | +25.83 |
| 8 | ΔG |  | +10.49 |
| 9 | Registration-share change |  | −5.76 |
| 10 | Democratic active registration fell? |  | Yes (467,644 to 454,038) |
| 11 | Residual |  | +4.73 |
| 12 | Implied extra votes |  | +35,442 |
| 13 | Registration-scaled gap |  | +78,918 |
| 14 | Fitted G | +17.74 | +24.77 |
| 15 | Distance from the NV line | −2.40 | +1.06 |

## NV-only constants (forward fit)

The forward surplus equation is fit by least squares across all 17 Nevada counties, each county weighted equally: **G = m × (P ÷ 100) + b**. It uses Nevada data only. No other state's constant is reused.

| Fit | n | m (SE) | b (SE) | R² | Residual SE | Within ±1 / ±2 / ±3 pts | Median abs. residual |
|---|---|---|---|---|---|---|---|
| 2022, all counties | 17 | +55.62 (7.47) | −1.99 (1.43) | 0.787 | 2.33 | 29% / 53% / 82% | 1.96 |
| 2026\*, all counties | 17 | +78.59 (9.17) | +1.43 (1.48) | 0.830 | 2.61 | 35% / 71% / 82% | 1.49 |
| 2022, narrowed | 14 | +60.25 (9.49) | −2.39 (1.74) | 0.771 | 2.23 | 36% / 71% / 86% | 1.60 |
| 2026\*, narrowed | 14 | +76.91 (8.52) | +1.62 (1.33) | 0.872 | 1.85 | 43% / 79% / 93% | 1.27 |
| 2022, ballot-weighted | 17 | +34.79 (5.43) | +3.57 (1.79) | 0.732 | 3.51 | 29% / 41% / 65% | 2.07 |
| 2026\*, ballot-weighted | 17 | +80.09 (4.61) | +1.69 (1.30) | 0.953 | 2.66 | 35% / 59% / 82% | 1.24 |
| 2022 + 2026\* pooled | 34 | +56.44 (10.18) | +1.26 (1.80) | 0.490 | 4.38 | 12% / 24% / 47% | 3.46 |

**The locked NV constants are the all-county fits: 2022 m = +55.62, b = −1.99; 2026\* m = +78.59, b = +1.43.** Narrowed fits leave out Clark, Lincoln, Esmeralda (see [Floor and Ceiling Counties](Floor-and-Ceiling#counties-narrowed-out-of-the-fit)).

- **2026\* line vs 2022 line.** In a pooled model with year terms, the slope changes by +22.97 (p = 0.06) and the intercept by +3.41 (p = 0.11). Neither change is significant at the 5% level with 17 counties.
- **What m means.** G already contains −P, so m = −100 would mean S does not move with P at all, and m = 0 would mean S moves point for point with P. Nevada's m of about 56 (2022) and 79 (2026\*) means S rises roughly 1.6 to 1.8 points for each point of Democratic registration share across counties. It is not an "injection multiplier."
- **Intercepts.** Neither b is distinguishable from zero (2022 95% interval −5.03 to +1.05; 2026\* −1.73 to +4.58).

## Rules for using this formula

1. **Use active registration from the same-date report in both years.** Nevada's are the 11/1 County & Party reports.
2. **If a county lost Democratic active registrants, run the residual step.** In Nevada that is all 17 counties. There are no non-loss counties.
3. **The starting point is different in every state.** Nevada's constants come from Nevada's own 17 counties. Two counties (Clark and Washoe) cast 86.8% of 2026\* ballots, so the equal-weight fit is driven by the 15 smaller counties.
4. **Always pull out the ceiling and floor counties.** In Nevada the ceiling county is Clark (+10.49), and the lowest ΔG is Lincoln (+1.45). The floor (most Republican baseline) is Eureka, Esmeralda, Lincoln, Lander, Elko. See [Floor and Ceiling Counties](Floor-and-Ceiling).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):

- **Ceiling counties**: the five largest ΔG (Clark, Esmeralda, White Pine, Elko, Washoe).
- **Floor counties**: the most Republican baseline, the five lowest 2022 P (Eureka, Esmeralda, Lincoln, Lander, Elko).
- **Non-loss counties**: no drop in Democratic active registration. Nevada has none.
- **Narrowed-out counties**: counties that distort the fit (Clark, Lincoln, Esmeralda).

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
