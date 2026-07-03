# Traffic Incident Analysis Pipeline

A Python data-analysis pipeline built with Pandas and Matplotlib to identify trends in Florida Department of Transportation (FDOT) crash data — covering fatalities, crashes, and serious injuries across monthly statewide patterns and regional (district-level) breakdowns.

## Overview

This project analyzes FDOT crash data (2017–2020) across three key safety measures — **Fatalities**, **Crashes**, and **Serious Injuries** — to surface two kinds of patterns:

1. **Monthly statewide trends** — how each measure moves month-to-month across years
2. **Regional patterns by FDOT district** — how crash severity varies across Florida's 7 FDOT districts, which a purely statewide view would hide

## Dataset

- **Source:** FDOT crash data, `Crashes_Data.csv`
- **Rows:** 1,152
- **Columns:** `FDOT District`, `Year`, `Month`, `Measure Names`, `Measure Values`
- **Time range:** 2017–2020
- **Districts:** 7 FDOT districts + statewide aggregate

## Pipeline Steps

1. **Load and filter** the raw data to the three measures of interest
2. **Monthly trend analysis** — group statewide data by year/month, plot each measure across years
3. **District-level analysis** — group by FDOT district, compare total crash severity across regions
4. **Insight extraction** — identify highest/lowest districts per measure

## Key Findings

| District | Fatalities | Crashes | Serious Injuries |
|---|---|---|---|
| **5** (highest fatalities & serious injuries) | 1,509 | 193,798 | 7,962 |
| **4** (highest raw crash count) | 1,010 | 219,690 | 5,283 |
| **6** (lowest fatalities) | 517 | 151,590 | 2,961 |

- **District 5** has both the highest total fatalities and the highest serious injuries of any district (2017–2020).
- **District 4** has the highest raw crash count, but only moderate fatalities — pointing to a distinction between crash *frequency* and crash *severity* by region.
- **District 6** stands out with the lowest fatality count, a clear positive outlier.
- These regional differences suggest that safety interventions may be more effective when targeted by district rather than applied uniformly statewide.

## Tech Stack

- Python
- Pandas
- Matplotlib

## Running the Notebook

1. Clone this repository
2. Install dependencies: `pip install pandas matplotlib`
3. Open `Traffic_Incident_Analysis_Pipeline.ipynb` in Jupyter or Google Colab
4. Run all cells (make sure `Crashes_Data.csv` is in the same directory)

## What I Learned

Building this project reinforced how important it is to fully use the dimensions available in a dataset — the district-level breakdown surfaced meaningful regional differences in crash severity that a purely statewide, time-based view would have missed entirely.
