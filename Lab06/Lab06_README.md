# Lab 06 – IIoT Time Series Forecasting

**Course:** ITAI 3377 – AI at the Edge & IIoT Environments  
**Instructor:** Professor Sitaram Ayyagari  
**Semester:** Spring 2026

---

## Assignment Overview

This lab applied **time-series forecasting techniques** to real-world IoT sensor data from Kaggle. The goal was to preprocess the data, engineer features, train a forecasting model, and use generative models to augment the dataset.

## What Was Required

1. **Data Preparation** – Download the IoT Temperature Forecasting dataset from Kaggle, handle missing values, outliers, and normalize the data
2. **Model Selection & Training** – Choose either:
   - **Nixtla AutoML** (Python) for automated model selection
   - **Wolfram Language** using `TimeSeriesModelFit` or `FindMachineLearningModel`
3. **Feature Engineering** – Extract at least two custom features relevant to IIoT domain knowledge
4. **Evaluation** – Measure model performance using MAE, MSE, and MASE; perform rolling-origin cross-validation
5. **Generative Modeling** – Apply a **Variational Autoencoder (VAE)** to generate synthetic time-series data and re-train with augmented dataset
6. Submit a PDF report and Jupyter Notebook (or Wolfram Notebook)

## Files Included

| File | Description |
|------|-------------|
| `L06_SaimaSano_ITAI3377.ipynb` | Jupyter Notebook with full implementation |
| `L06_SaimaSano_ITAI3377.pdf` | Lab report (PDF format) |
| `A06_SaimaSano_ITAI3377.docx` | Assignment write-up |

## Key Concepts Covered

- Time-series data preprocessing and feature engineering
- AutoML for forecasting model selection
- Rolling-origin cross-validation
- Variational Autoencoders (VAE) for synthetic data generation
- Dataset augmentation to improve model performance

## Dataset

[IoT Temperature Forecasting – Kaggle](https://www.kaggle.com/code/koheimuramatsu/iot-temperature-forecasting)
