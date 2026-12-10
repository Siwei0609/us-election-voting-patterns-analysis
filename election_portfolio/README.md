# Beyond the Two-Party System
### An Exploratory Data Analysis of the 2020 U.S. Presidential Election

**Author:** Siwei Wang

## Overview

An exploratory Python analysis of third-party and other voting options across geography, electoral competitiveness and major-party voting patterns. Two source tables contain 32,177 candidate-level records and 4,633 original reporting units; 4,631 reporting units are retained.

## Key findings

- Overall recorded Other vote share: **1.86%** (combined vote counts).
- Competitive reporting units averaged **2.48%**, compared with **1.86%** in less competitive units.
- Democratic-leading and Republican-leading units averaged **2.44%** and **1.87%**, respectively.
- Excluding four extreme observations narrowed both group differences without reversing their ordering.
- Reported and calculated vote totals matched across all retained reporting units; this establishes internal consistency, not external accuracy.

## Workflow

Data validation → multi-key merging → feature engineering → exploratory analysis → visualization → outlier investigation → sensitivity analysis.

## Visualizations

![Recorded state vote shares](visualizations/state_vote_shares.png)

![Electoral competitiveness](visualizations/electoral_competitiveness.png)

![Leading party comparison](visualizations/leading_party_comparison.png)

## Run locally

1. Install dependencies: `pip install -r requirements.txt`
2. Open `election_analysis.ipynb` in Jupyter or VS Code and run all cells. KaggleHub retrieves the data; internet access is required.
3. Alternatively, download and open `election_analysis.html` locally to view the saved report.

## Data and limitations

Source: [2020 US Election Dataset (Kaggle)](https://www.kaggle.com/datasets/unanimad/us-election-2020). Third-party share is shorthand for all recorded voting options other than Biden and Trump. Reporting units differ in size and structure and may overlap; unusual records have not been independently verified. Results are descriptive, not causal, and are not official national or statewide totals. Group averages weight each reporting unit equally.

## Project background

Developed from my individually completed research component of a Data Science group project at Emory University.
