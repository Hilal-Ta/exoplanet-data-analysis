# Exoplanet Data Analysis with Python

## Overview

This project explores the properties of confirmed exoplanets using data from the NASA Exoplanet Archive. Python was used to perform data retrieval, cleaning, exploratory data analysis, visualization, and statistical correlation analysis.

## Data Source

- **Source:** NASA Exoplanet Archive
- **Table:** `pscomppars`
- **Records analyzed:** 6,071
- **Main parameters:** Planetary radius, orbital period, and host star effective temperature.

## Tools and Libraries

- Python
- Pandas
- Matplotlib
- Requests
- SciPy

## Analysis

The project includes:

- Retrieving and inspecting exoplanet data.
- Cleaning and filtering missing or invalid values.
- Exploring planetary radius and orbital period distributions.
- Visualizing relationships between planetary radius and orbital period.
- Investigating the relationship between host star temperature and planetary radius.
- Calculating Spearman rank correlation coefficients.

## Key Findings

- Approximately 63.89% of the analyzed exoplanets have radii smaller than 4 Earth radii.
- A weak positive monotonic association was found between orbital period and planetary radius (Spearman's ρ = 0.3034).
- After excluding the top 1% of orbital periods in the filtered analysis, the correlation coefficient was 0.2917.
- A weak positive association was also observed between host star effective temperature and planetary radius (Spearman's ρ = 0.2065).
- Most host star effective temperatures in the dataset fall between 4,000 K and 6,000 K.

## Limitations

The results describe statistical associations and do not establish causal relationships. The dataset may also be affected by observational selection biases. Missing values and extreme observations were handled according to the requirements of individual analyses.

## How to Use

The Jupyter Notebook can be opened and executed using Jupyter Notebook or Google Colab.

## Author

Hilal Taşcı
