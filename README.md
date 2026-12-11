# Assessing MBTA Subway Reliability

This BA777 team project examines how Boston subway service changed after the MBTA’s 2024 Track Improvement Program. We compare January–June 2023 with January–June 2025 across the Red, Orange, Blue, and Green (B, C, D, and E) lines. We look at trip times, waits between trains, and how uneven service affects riders.

## Project Report and Visualizations

- [Final project report and analysis notebook](./Assessing-MBTA-Subway-Reliability.ipynb)
- [Google Colab version](https://colab.research.google.com/drive/1XIfLT5cCJ37RIz1EuX9dyR7LI9mFhAfh?usp=sharing)
- [Tableau dashboard](https://public.tableau.com/app/profile/fan.yu.chiu8158/viz/A09-MBTA-Dashboard-v7_17967820400150/1_Howreliabilitychanged)
- [Interactive data story](https://mbta-subway-reliability-a09.vercel.app/)

## Key Findings

- **Red, Orange, and Blue trips got faster.** On matched Red Line segments, the sum of median travel times fell by about 34%. The mean time between Red Line trains fell from 13.19 to 8.02 minutes, a 39% drop when measured consistently across both years.
- **Green Line trips slowed on all four branches.** Travel times rose by about 6.5% in the central subway and 6.7% on branch-only segments. The average time between trains increased on every branch.
- **North Station had the largest estimated rider impact from uneven train spacing.** Among the 58 stations included in the comparison, North Station ranked first at about 240 rider-hours of extra waiting per day in 2025, followed by Copley, Park Street, and Haymarket.

We recommend reviewing reliability across the Green Line, spacing downtown Green Line trains more evenly, improving Orange Line weekend service, and publishing a monthly reliability scorecard with consistent definitions.

## Data and Methods

We used public MBTA travel-time, train departure, and fare-gate records. In BigQuery, we cleaned and combined about 128 million records, matched station-to-station segments across both periods, and rebuilt the 2025 headways using the 2023 definition. We used fare-gate entries to estimate how much time riders lost to uneven train spacing. [MBTA / MassDOT Open Data Portal](https://mbta-massdot.opendata.arcgis.com/)

The before-and-after comparison measures how service changed over time. Schedules, staffing, weather, and ridership may also have contributed to those changes. Fare-gate counts exclude transfers and Green Line surface stops, so the rider-hour estimates are most useful for comparing stations.

## Reproducing the Analysis

Open the notebook to read the report and view its saved results. To rerun the SQL in Google Colab, authenticate with an account that has access to the `a09-b77` BigQuery project and permission to rebuild tables in its `mbta` dataset. Then select **Runtime → Run all**.

## Team

**BA777 · Cohort A · Team A09**

Sanjana Tanna, Chenxi Wu, Xiaoquan Dai, Lujia Shao, and Fan-Yu Chiu.
