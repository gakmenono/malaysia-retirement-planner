# 🇲🇾 Malaysia Retirement Planner & Financial Simulator

An interactive, single-file financial projection tool built to simulate multi-currency retirement scenarios, cash drawdowns, and net worth trajectories up to age 100.

Designed with local Malaysian financial instruments in mind (EPF/KWSP, ASB, Tabung Haji), custom FX exchange rates, minimum bank balance protections, and age-bounded cash inflows.

---

## ✨ Features

* **Multi-Currency Support:** Manage assets and cash flows in MYR, SGD, USD, EUR, GBP, AUD, or add custom currencies with live/adjustable FX rates.
* **Smart Drawdown Engine:** Liquidates low-yielding liquid accounts first when covering annual shortfalls, preserving higher-yield investments (e.g., EPF or stock portfolios).
* **Minimum Balance Safety Thresholds:** Enforces minimum account balances (e.g., emergency fund thresholds or minimum bank retaining amounts) before drawing down funds.
* **Dynamic Cash Inflows:** Account for age-bounded income streams (active salary, pensions, rental properties) with independent annual growth/increment rates.
* **Inflation Adjustment:** Automatically adjusts annual living expenses dynamically based on compound inflation rates.
* **Scenario Management:** Save your configured model parameters into lightweight `.json` files and reload them anytime to compare multiple financial strategies (e.g., *Early Retirement*, *Conservative*, *Aggressive*).
* **Zero Dependencies:** Pure HTML/CSS/JavaScript contained in a single file — no servers, build tools, or frameworks required. Runs entirely client-side for maximum privacy.

---

## 🧮 How Net Worth is Calculated

For each year from your current age to 100, the simulation executes a 4-step cycle:

1. **Inflated Expense & Inflows:** Living expense is inflated by the inflation rate. Active income streams (matching your age bracket) are compounded by their growth rates and converted to MYR via FX rates.
2. **Deficit Liquidation:** If expenses exceed income, shortfalls are funded by liquidating assets in order of **lowest return rate first**, up to each account's set minimum balance threshold.
3. **Net Worth Summation:** Total Net Worth for the year is calculated as the sum of all remaining asset and bank account balances.
4. **Asset Compounding:** Remaining account balances compound at their respective yield rates to form starting balances for the following year.

---

## 🚀 Quick Start

### Running Online
Simply visit the live GitHub Pages link:
`https://gakmenono.github.io/malaysia-retirement-planner/`

### Running Locally
1. Clone this repository or download the source code:
   ```bash
   git clone https://github.com/gakmenono/malaysia-retirement-planner.git
   ```
2. Double-click `index.html` to open it in any web browser. No local web server needed.

---

## 💾 Saving & Loading Profiles

* **Save Model:** Click **💾 Save Model** to export your entire configuration (accounts, income sources, FX rates, key parameters) into a downloadable `.json` file.
* **Load Model:** Click **📂 Load Model** to upload a previously saved `.json` file and restore your full simulation instantly.

--- 
## ⚠️ Legal & Financial Disclaimer

This application is provided "as-is" for educational, informational, and personal modeling purposes only.

* **Not Financial Advice:** The contents, calculations, and output of this application do not constitute financial, investment, legal, or tax advice. 

* **Theoretical Projections:** Projections are based on deterministic models using static user inputs and compounding formulas. They do not account for market volatility, sequence-of-returns risk, changing tax laws, unexpected medical expenses, or variable macroeconomic shifts.

* **No Guarantee:** Past performance or historical benchmarks (such as historical EPF dividend rates) do not guarantee future returns.

* **Consult a Professional:** Always seek the advice of a qualified, licensed financial advisor or fiduciary before making any major investment, retirement planning, or asset allocation decisions.

---
## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
