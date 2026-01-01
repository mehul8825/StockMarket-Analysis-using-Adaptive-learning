#  Overview

We decided to go for the oil sector and done research. comprehensive Jupyter notebook for fetching, documenting, and visualizing oil sector variables categorized by update frequency for use in reinforcement learning model training.

### Research relate to the Oil sector variables
This prject organizes oil market data into three categories based on update frequency:

- **FAST Variables** (Tick-to-tick, Daily): For immediate trading decisions
- **MEDIUM Variables** (Weekly): For position sizing and multi-day strategies  
- **SLOW Variables** (Monthly/Quarterly): For long-term market bias
### Data visulalizations related to that is in the notebook link is given below
[Oil Sector Visualization Notebook](./Research/oil_sector_visualization.ipynb)  


## Project Structure

```
Root/
├── Research/                          # Research notebooks and experiments
│   └── oil_sector_visualization.ipynb # Main visualization notebook
├── data/                              # Raw and processed data files
├── venv/                              # Python virtual environment
├── requirements.txt                   # Python dependencies
├── .env.example                       # API keys template
└── README.md                          # This file
```

## Getting Started

### 1. Activate Virtual Environment

```powershell
.\venv\Scripts\activate
```
### 2. install dependencies

```powershell
pip install -r requirements.txt
```
### 3. Configure API Keys

Copy `.env.example` to `.env` and add your keys:

```bash
FRED_API_KEY=your_actual_fred_key
EIA_API_KEY=your_actual_eia_key
```

### 4. Run the Notebook

```powershell
jupyter notebook Research/oil_sector_visualization.ipynb
```

## Variables Tracked

### FAST Variables (Daily Updates)
- WTI/Brent Crude Oil Futures Prices
- OVX (Oil Volatility Index)
- USD Dollar Index (DXY)
- WTI-Brent Spread
- Market depth and volume

### MEDIUM Variables (Weekly Updates)
- EIA Crude Oil Inventory
- CFTC Commitments of Traders (COT) Reports
- Cushing OK Storage Levels
- Baker Hughes Rig Count
- Refinery Utilization
- 3-2-1 Crack Spreads

### SLOW Variables (Monthly/Quarterly)
- Strategic Petroleum Reserve (SPR) Levels
- OPEC Spare Capacity
- Global EV Adoption Rates
- Oil Industry Capital Expenditure (CapEx)

##  Official Data Sources

All data sources are documented with official URLs in the notebook:

- **EIA**: https://www.eia.gov/
- **FRED**: https://fred.stlouisfed.org/
- **CFTC**: https://www.cftc.gov/
- **Baker Hughes**: https://bakerhughes.com/rig-count
- **IEA**: https://www.iea.org/

##  Visualizations Included

1. **FAST Variables Dashboard** - 4 interactive time-series charts
2. **MEDIUM Variables Dashboard** - 6 comprehensive weekly indicators
3. **SLOW Variables Dashboard** - 4 long-term trend analyses
4. **Correlation Heatmaps** - Feature relationship analysis
5. **Feature Availability Timeline** - Data coverage summary


