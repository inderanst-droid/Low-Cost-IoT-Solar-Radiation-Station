# Low-Cost-IoT-Solar-Radiation-Station
Calibration of low-cost IoT solar radiation stations using Random Forest (RF) and hybrid CNN-LSTM models for tropical precision agriculture.
# Calibration of Low-Cost IoT Solar Radiation Station

This repository contains the dataset, calibration codes, and experimental evaluation results for calibrating low-cost IoT solar radiation sensors against a meteorological-grade thermopile pyranometer under tropical microclimate conditions.

## 📊 Key Highlights
* **Algorithms Used:** Tuned Random Forest (RF) and Hybrid CNN-LSTM.
* **Best Model:** Tuned Random Forest ($R^2$ = 0.9448, RMSE = 77.750 W/m²).
* **Key Metrics:** Features include Cosine-Corrected Illuminance (Lux), Solar Zenith Angle, Ambient Temperature, and Spectral bands (NIR).

## 📁 Repository Structure
* `Calibration_Solar_Station.ipynb` - Main Google Colab notebook for preprocessing, feature engineering, modeling, and visualization.
* `Hasil_Evaluasi_Q1_RF_vs_CNNLSTM.xlsx` - Comprehensive performance sheets (Calibration, Validation, Test splits, and Sky Cover analysis).
* `Fig1_Permutation_Importance.png` - Permutation feature selection plot.
* `Fig2_Parity_Scatter_Plots.png` - Predicted vs Observed parity plot.
