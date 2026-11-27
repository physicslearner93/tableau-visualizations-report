# US Income and Poverty by County: Tableau Visualizations

Where is poverty concentrated in the US, and how closely does it track county median household income?

## Key findings

- Population-weighted poverty is highest in Mississippi (14.5%), Louisiana (14.3%) and New Mexico (14.0%), and lowest in New Hampshire (4.4%). Of the ten highest, all except New Mexico are in the Census South region. For financial services, this points to where credit risk and demand for public assistance are higher.
- Across 3,142 counties, median household income and poverty rate have a correlation of -0.68. Counties with median income under $50,000 average 17.8% poverty. Counties at $100,000 or more average 4.4%.
- The South has the highest regional poverty rate (10.0%, against 8.0% to 8.2% in the other regions). 25.9% of Southern counties have median income under $50,000, against 0.9% in the Northeast.
- 70% of counties (2,197 of 3,142) have median income of at least $45,000 and below $75,000.
- Limits: the data is the ACS 2023 5-year release, so values cover 2019 to 2023. The scatter plot shows association, not cause. Two counties with no income value are left out of the income charts, and Puerto Rico is excluded by default.

## What I did

- Cleaned the county file: trimmed a leading space in every state name so Tableau could map it, and set two hyphen income values to empty.
- Added a Census region field and a "people in poverty" field, so state and regional rates are weighted by population instead of averaging county rates.
- Built a filled map, a scatter plot with an exponential trend line, and a dashboard with a histogram and a sorted bar chart. Clicking a region bar filters the histogram.
- Used a single-hue palette for the map and Tableau's Color Blind palette for the region colors.
- Revised after feedback: replaced a logarithmic trend line that dropped below 0%, used one overall trend line instead of one per region, zoomed the map to the contiguous states and added value labels.
- Published the workbook on [Tableau Public](https://public.tableau.com/app/profile/ayobami.olanrewaju/viz/USIncomeandPovertybyCounty2023/PovertybyState) and wrote the report.

## Tools

Tableau Public. Data: US Census American Community Survey 2023 5-year estimates, county level.

## Files

| File | What it is |
|---|---|
| `Ayobami_Olanrewaju_Tableau_Visualizations_Report.pdf` | Report: data preparation, three visualizations, design choices, changes made after feedback |
| `NOTICE.md` | Terms of use |
