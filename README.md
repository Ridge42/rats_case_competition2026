# NYC Rat Complaint Analysis 🐀

**2nd Place — Rat Case Competition**

## Overview

Our team analyzed NYC 311 rodent complaints to investigate where rat problems were most concentrated, how often reported complaints were confirmed, and what neighborhood characteristics were associated with rat activity.

The goal was to move beyond simply counting complaints and identify areas where the city could more effectively target pest-control resources.

## What I Did

My analysis focused on:

- Cleaning and classifying NYC 311 rodent complaint data
- Identifying confirmed vs. unconfirmed rat complaints
- Using **DBSCAN clustering** to identify nearby complaints occurring close together in time
- Measuring differences between reported and confirmed rat activity
- Aggregating results by NYC Council District
- Creating interactive **geographic heat maps** of complaint and confirmation rates
- Exploring relationships between rat activity and demographic, housing, and economic characteristics
- Using **LASSO and linear regression** to identify potentially important predictors

## Key Takeaways

The analysis showed that areas with the most reported complaints were not always the areas with the highest rates of confirmed rat activity. Housing and neighborhood characteristics also appeared to be associated with differences in rat activity across districts.

These findings were used to develop recommendations for more targeted, data-driven pest-control efforts.

## Tools

**R:** `tidyverse` · `sf` · `leaflet` · `dbscan` · `glmnet` · `ggplot2`

**Methods:** Spatial Analysis · DBSCAN Clustering · Regression · LASSO · Data Visualization · Exploratory Data Analysis

## Full Analysis

See [`Rats.qmd`](Rats.qmd) for the complete analysis, visualizations, methodology, and findings.
