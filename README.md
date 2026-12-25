# 2027 US Nursing, CNA & Healthcare Minimum Wage Dataset (50 States + DC)

Verified statutory minimum wages taking effect January 1, 2027 and mid-2027 across all 50 US states and DC, paired with healthcare-specific wage floors (California SB 525 up to $25.00/hr and New York PHL 3614-f Home Care Aides at $19.00-$20.00/hr) and BLS OEWS May 2025 CNA, HHA, LPN, and RN wage quartiles.

- **Interactive Pay-Floor Checker (all 51 states):** [nursingjobs.now/nursing-minimum-wage-2027](https://nursingjobs.now/nursing-minimum-wage-2027?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027)
- **Live Web Table (GitHub Pages):** [founden-bot.github.io/us-nursing-minimum-wage-2027](https://founden-bot.github.io/us-nursing-minimum-wage-2027/)
- **AI Agent / MCP Tool (`check_2027_nursing_pay_floor`):** `https://nursingjobs.now/api/mcp` ([docs](https://nursingjobs.now/data?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027#mcp))
- **Verified Date:** 2026-12-25 | **BLS Benchmark:** OEWS May 2025 | **License:** CC BY 4.0

## Files in this dataset

- [`data/us-nursing-minimum-wage-2027.csv`](data/us-nursing-minimum-wage-2027.csv) (51 rows: statutory 2026 vs Jan 1, 2027 rates, healthcare top floors, CNA/HHA/LPN/RN quartiles, official labor agency source URLs)
- [`data/us-nursing-minimum-wage-2027.json`](data/us-nursing-minimum-wage-2027.json) (full structured JSON including all California SB 525 and New York Home Care Aide facility tiers)

## 17 States Raising Statutory Wage Floors on January 1, 2027

Sixteen states raise their general statewide minimum wage on January 1, 2027, and New York raises its statutory Home Care Aide minimum wage (PHL 3614-f) to $20.00/hr downstate and $19.00/hr upstate.

| State | 2026 General | Jan 1, 2027 | Healthcare Top Floor | BLS CNA Median | BLS LPN Median | State Checker |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| California | $16.90 | $17.40 | $25.00 (SB 525) |  |  | [Check CA](https://nursingjobs.now/nursing-minimum-wage-2027/california?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| New York | $16.00 | $16.00 | $20.00 (Home Care) |  |  | [Check NY](https://nursingjobs.now/nursing-minimum-wage-2027/new-york?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Washington | $17.13 | $17.73 | $17.73 |  |  | [Check WA](https://nursingjobs.now/nursing-minimum-wage-2027/washington?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Connecticut | $16.94 | $17.48 | $17.48 |  |  | [Check CT](https://nursingjobs.now/nursing-minimum-wage-2027/connecticut?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Rhode Island | $16.00 | $17.00 | $17.00 |  |  | [Check RI](https://nursingjobs.now/nursing-minimum-wage-2027/rhode-island?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| New Jersey | $15.92 | $16.48 | $16.48 |  |  | [Check NJ](https://nursingjobs.now/nursing-minimum-wage-2027/new-jersey?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Colorado | $15.16 | $15.71 | $15.71 |  |  | [Check CO](https://nursingjobs.now/nursing-minimum-wage-2027/colorado?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Maine | $15.10 | $15.70 | $15.70 |  |  | [Check ME](https://nursingjobs.now/nursing-minimum-wage-2027/maine?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Arizona | $15.15 | $15.65 | $15.65 |  |  | [Check AZ](https://nursingjobs.now/nursing-minimum-wage-2027/arizona?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Nebraska | $15.00 | $15.26 | $15.26 |  |  | [Check NE](https://nursingjobs.now/nursing-minimum-wage-2027/nebraska?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Michigan | $13.73 | $15.00 | $15.00 |  |  | [Check MI](https://nursingjobs.now/nursing-minimum-wage-2027/michigan?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Vermont | $14.42 | $14.91 | $14.91 |  |  | [Check VT](https://nursingjobs.now/nursing-minimum-wage-2027/vermont?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Virginia | $12.77 | $13.75 | $13.75 |  |  | [Check VA](https://nursingjobs.now/nursing-minimum-wage-2027/virginia?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| South Dakota | $11.85 | $12.30 | $12.30 |  |  | [Check SD](https://nursingjobs.now/nursing-minimum-wage-2027/south-dakota?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Minnesota | $11.41 | $11.87 | $11.87 |  |  | [Check MN](https://nursingjobs.now/nursing-minimum-wage-2027/minnesota?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Ohio | $11.00 | $11.40 | $11.40 |  |  | [Check OH](https://nursingjobs.now/nursing-minimum-wage-2027/ohio?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |
| Montana | $10.85 | $11.20 | $11.20 |  |  | [Check MT](https://nursingjobs.now/nursing-minimum-wage-2027/montana?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) |

## California SB 525 Healthcare Minimum Wage Tiers (Labor Code 1182.14)

| Facility Tier | Current Floor | Effective | Next Scheduled Step |
| --- | ---: | --- | --- |
| Large health systems (10,000+ FTE), dialysis clinics & counties >5M pop. | $25.00/hr | 2026-07-01 | Annual CPI indexing begins January 1, 2028 |
| Other covered private hospitals, acute/psych facilities & large medical groups | $23.00/hr | 2026-07-01 | Rises to $25.00/hr on July 1, 2028 |
| Community health clinics, rural health clinics & intermittent clinics | $22.00/hr | 2026-07-01 | Rises to $25.00/hr on July 1, 2027 |
| Qualifying safety-net hospitals & small-county facilities | $19.28/hr | 2026-07-01 | Annual 3.5% step-ups toward $25.00/hr by 2033 |

## New York Home Care Aide Minimum Wage (PHL 3614-f, Effective Jan 1, 2027)

| Region | Jan 1, 2027 Floor | Effective | Notes |
| --- | ---: | --- | --- |
| Home care aides (NYC, Long Island & Westchester) | $20.00/hr | 2027-01-01 | Up from $19.65/hr in 2026; Medicaid cases also require Wage Parity supplemental benefits |
| Home care aides (Remainder of New York State) | $19.00/hr | 2027-01-01 | Up from $18.65/hr in 2026 |
| General healthcare / hospital minimum (NYC, Long Island & Westchester) | $17.00/hr | 2026-01-01 | General indexed updates subject to state statutory triggers |

## Mid-2027 Scheduled Increases (July 1 & September 30, 2027)

- **Alaska:** Scheduled to rise from $14.00 to $15.00/hr on July 1, 2027 under Ballot Measure 1. ([Alaska checker](https://nursingjobs.now/nursing-minimum-wage-2027/alaska?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **California:** SB 525 Tier 3 community and rural clinics rise from $22.00 to $25.00/hr on July 1, 2027. ([California checker](https://nursingjobs.now/nursing-minimum-wage-2027/california?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **District of Columbia:** Scheduled CPI adjustment takes effect July 1, 2027 (above the $18.40/hr baseline). ([District of Columbia checker](https://nursingjobs.now/nursing-minimum-wage-2027/district-of-columbia?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **Florida:** Annual CPI indexing begins September 30, 2027 after reaching $15.00/hr in September 2026. ([Florida checker](https://nursingjobs.now/nursing-minimum-wage-2027/florida?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **Hawaii:** Remains $16.00/hr through 2027; scheduled to reach $18.00/hr on January 1, 2028. ([Hawaii checker](https://nursingjobs.now/nursing-minimum-wage-2027/hawaii?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **Michigan:** Largest January 1, 2027 state increase (+$1.27/hr), lifting Michigan to $15.00/hr. ([Michigan checker](https://nursingjobs.now/nursing-minimum-wage-2027/michigan?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **New York:** General minimum wage holds at $17.00 downstate / $16.00 upstate, while Home Care Aides rise +$0.35/hr on January 1, 2027. ([New York checker](https://nursingjobs.now/nursing-minimum-wage-2027/new-york?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))
- **Oregon:** BOLI regional tiers update July 1, 2027 (announced by April 30). Current tiers: Portland Metro $16.80, Standard $15.55, Nonurban $14.55. ([Oregon checker](https://nursingjobs.now/nursing-minimum-wage-2027/oregon?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027))

## Citation & Reuse

Published by [NursingJobs.Now](https://nursingjobs.now/?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) under CC BY 4.0. Please link back to [https://nursingjobs.now/nursing-minimum-wage-2027](https://nursingjobs.now/nursing-minimum-wage-2027?utm_source=github&utm_medium=open-dataset&utm_campaign=minimum-wage-2027) when citing or redistributing this dataset.
