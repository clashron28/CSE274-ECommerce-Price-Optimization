# PriceIQ: AI-Powered E-Commerce Price Optimization

PriceIQ is a sophisticated, full-stack machine learning platform designed to help e-commerce merchants maximize revenue and profit through data-driven pricing strategies. By leveraging the **UCI Online Retail Dataset** (541,909 transactions), PriceIQ demonstrates how advanced regression models can be made accessible to business users via a premium, CRM-style dashboard.

---

## 1. Project Overview

PriceIQ solves the "Pricing Dilemma": setting prices too high kills demand, while setting them too low erodes margins. Most SMBs rely on guesswork; PriceIQ uses **Gradient Boosting (XGBoost)** and **Linear Regression** to find the "sweet spot."

### Core Value Proposition
- **Automated Data Cleaning**: Ingests raw CSVs and handles missing values, outliers, and duplicates.
- **Model Studio**: A low-code environment to train and evaluate ML models.
- **Price Intelligence**: An interactive simulation hub to sweep price points and visualize predicted revenue/profit.
- **Analytics Dashboard**: High-level KPIs and historical trend analysis.

---

## 2. Technical Architecture

The platform follows a modern client-server architecture with a clear separation of concerns.

### Frontend (The Dashboard)
- **Framework**: React 18 with TypeScript.
- **Build Tool**: Vite 5.
- **State Management**: Zustand (lightweight, reactive store).
- **Styling**: Tailwind CSS v3 with a custom "Dark Mode" CRM design system.
- **Visualizations**: 
  - **Plotly.js**: Complex interactive ML charts (Demand vs. Price, Profit Curves).
  - **Chart.js**: Lightweight dashboard widgets and KPI sparklines.

### Backend (The ML Engine)
- **Runtime**: Python 3.11 with FastAPI.
- **Data Processing**: Pandas and NumPy.
- **Machine Learning**: 
  - **scikit-learn**: Linear Regression and Gradient Boosting Regressors.
  - **XGBoost**: For high-performance ensemble learning.
- **Persistence**: Models are serialized using `joblib`, and datasets are stored as `.pkl` (Pickle) files for rapid session loading.
- **Communication**: 
  - **REST API**: For data management and inference.
  - **WebSockets**: To stream live training progress (epochs/loss) to the UI.

---

## 3. Data Science & Machine Learning

### The Dataset
The project is built on the **UCI Online Retail Dataset**, which contains transaction-level data for a UK-based non-store retail between 2010 and 2011.

**Key Features Engineered:**
- `UnitPrice`: The target variable for optimization.
- `Quantity`: The predicted variable (demand).
- `Month`, `DayOfWeek`, `Hour`: Temporal features extracted from `InvoiceDate`.
- `Revenue`: Calculated as `Quantity * UnitPrice`.

### The Models
1. **Linear Regression**: Provides a baseline for demand elasticity.
2. **Gradient Boosting (XGBoost)**: Captures non-linear relationships between price, time, and demand.

### Evaluation Metrics
- **R² Score**: Measures how well the model explains demand variance.
- **RMSE/MAE**: Measures the average error in units predicted.

---

## 4. Key Functional Modules

### 📂 Dataset Manager
- Supports drag-and-drop CSV uploads.
- Validates schema against required columns (`InvoiceNo`, `StockCode`, etc.).
- Provides a "Quality Score" based on missing data and outliers.
- One-click "Auto-Clean" functionality.

### 🧪 Model Studio
- Configuration panel for training parameters (learning rate, depth, estimators).
- Real-time training logs streamed via WebSockets.
- Post-training metrics dashboard with downloadable model files.

### 💡 Price Intelligence Hub
- **What-If Analysis**: Sliders to adjust price and see immediate impact on demand.
- **Optimal Price Sweep**: Automatically tests 50+ price points to find the peak of the revenue curve.
- **Profit Calculator**: Integrates cost data to find the most profitable (not just highest revenue) price.

### 📊 Analytics Centre
- Historical trend analysis using line charts.
- Top-performing product breakdowns.
- Feature importance visualization (understanding what drives sales).

---

## 5. UI/UX Design System

PriceIQ features a premium **"Analytics-First"** aesthetic:
- **Palette**: Deep Navy (#0F0E17) backgrounds with Electric Violet (#7C3AED) and Indigo (#4F46E5) accents.
- **Components**: Glassmorphic cards, sidebar navigation, and responsive grid layouts.
- **Interactions**: Animated transitions, live number counters, and interactive chart tooltips.

---

## 6. Project Directory Structure

```text
/CSE274 Project 2026 - E-Commerce Price Optimization
├── Main/
│   ├── backend/            # FastAPI Application
│   │   ├── main.py         # API Endpoints & ML Logic
│   │   └── requirements.txt
│   ├── frontend/           # React + Vite Application
│   │   ├── src/
│   │   │   ├── pages/      # Dashboard screens
│   │   │   ├── components/ # Reusable UI widgets
│   │   │   └── store/      # Zustand state logic
│   ├── data/               # Persistent storage for models/data
│   ├── OnlineRetail.csv    # Source dataset
│   ├── read_docs.py        # Utility to aggregate documentation
│   └── run_app.bat         # Startup script
└── Project Report.pdf      # Detailed academic report
```

---

## 7. Setup and Execution

### Prerequisites
- Python 3.11+
- Node.js 18+

### Execution Steps
1. **Startup**: Run the `run_app.bat` file in the `Main` directory. This will:
   - Start the FastAPI backend on `http://localhost:8000`.
   - Start the Vite dev server on `http://localhost:5173`.
2. **Data Loading**: Navigate to the "Dataset Manager" and click "Load Local Dataset" to ingest the `OnlineRetail.csv` file automatically.
3. **Training**: Go to "Model Studio," select a model, and click "Train Model."
4. **Optimization**: Visit the "Price Intelligence" tab to begin simulating pricing scenarios.

---

## 8. Future Roadmap
- **Live API Integration**: Connect directly to Shopify/WooCommerce.
- **Multi-Product Optimization**: Bulk price updates across entire categories.
- **Competitor Tracking**: Scrape competitor prices to adjust strategies dynamically.
- **User Authentication**: JWT-based secure login for multiple merchant accounts.

---
*Documentation generated by Antigravity AI.*
