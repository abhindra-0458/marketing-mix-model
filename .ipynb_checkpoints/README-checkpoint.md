# Marketing Mix Model (MMM) with Mediation Analysis

[![Python](https://img.shields.io/badge/python-v3.8+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/jupyter-notebook-orange.svg)](https://jupyter.org/)

A comprehensive **Marketing Mix Modeling** implementation with **causal mediation analysis** to measure channel effectiveness, optimize budget allocation, and quantify revenue attribution across digital marketing channels.

Project Link: [https://github.com/yourusername/marketing-mix-model](https://github.com/yourusername/marketing-mix-model)

## 🎯 Overview

This project implements a production-ready MMM framework following industry best practices for marketing attribution. The model incorporates advanced feature engineering (adstock, saturation, lags) and tests the **Google-as-mediator hypothesis** where social/display channels influence search behavior, which then drives revenue.

### Key Features

- ✅ **Time-series cross-validation** (no look-ahead bias)
- ✅ **Advanced feature engineering** (adstock transformations, saturation curves, lag effects)
- ✅ **Causal mediation analysis** with two-stage modeling approach
- ✅ **Multiple model comparison** (Linear, Tree-based, Gradient boosting)
- ✅ **Channel ROI analysis** and elasticity calculations
- ✅ **Comprehensive diagnostics** (residual analysis, stability checks)
- ✅ **Business-ready insights** and budget optimization recommendations

## 📊 Key Results

| Metric | Value |
|--------|-------|
| **Model Performance** | R² = 0.978 |
| **Best Channel ROI** | Instagram: 48.9x |
| **Price Elasticity** | -11.6% (high sensitivity) |
| **Model Stability** | High (0.006 temporal variance) |
| **Mediation Evidence** | Weak (R² = -0.337) |

## 🚀 Quick Start

### Prerequisites

```
python >= 3.8
pandas >= 1.3.0
scikit-learn >= 1.0.0
numpy >= 1.21.0
matplotlib >= 3.4.0
seaborn >= 0.11.0
scipy >= 1.7.0
```

### Installation

1. **Clone the repository**
```
git clone https://github.com/yourusername/marketing-mix-model.git
cd marketing-mix-model
```

2. **Install dependencies**
```
pip install -r requirements.txt
```

3. **Launch Jupyter notebook**
```
jupyter notebook MMM_Analysis.ipynb
```

### Data Requirements

Place your data file `Assessment-2-MMM-Weekly.csv` in the project root. Expected format:

```
week,facebook_spend,google_spend,tiktok_spend,instagram_spend,snapchat_spend,social_followers,average_price,promotions,emails_send,sms_send,revenue
2023-09-17,6030.8,3130.14,2993.22,1841.08,2204.72,0,101.95,0,102684,20098,83124.16
```

## 📁 Project Structure
```
marketing-mix-model/
│
├── MMM_Analysis.ipynb # Main analysis notebook
├── Assessment-2-MMM-Weekly.csv # Input dataset
├── requirements.txt # Python dependencies
├── README.md # This file
│
└── outputs/
  ├── mmm_model_results.csv # Time series predictions
  ├── mmm_comprehensive_results.json # Complete analysis results
  └── mmm_analysis_dashboard.png # Visualization dashboard
```


## 🔬 Methodology

### 1. Feature Engineering
- **Adstock transformations** with geometric decay (rate: 0.6)
- **Log transformations** for diminishing returns modeling  
- **Lag variables** (1-week, 2-week) for carryover effects
- **Interaction terms** for cross-channel mediation testing
- **Seasonality controls** (month, quarter, holiday indicators)

### 2. Mediation Analysis
**Two-stage approach** testing Google-as-mediator hypothesis:
- **Stage 1**: Social Channels → Google Spend
- **Stage 2**: Google Spend (predicted) → Revenue


### 3. Model Validation
- **Time-series cross-validation** with expanding windows
- **Holdout testing** (80/20 temporal split)
- **Residual diagnostics** and stability checks
- **Sensitivity analysis** for price and promotions

## 📈 Business Insights

### Channel Performance
| Channel | ROI | Elasticity | Recommendation |
|---------|-----|------------|----------------|
| Instagram | **48.9x** | +7.2% | 🟢 **Increase budget** |
| Google | 0.12x | 0.0% | 🟡 Optimize targeting |
| Facebook | 0.03x | -2.0% | 🔴 **Reduce spend** |
| TikTok | 0.00x | 0.0% | 🔴 **Consider elimination** |
| Snapchat | -0.01x | 0.0% | 🔴 **Eliminate immediately** |

### Key Findings
- **Instagram dominance**: Delivers 40x higher ROI than other channels
- **Price sensitivity**: -11.6% elasticity suggests pricing optimization opportunity
- **Weak mediation**: Social channels don't drive Google search behavior
- **Promotion ineffectiveness**: Current promotions show negative lift (-98.5%)

## 🛠️ Technical Details

### Model Architecture
- **Primary Model**: Gradient Boosting Regressor
- **Feature Selection**: 19 engineered variables from 12 base features
- **Target Transformation**: Log(revenue + 1) for normality
- **Validation Strategy**: 5-fold time-series cross-validation

### Advanced Features
- **Adstock Function**: `adstock_t = Σ(spend_i * decay_rate^(t-i))`
- **Elasticity Calculation**: `% Δ Revenue / % Δ Spend`
- **ROI Methodology**: Incremental revenue from channel elimination simulation
- **Mediation Testing**: Causal pathway analysis with interaction terms

## 📊 Outputs

The analysis generates comprehensive outputs:

1. **`mmm_model_results.csv`** - Time series predictions and actuals
2. **`mmm_comprehensive_results.json`** - Complete model results and metrics  
3. **`mmm_analysis_dashboard.png`** - Four-panel visualization dashboard
4. **Console output** - Step-by-step analysis progress and insights

## 🔄 Reproducibility

This project ensures full reproducibility:

- ✅ **Fixed random seeds** for consistent results
- ✅ **Deterministic preprocessing** pipeline
- ✅ **Version-controlled dependencies**
- ✅ **Documented methodology** and assumptions
- ✅ **Comprehensive logging** of all model decisions

## 🎯 Use Cases

Perfect for:
- **Marketing teams** optimizing budget allocation
- **Data scientists** building attribution models  
- **Growth teams** measuring channel effectiveness
- **Executives** making data-driven marketing decisions
- **Agencies** demonstrating campaign ROI to clients

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- **Assessment framework** based on industry MMM best practices
- **Feature engineering** inspired by Google's LightweightMMM and Meta's Robyn
- **Mediation analysis** methodology from causal inference literature
- **Visualization** design following data storytelling principles

---

⭐ **Star this repository if it helped your marketing attribution analysis!**



