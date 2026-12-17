---
title: "Exploratory COVID-19 Modeling, and What Didn't Survive an Audit"
excerpt: "Three questions asked of the Our World in Data COVID-19 dataset: can ICU load be predicted a week ahead, can we tell on a strict-restriction day whether cases will rise over the next two weeks anyway, and how long a policy change takes to show up in the data. When I re-audited it in November 2026, two of the three original headline numbers didn't hold up. The 0.97 AUC came from target leakage; the rebuilt, forward-looking model gets 0.86 against 0.77 for a baseline that only uses past case growth."
collection: portfolio
project_year: 2025
---
<br />
[<i class="fa fa-fw fa-code" aria-hidden="true"></i>](https://github.com/fuchsfranklin/Exploratory-Covid-Modeling) GitHub Code Repository

## Project Overview

###### _(Python, scikit-learn and Streamlit-based Project)_

This project asks three questions of the Our World in Data COVID-19 dataset: can ICU load be predicted a week ahead, can we tell on a strict-restriction day whether cases will rise over the next two weeks anyway, and how long a change in policy takes to show up in cases, deaths and the reproduction rate.

When I re-audited it in November 2026, two of the three original headline numbers didn't hold up. The 0.97 AUC for the second question came from target leakage, since the label's own ingredients were also features. The rebuilt model only uses what was known on the day and gets 0.86, against 0.77 for a simple baseline built on past case growth. The ICU model still doesn't beat carrying last week's value forward (MAE 0.61 vs 0.52), and the README says so. The policy-lag estimates only agree across methods for the reproduction rate, at about 11 to 12 days.

The repo's changelog has the before-and-after, and every script reruns from a clean environment.
