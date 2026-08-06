# Tesla Financial Modeling & DCF Valuation Engine 📊🚗

> **Comprehensive 10-Year Integrated 3-Statement Financial Model & Discounted Cash Flow (DCF) Valuation for Tesla, Inc. (TSLA: NASDAQ)** — Detailed revenue segmentation (Automotive, Energy, Services), peer operational benchmarking, WACC estimation, and Sensitivity Analysis (2014–2028).

[![Excel](https://img.shields.io/badge/Microsoft%20Excel-Financial%20Modeling-green.svg)](DCF-Tesla.xlsx)
[![Valuation](https://img.shields.io/badge/Valuation-DCF%20%26%20WACC-blue.svg)](#valuation-methodology)
[![Domain](https://img.shields.io/badge/Domain-Corporate%20Finance%20%26%20Equities-gold.svg)](#key-model-features)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🎯 Candidate Showcase & Quantitative Finance Highlights

This project demonstrates rigorous equity research, financial modeling, and corporate valuation capabilities tailored for quantitative financial analyst, investment banking, and corporate finance roles:

- **Fully Integrated 3-Statement Model:** Dynamically links the Income Statement (P&L), Balance Sheet, and Cash Flow Statement schedules; changes in Capex, D&A, or Working Capital cycle automatically cascade across all three statements.
- **Granular Bottom-Up Revenue Drivers:** Models vehicle unit deliveries (Model S/X, Model 3/Y, Cybertruck/Pickup, Roadster 2, Tesla Semi) and average selling price (ASP) trajectories alongside Energy Storage & Services growth.
- **WACC Capital Structure Calculation:** Dynamically derives the Weighted Average Cost of Capital using Risk-Free Rates, Equity Risk Premiums, Levered Beta, and Capital Structure Weightings.
- **Peer Benchmarking & Working Capital Cycle:** Benchmarks DSO, DIO, and DPO metrics against legacy automotive peers (BMW, Ford, GM, Volkswagen) to ground future operational efficiency.

---

## 🏛️ Valuation Methodology & Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                        BOTTOM-UP REVENUE DRIVERS                       │
│  · Vehicle Deliveries (Model 3/Y/S/X/Semi) × ASP Trajectory            │
│  · Energy Storage Megawatt Hours + Services Growth                     │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                   INTEGRATED 3-STATEMENT PROJECTIONS                   │
│  · P&L Margins (COGS, R&D, SG&A) · Capex & PP&E Roll-Forward           │
│  · Working Capital Schedules (DSO, DIO, DPO)                           │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                   UNLEVERED FREE CASH FLOW (UFCF)                      │
│  UFCF = EBIT × (1 - Tax Rate) + D&A - Capex - Δ Working Capital        │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                   DCF VALUATION & ENTERPRISE VALUE                     │
│  · Present Value of explicit UFCF (2019-2028) discounted at WACC       │
│  · Continuing Value (Gordon Growth / Perpetuity Method)                │
│  · Enterprise Value (EV) ➔ (-) Net Debt ➔ Implied Equity Value per Share│
└────────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Model Architecture & Worksheet Structure

The master Excel workbook (`DCF-Tesla.xlsx`) is structured across three core phases:

### 1. Macro Assumptions & Input Schedules
- **Drivers Sheet:** Centralized driver assumptions including US Treasury Risk-Free Rate, Market Risk Premium, Tesla Beta, Perpetuity Growth Rate, and Tax Rates.
- **Historical Financials:** Historical Income Statements and Balance Sheets (2014–2018) establishing operational baseline ratios.

### 2. Operational Workings & Schedules
- **Automotive Schedule:** Unit delivery forecasts, ASP trajectories, gross margins, and cost of sales by specific vehicle line.
- **Energy & Storage Schedule:** Megapack and Solar Deployment volume modeling and gross profit margins.
- **Working Capital & PP&E:** Days Sales Outstanding (DSO), Days Inventory Outstanding (DIO), Days Payable Outstanding (DPO), Capex schedules, and D&A roll-forward.
- **WACC Computation:** Capital structure cost estimation (Cost of Equity via CAPM, After-Tax Cost of Debt, Debt/Equity weights).

### 3. Valuation & Output Schedules
- **3-Statement Output:** Complete projected Income Statement, Balance Sheet, and Cash Flow Statement through 2028.
- **DCF Valuation Sheet:** Unlevered Free Cash Flows (UFCF) discounting, Terminal Value calculation, and Enterprise Value to Equity Value per share bridge.

---

## 📁 Repository Contents

```
Tesla-DCF-valuation-end-to-end/
├── DCF-Tesla.xlsx     # Master financial model & DCF valuation workbook
├── README.md          # Project documentation & financial architecture
└── LICENSE            # MIT License
```

---

## 🚀 How to Execute & Perform Sensitivity Analysis

1. Open `DCF-Tesla.xlsx` in Microsoft Excel.
2. Navigate to the **Drivers** tab to stress-test key variables:
   - **WACC Discount Rate:** Adjust Beta or Market Risk Premium to see real-time target price recalculation.
   - **Terminal Growth Rate:** Tweak long-term growth assumptions (e.g., 2.5% to 3.5%).
   - **Delivery Volumes & Margins:** Tweak Model 3/Y ASP or Gross Margin percentages.
3. Inspect the **DCF** tab to view how Enterprise Value and Implied Share Price update dynamically.

---

## ⚠️ Disclaimer

*This financial model and valuation repository is built strictly for academic, portfolio, and analytical demonstration purposes. It does not constitute investment advice or financial recommendations.*

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.