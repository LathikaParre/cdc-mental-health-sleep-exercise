# Mental Health, Sleep, and Exercise Across US Counties

A small data analysis using public CDC data. I looked at whether counties where more adults sleep less or exercise less also have more adults with frequent mental distress.

## Key findings
- Counties with more adults who sleep less tend to have more frequent mental distress (correlation: **0.69**).
- Counties with more adults who don't exercise show a weaker but clear link (correlation: **0.56**).
- Short sleep and no exercise are linked to each other too (0.64), so their effects can't be separated.
- This is a pattern between counties. It does **not** show that sleep or exercise causes mental distress.

## Data
- CDC PLACES, county-level data, 2025 release: https://catalog.data.gov/dataset/places-local-data-for-better-health-county-data-2025-release-e4b8f 
- Measures: frequent mental distress, short sleep, no leisure-time physical activity
- Values are crude prevalence (percent of adults per county)
- **2,956 counties** after removing counties with missing values

## What I did
1. Pulled the data from the CDC's API with Python
2. Filtered to three measures and converted text to numbers
3. Reshaped the table to one row per county
4. Removed counties with missing values
5. Made scatter plots and calculated correlations

## Tools
Python, pandas, matplotlib, requests, Google Colab

## Limits
- A link is not a cause.
- Each data point is a county, not a person.
- The numbers are modeled estimates from the CDC.
- Short sleep data is from 2022. The other measures are from 2023.

## How to view it
Open the notebook in this repository. The charts and results are shown inside it.
