---
layout: default
title: Zhou Zirou | CISC7204 Coursework Portfolio
---

# Zhou Zirou

This portfolio presents my CISC7204 Data Science and Data Visualization coursework, including Python programming, exploratory data analysis, statistical reasoning, data visualization, interactive mapping, and machine-learning evaluation.

**Technical skills:** Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, Bokeh, Folium, scikit-learn, Jupyter, Git, GitHub, and reproducible reporting.

## Featured project: Hotel booking cancellation prediction

**Research question:** Can booking-time information predict hotel cancellations reliably under grouped evaluation, and how well does the model transfer to a second dataset?

![Monthly and segment cancellation patterns](assets/hotel-cancellation-by-month.png)

The analysis compares cancellation patterns across arrival months and market segments, then evaluates several machine-learning models using a frozen, reproducible protocol.

![Hold-out model comparison](assets/hotel-model-comparison.png)

The selected forest model reached an internal hold-out F1 score of **0.7918** and ROC-AUC of **0.9289**. On the external dataset, performance fell to F1 **0.5706** and ROC-AUC **0.6759**, showing that transferability must be checked rather than assumed.

![Internal and external evaluation](assets/hotel-internal-external.png)

**Main limitation:** the two datasets differ in field definitions, sampling context, and label semantics. The results support a transfer stress test, not a causal or deployment claim.

**Status:** Completed

**Project repository:** [Open the hotel cancellation project](https://github.com/inumakiiii/data-science-project/tree/main/CISC7204-coursework/final-project/hotel_cancellation)

## Coursework archive

The complete archive is organized in the [`CISC7204-coursework`](https://github.com/inumakiiii/data-science-project/tree/main/CISC7204-coursework) folder:

- SugEx 01–04 and 06–10
- EDA 01–05
- Assignment 01
- Assignment 02
- Team 04 final project

**Coursework repository:** [View all notebooks, data, figures, and documentation](https://github.com/inumakiiii/data-science-project/tree/main/CISC7204-coursework)

## Reflection

My coursework shows my development from basic Python programming and data cleaning to exploratory analysis, visualization, interactive mapping, and machine-learning evaluation. The notebooks document how I transformed raw data, checked assumptions, created charts, and communicated results. The final team project focuses on predicting hotel booking cancellations with group-aware splitting, model comparison, threshold selection, bootstrap intervals, sensitivity analysis, and external evaluation. The main model achieved strong internal performance, but its lower external performance demonstrated the importance of dataset shift, label definitions, and transferability. This experience also showed me that a high score does not automatically imply causal insight or operational readiness. In future work, I will improve the organization of each project page, provide shorter summaries of the research question and limitation, document data licences and provenance more consistently, and improve accessibility for charts and notebooks. I would also investigate calibration, cost-sensitive evaluation, and the effects of different booking populations before making any practical recommendation.

## Privacy and reproducibility

The public archive excludes passwords, API keys, local environments, IDE caches, and restricted personal records. Each project includes its own source, method, limitation, and reproduction information where available.
