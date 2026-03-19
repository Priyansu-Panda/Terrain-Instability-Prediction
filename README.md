# Terrain Instability Prediction

**Hybrid Ensemble Model (XGBoost + LSTM) with SHAP Explainability**

**Status:** In Progress (March 2026)  
**Expected Completion:** End of March 2026

### Goal
Predict terrain instability (landslide risk) using 4.8M hourly sensor samples across 120 high-risk terrain cells for safety-critical geotechnical applications.

### Key Results (Planned)
- 32% RMSE improvement over LSTM baseline (from 3.85 mm to 2.61 mm)
- Hybrid ensemble: 0.6 × XGBoost + 0.4 × LSTM
- SHAP analysis to identify top drivers (soil moisture & slope gradient)

### Current Progress
- Data preprocessing & cleaning of 4.8M samples completed in concept
- Model comparison (LSTM vs XGBoost) done
- SHAP explainability framework ready

### Next Steps (this week)
- Upload Jupyter notebook with full code + results
- Add SHAP plots and visualizations
- Push final hybrid ensemble code

Repository will be updated regularly. Open to feedback!

**Tech Stack:** Python | XGBoost | LSTM | TensorFlow | SHAP | Pandas | NumPy | Scikit-learn
