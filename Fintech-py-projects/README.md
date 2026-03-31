# 📈 Indian Stock Market — Quantitative Investment Strategies

A collection of data-driven Jupyter notebooks that implement three systematic investment strategies on the **top 50 NSE-listed Indian stocks**, powered by live market data via `yfinance`.

---

## 🗂️ Project Structure

```
Fintech-py-projects/
├── 01_equal_weights.ipynb          # Equal-weight portfolio builder
├── 02_value_investing.ipynb        # Multi-factor value scoring
├── 03_dividend_based_investing.ipynb  # Dividend quality scoring
├── top_50_indian_stocks.csv        # Universe of 50 NSE stocks
└── value_ranked_stocks.csv         # Output: value-ranked results
```

---

## 🚀 Strategies

### 1. Equal Weights (`01_equal_weights.ipynb`)
Builds a **market-cap-ranked, equal-weight portfolio** from the top 10 stocks.

**How it works:**
1. Fetches live price and market cap for all 50 stocks via `yfinance`
2. Selects the **top 10 by market cap** (Reliance, HDFC Bank, Bharti Airtel, TCS, ICICI Bank, etc.)
3. Takes a user-defined portfolio size and splits it equally across all 10 stocks
4. Calculates the **number of shares to buy** per stock using `math.floor`

---

### 2. Value Investing (`02_value_investing.ipynb`)
Ranks stocks using a **composite value score** derived from 5 valuation metrics.

**Metrics used:**
| Metric | Description |
|--------|-------------|
| P/E Ratio | Price-to-Earnings |
| P/B Ratio | Price-to-Book |
| P/S Ratio | Price-to-Sales (TTM) |
| EV/EBITDA | Enterprise Value to EBITDA |
| EV/GP | Enterprise Value to Gross Profit |

**How it works:**
1. Fetches all 5 ratios for each stock via `yfinance`
2. Fills missing values with column means
3. Converts each metric to a **percentile score** using `scipy.stats.percentileofscore`
4. Averages the 5 percentiles into a single `Value_Score`
5. Ranks all 50 stocks — higher score = relatively more expensive (momentum-style), lower = deeper value

**Top 10 by Value Score (sample run):** HCL Tech, Infosys, Eternal, Trent, Nestlé, BEL, Titan, Asian Paints, Jio Financial, Bajaj Finance

---

### 3. Dividend-Based Investing (`03_dividend_based_investing.ipynb`)
Scores stocks on **dividend quality and sustainability** using a weighted model.

**Metrics & Weights:**
| Metric | Weight |
|--------|--------|
| Dividend Yield (%) | 30% |
| Dividend Rate (₹) | 20% |
| Payout Ratio (%) — inverted | 20% |
| 5-Year Avg Dividend Yield (%) | 20% |
| Earnings Growth (%) | 10% |

**How it works:**
1. Fetches dividend data for all 50 stocks via `yfinance`
2. Min-max normalises each metric (payout ratio is inverted — lower is better)
3. Applies the weighted sum to produce a `Dividend Score`
4. Ranks all stocks — higher score = stronger dividend profile

**Top 10 by Dividend Score (sample run):** Coal India, ONGC, Bajaj Auto, Hero MotoCorp, Power Grid, Infosys, NTPC, Maruti, Wipro, HCL Tech

---

## ⚙️ Setup

### Prerequisites
- Python 3.12+
- Jupyter Lab or Jupyter Notebook

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd Fintech-py-projects

# Create and activate a virtual environment
python -m venv fintech_env
fintech_env\Scripts\activate        # Windows
# source fintech_env/bin/activate   # macOS/Linux

# Install dependencies
pip install pandas numpy yfinance scipy jupyterlab
```

### Run

```bash
jupyter lab
```

Open any notebook and run all cells. Each notebook fetches **live data** on execution, so results will reflect current market prices.

> **Note:** `03_dividend_based_investing.ipynb` must be run in the `fintech_env` kernel (which has `yfinance` installed). The notebook currently shows a `ModuleNotFoundError` if run in a different kernel.

---

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `yfinance` | Live NSE market data |
| `scipy` | Percentile scoring |
| `math` | Share quantity rounding |

---

## 📊 Stock Universe

50 large-cap NSE stocks including: Reliance, HDFC Bank, TCS, Infosys, ICICI Bank, SBI, Bharti Airtel, HUL, Bajaj Finance, ITC, L&T, Maruti, Kotak Bank, M&M, HCL Tech, Sun Pharma, Axis Bank, NTPC, Titan, Bajaj Finserv, ONGC, Adani Ports, Eternal, BEL, Adani Enterprises, Power Grid, JSW Steel, Wipro, Tata Motors, Asian Paints, Bajaj Auto, Coal India, Nestlé, Jio Financial, Tata Steel, Trent, Grasim, SBI Life, HDFC Life, Eicher Motors, Hindalco, Hindunilvr, Cipla, Dr. Reddy's, Hero MotoCorp, Tech Mahindra, Titan, Tata Consumer, UltraTech Cement, IndusInd Bank.

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**. It does not constitute financial advice. Always do your own due diligence before making investment decisions.
