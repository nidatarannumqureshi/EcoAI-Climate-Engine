# EcoAI-Climate-Engine
An AI-powered environmental diagnostic dashboard utilizing Random Forest architecture to predict localized thermal profiles and compute real-time fire risk metrics.
# EcoAI Climate Engine 🌲

EcoAI is an autonomous environmental diagnostics dashboard that leverages machine learning to forecast localized microclimate instabilities, thermal trends, and ecological risk vectors.

## 🚀 System Architecture
- **Predictive Core:** Random Forest Regressor optimized via parallel execution arrays (`n_jobs=-1`) mapping geospatial data points to temporal thermal baselines.
- **Dynamic Diagnostics:** Integrates `Geopy API` text-decoding alongside calculated `Fuel Moisture / Fire Risk Index` parameters.
- **Operational Interface:** Deployed as an interactive interface built with `Gradio`.

## 📊 Core Risk Analytics Formula
The platform dynamically calculates a normalized **Fire Risk Index (FRI)** using engineered microclimate stress limits versus hydrological moisture boundaries:

$$FRI = \text{max}\left(0, \text{min}\left(100, \left((T_{\text{max}} \times 1.5) + \frac{\text{Elevation}}{500}\right) - (\text{Precipitation} - (\text{Evaporation} \times 0.8))\right) \times 2\right)$$

## 🛠️ Installation & Execution
To replicate the local runtime environment inside a cloud workspace:
1. Initialize the required runtime dependencies:
   ```bash
   pip install gradio geopy pandas numpy matplotlib scikit-learn
