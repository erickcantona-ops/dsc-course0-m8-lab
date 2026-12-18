# Jet Airline Safety: Aviation Accident Analysis (1983-2023)

## Overview
This project analyses NTSB aviation accident data to help an aircraft insurer identify airplane makes with a low rate of total destruction and a low likelihood of fatal or serious injury in an accident.

**Scope:** professionally built (non-amateur) airplanes, accidents from 1983 onwards, "Accident" investigations only (incident reports excluded because their damage data is mostly missing). Small (<20 occupants) and larger (>=20 occupants) aircraft are analysed separately.

## Files
- `Aviation_Accidents_Cleaning.ipynb`: cleaning, filtering, duplicate-make merging, derived columns
- `Aviation_Accidents_Data_Analysis.ipynb`: analysis and recommendations
- `data/`: raw and cleaned data

## Method
- Filtered to airplanes, non-amateur builds, 1983+, accidents only
- Merged duplicate manufacturer spellings (e.g. Cub Crafters, Aviat, Diamond) before applying a minimum-sample threshold
- Metrics: share of accidents where the aircraft was destroyed, and mean fraction of occupants fatally or seriously injured
- Two contributing factors examined: weather conditions (IMC vs VMC) and phase of flight

## Key findings
![Lowest mean fatal/serious injury fraction by make](injury_fraction_by_make.png)

- **Larger aircraft:** Bombardier, Saab, McDonnell Douglas and Embraer show the lowest destruction and injury rates. Boeing and Airbus have the largest samples and moderate rates, so their estimates are the most reliable.
- **Small aircraft:** makes with large samples, such as Maule and Aviat, have destruction rates under about 10%. Several makes with very low rates have few events, so those results are less certain.
- Accidents in poor weather (IMC) and during certain flight phases are associated with worse outcomes (see the analysis notebook).

## Limitations
- Small/large is defined by occupants on the flight, not aircraft size, so some large aircraft (e.g. freighters) appear in the small group.
- About 1.5% of accidents have unknown damage and are excluded from destruction rates.
- Findings are observational. Makes differ in how they are used (e.g. crop-dusting vs passenger flying), so rates are not purely a measure of aircraft safety.
- Rankings for makes with few events are uncertain and should not be over-interpreted.# Aviation Accident Analysis

