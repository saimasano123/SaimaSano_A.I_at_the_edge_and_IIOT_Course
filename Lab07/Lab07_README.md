# Lab 07 – IIoT Network Analysis: Age of Information and Reliability Trade-offs

**Course:** ITAI 3377 – AI at the Edge & IIoT Environments  
**Instructor:** Professor Sitaram Ayyagari  
**Semester:** Spring 2026

---

## Assignment Overview

This assignment explored the trade-off between **Age of Information (AoI)** and **Packet Loss Probability (PLP)** in IIoT networks, combining reading a research paper with hands-on machine learning analysis of a simulated IIoT network dataset.

## What Was Required

1. **Read the assigned research paper:**  
   Farag, H., Ali, S. M., & Stefanović, Č. (2023). *On the Analysis of AoI-Reliability Tradeoff in Heterogeneous IIoT Networks.* arXiv:2311.13336

2. **Conceptual Understanding** – Explain AoI in your own words; distinguish between AoI-oriented and deadline-oriented traffic with real-world examples

3. **Data Exploration & Visualization** – Load the `iiot_network_data.csv` dataset using pandas, explore its properties, and create at least three visualizations (scatter plot, box plot, correlation heatmap)

4. **Machine Learning Model** – Train a **Random Forest Regressor** to predict AoI; evaluate with MSE and R² score; analyze feature importances

5. **Analysis & Insights** – Discuss key factors influencing the AoI-PLP trade-off and propose optimization strategies

6. **Bonus** – Implement a TensorFlow neural network to predict both AoI and PLP simultaneously

## Files Included

| File | Description |
|------|-------------|
| `L07_SaimaSano_Notebook_ITAI3377.ipynb` (PDF) | Jupyter Notebook with full analysis |
| `L07_SaimaSano_Report_ITAI3377.docx` | Summary report (max 3 pages) |

## Key Concepts Covered

- Age of Information (AoI) and its importance in IIoT
- Packet Loss Probability (PLP) and reliability metrics
- Exploratory data analysis and visualization with pandas/seaborn
- Random Forest regression for network performance prediction
- Feature importance analysis
- (Bonus) Multi-output neural network with TensorFlow
