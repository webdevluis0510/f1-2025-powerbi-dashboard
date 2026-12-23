# F1 2025 Season Dashboard (Power BI)

An interactive three-page Power BI dashboard of the 2025 Formula 1 season. It shows how the drivers' championship unfolded round by round, how the ten constructors finished, and how each driver compared with their teammate. The data is pulled from the FastF1 API with Python and shaped into one table that Power BI reads.

## Preview

**Page 1: Driver Championship Progression**

![Page 1, championship progression for NOR, VER and PIA](images/page1_championship_progression.png)

**Page 2: Constructors Standings**

![Page 2, constructor standings](images/page2_constructors_standings.png)

**Page 3: Teammate Head-to-Head (GAS selected)**

![Page 3, GAS against both of his 2025 teammates](images/page3_teammate_head_to_head.png)

## What the dashboard shows

**Page 1, Driver Championship Progression.** A line chart of cumulative championship points after each round. The line only rises or stays flat, depending on whether a driver scored. A slicer on the left lets you select one or many drivers, so you can compare a title fight or any rivalry. Each driver has their own color, and the end of each line is labeled with the driver.

**Page 2, Constructors Standings.** A bar chart of each team's final points, built from the points of every driver who scored for that team. Bars use team colors. Two dashed lines mark the cutoffs I chose: backmarker (under 50 points), midfield (50 to 299) and top (300 and above).

**Page 3, Teammate Head-to-Head.** A 100% stacked bar chart. Select one driver and each bar shows, for one teammate, the share of races in which the selected driver finished Ahead, Behind, or in a No contest. The bar belongs to the selected driver, and the axis label names the opponent and the number of races shared, for example "COL · 18 races". Only races are counted here, not sprints.

Final results shown in the dashboard: Norris 423, Verstappen 421, Piastri 410 in the drivers' championship, and McLaren 833, Mercedes 469, Red Bull 451, Ferrari 398 at the top of the constructors' standings.

## Data

Source: [FastF1](https://docs.fastf1.dev/), session results for all 24 races and all 6 sprint sessions of 2025.

The final table has **599 rows and 14 columns**: 479 race rows and 120 sprint rows, one row per driver per session.

| Column | Meaning |
| --- | --- |
| Abbreviation | Three-letter driver code |
| TeamName | Team the driver raced for in that session |
| Position | Finishing position in that session |
| Points | Points scored in that session |
| RoundNumber | Round of the season (1 to 24) |
| EventName | Grand Prix name |
| SessionType | Race or sprint |
| SessionOrder | Orders the sessions inside a weekend, sprint before race |
| CumulativePoints | Driver's running points total after that session |
| Teammate | Teammate's code in that session |
| TeammatePosition | Teammate's finishing position in that session |
| HeadToHead | Ahead, Behind, No contest, No teammate, or Sprint |
| HadRetirement | True if at least one of the pair retired (in the data, not shown in a visual) |
| PairLabel | Page 3 axis label: teammate plus number of shared races |

## How it was built

1. **Notebook (`notebooks/f1_2025_season_data.ipynb`).** Loops over the 24 races and 6 sprints, loads each session with FastF1, and stacks the results into one table. It then adds the running points total, the teammate columns, the head-to-head result and the axis label, and exports a CSV. The FastF1 cache is kept outside OneDrive to avoid sync problems.
2. **CSV (`data/f1_2025_season_results.csv`).** The single table that Power BI reads.
3. **Power BI.** Power Query loads the CSV and sets the column types. The three pages are built on that one table.

## Head-to-head rules

Each race row is compared with the teammate's row in the same race:

| Situation | Result |
| --- | --- |
| Both classified (this includes a driver who retired but covered enough distance to be classified) | The lower finishing position is Ahead |
| One classified, one retired and not classified | The classified driver is Ahead |
| Either driver disqualified or did not start | No contest |
| Neither driver classified | No contest |

A retirement by one driver does not make a No contest, because the other driver still finished and beat them. Sprint rows are labeled "Sprint" and are filtered out of Page 3. Across the dataset the labels count as: Ahead 229, Behind 229, No contest 20, No teammate 1, Sprint 120 (599 in total). Every pairing appears twice, once from each driver's side, which is why Ahead and Behind match.

## Design decisions

- **One point per round on Page 1.** On a sprint weekend a driver has two rows for the same round (sprint, then race). The chart plots the **Max** of `CumulativePoints` for each round, which returns the post-race running total, and that total already contains the sprint points. Using Sum would add the post-sprint total and the post-race total together and inflate the line.
- **Sum on Page 2.** Team totals use Sum of `Points`, because `Points` is per session and every session should add up.
- **Sprints count toward points.** My first version used races only, and Norris finished on 394 instead of 423 because the sprint points were missing. Adding the 6 sprint sessions fixed it.
- **Drivers who changed teammates.** Some drivers had more than one teammate in 2025. Gasly raced alongside Doohan for 6 races and then Colapinto for 18, and Lawson and Tsunoda swapped seats at round 3. Page 3 handles this by showing one bar per teammate with its own race count.
- **Colors.** Page 1 gives each driver their own color, and Page 2 uses team colors. A note on Page 1 says so. On Page 3, teal is Ahead, rose is Behind and grey is No contest.
- **Tier cutoffs.** The 50 and 300 point lines on Page 2 are my own choice of cutoffs, not an official classification.

## How I checked it

- **Row counts:** 599 rows (479 race, 120 sprint) and 14 columns after export.
- **Point totals per session:** every race sums to 101 points and every sprint to 36.
- **Grand total:** 24 x 101 + 6 x 36 = 2,640, and the dashboard's constructor totals add up to 2,640. This is an arithmetic check, not an external source.
- **Standings:** the top three drivers (Norris 423, Verstappen 421, Piastri 410) and McLaren's total of 833 were compared against the published final 2025 standings.
- **Label counts:** Ahead, Behind, No contest, No teammate and Sprint add up to 599.
- **Team changes:** a `nunique` check on team name per driver found only Lawson and Tsunoda changing teams.
- **Double No contest:** the six races where both teammates were No contest were each traced to a disqualification or a did-not-start.
- **Single-driver No contest outcomes:** all four were checked against formula1.com race reports. Gasly in round 2 was disqualified for a minimum weight breach, Hulkenberg in round 4 was disqualified for excessive skid block wear, Colapinto in round 12 did not start because of a gearbox failure, and Hulkenberg in round 16 did not start because of a hydraulic failure.
- **Spot check:** 8 rows compared against a second results API. It shares an upstream source with FastF1, so I do not count it as independent verification.

## Known limits

- **Single data source.** Everything comes from FastF1. Beyond the checks listed above, finishing classifications were not verified row by row, and I used formula1.com race reports, not the FIA's own documents.
- **FastF1's `Status` is not always right.** For Norris at round 10 (Canada) it says `Finished`, but he stopped on lap 66 of 70 and formula1.com shows him as DNF (classified 18th). The notebook treats any row marked `Finished` that has no finish time as a retirement. Without that rule, `HadRetirement` would be `False` for both McLaren drivers in that race; the head-to-head result (Norris Behind) is the same either way. The rule depends on every real finisher having a finish time, which held for all 30 sessions, and a guard in the notebook stops it if it ever catches any other row.
- **The No contest rule is a judgment call.** A disqualified driver and a driver who did not start are counted as No contest instead of Behind.
- **Retirements are not shown.** `HadRetirement` is in the data but no visual uses it.
- **Page 3 is races only.** Sprint head-to-head results are not displayed.
- **One missing teammate row.** Alonso's round 9 race has no teammate in the source results, so it is labeled "No teammate" and excluded from Page 3.
- **Page 1 starts with all 20 drivers.** Until a selection is made, the chart is hard to read.
- **Paths are absolute.** The notebook writes the CSV, and Power Query reads it, using full paths on my machine (`C:\Dev\...`). To rebuild or refresh anywhere else, update both: the export path in the notebook and the file path under Transform data, Source.

## Repository contents

```
notebooks/f1_2025_season_data.ipynb   notebook that builds the CSV
data/f1_2025_season_results.csv       the table Power BI reads
f1_2025_dashboard.pbix                Power BI report
images/                               README screenshots
```

To explore the dashboard, open the `.pbix` file in Power BI Desktop. To rebuild the data, run the notebook (Python 3 with `fastf1`, `pandas` and Jupyter), which needs an internet connection the first time because FastF1 downloads session data.

## What I would do next

- Run an Excel analysis of the same season, with the numbers in an organized workbook and a short written brief.
- Show retirements on Page 3.
- Add sprint head-to-head results.

## Who did what

- **The Python notebook was mostly curated by Claude** (Anthropic's AI assistant). That includes the teammate and head-to-head logic, the checks, and the fix for the FastF1 `Status` problem described under Known limits. I ran it and used its output, but I did not write most of the code myself.
- **I built the Power BI dashboard.** Loading the data in Power Query, the three pages, the visuals, the colors and the layout are my work.
- **I'm brushing up my Python.** I took a long break from Python and I'm rusty, so I'm starting with small practice projects to get the concepts back. After that I want to build projects from the ground up myself, so I can understand and eventually write a notebook like this on my own.

## Author

Luis. [GitHub](https://github.com/webdevluis0510) | [LinkedIn](https://www.linkedin.com/in/luislaboy)
