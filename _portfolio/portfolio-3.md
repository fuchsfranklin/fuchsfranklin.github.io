---
title: "Pediatric Traumatic Brain Injury (TBI) Mortality Prediction Web-Application"
excerpt: "This pediatric TBI prediction web-application is part of my honors thesis on imbalanced outcome pediatric patient mortality classification, where the best-performing C5.0 decision tree classifier trained on Synthetic Minority Over-sampling TEchnique (SMOTE) subsampled data is the predictive model implemented here. The clinicians we spoke with suggested two uses: cases where a clinician can't make a diagnosis, and as an indirect aid for giving parents or guardians a rough survival estimate. I kept the app simple, fast, and portable on purpose."
collection: portfolio
project_year: 2020
---
<br />
[<i class="fa fa-fw fa-link" aria-hidden="true"></i>](https://franklinfuchs.shinyapps.io/Pediatric-TBI-Prediction-Application/) Deployed Web-Application (the 2020 version)

<i class="fa fa-fw fa-code" aria-hidden="true"></i> The code repository is private, because the model was trained on National Trauma Data Bank records, which can't be shared publicly. Its probabilities come from a model trained on SMOTE-balanced data, so they run higher than the real death rate of about 2%.

## Project Overview

###### _(R and Shiny-based Programming Project)_

This pediatric TBI prediction web-application is part of my honors thesis on imbalanced outcome pediatric patient mortality classification, where the best-performing C5.0 decision tree classifier trained on Synthetic Minority Over-sampling TEchnique (SMOTE) subsampled data is the predictive model implemented here. The clinicians we spoke with suggested two uses: cases where a clinician can't make a diagnosis, and as an indirect aid for giving parents or guardians a rough survival estimate. I kept the app simple, fast, and portable on purpose.


