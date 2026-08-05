# Tesla Financial Modeling & Valuation 

## Overview
This repository contains an in-depth financial model evaluating **Tesla, Inc.** 
The core of this project revolves around the spreadsheet `23.+EV,+Equity+value,+Price+per+share_after (1).xlsx`, which forecasts Tesla's financial performance from historical data (starting in 2014) through a 10-year projection period ending in 2028. 

The ultimate objective of the model is to calculate Tesla's **Enterprise Value (EV)**, **Equity Value**, and **Price Per Share** using a Discounted Cash Flow (DCF) valuation approach.

## Project Highlights
* **Detailed Revenue Segmentation:** Breaks down Tesla's operations into specific automotive lines (Model S/X, Model 3, Model Y, Roadster 2, Tesla Pickup, and Tesla Semi) and the "Energy generation and storage" & "Services and other" business segments.
* **Granular Delivery Forecasts:** Models out specific vehicle unit deliveries and average price per vehicle to drive the top-line revenue calculations.
* **Comparable Company Analysis:** Utilizes operating margins, Gross Profit percentages (GP%), and working capital metrics (DSO, DIO, DPO) from legacy and luxury automakers (GM, Ford, Fiat Chrysler, BMW, Volkswagen) to benchmark and ground future operational efficiency forecasts.
* **Full Three-Statement Integration:** Links the Income Statement (P&L), Balance Sheet, and Cash Flow statement schedules to dynamically update based on changing driver assumptions.
* **DCF Valuation:** Calculates the Unlevered Free Cash Flow (UFCF), Weighted Average Cost of Capital (WACC), Terminal Value, and ultimately bridges Enterprise Value to Equity Value to find the implied target share price.

## Repository File
* `23.+EV,+Equity+value,+Price+per+share_after (1).xlsx`: The master financial model containing all inputs, calculations, and output sheets.

## Model Structure
The workbook is meticulously organized into three main phases:

### 1. Inputs & Drivers
* **Cover & Drivers:** Contains the macroeconomic and company-specific assumptions (e.g., US Treasury yields, market risk premium, beta, baseline share price).
* **Historical Inputs:** Historical P&L and Balance Sheet line items utilized to ground the base-year metrics.

### 2. Workings & Schedules
* **Automotive:** Calculates unit deliveries, revenue, gross profit, and cost of sales by specific vehicle model.
* **Energy & Other:** Forecasts revenue and gross margins for solar and storage segments.
* **Opex:** Forecasts operating expenses as a percentage of revenue based on comparable automotive peers.
* **PP&E & Working Capital:** Fixed asset roll-forward schedules (Capex and D&A) and Net Trade Cycle calculations based on industry-standard Days Sales Outstanding (DSO) and Days Payable Outstanding (DPO).
* **Financing & WACC:** Calculates the capital structure cost, determining the discount rate used in the DCF.

### 3. Outputs
* **P&L, Balance Sheet, Cash Flow:** The fully projected 3-statement financial model ending in 2028.
* **DCF:** The discounted cash flow valuation, calculating present values for the explicitly forecasted UFCF and the Continuing Value (Terminal Value) to arrive at the implied per-share price.

## How to Use This Model
1. Clone or download this repository.
2. Open `23.+EV,+Equity+value,+Price+per+share_after (1).xlsx` in Microsoft Excel.
3. Navigate to the **Drivers** sheet to adjust key assumptions like the Market Risk Premium, Beta, or Perpetuity Growth Rate.
4. Review the flow of data from the **Deliveries** schedule to the **Revenue automotive** sheet to see how top-line growth is formulated.
5. Check the **DCF** and **WACC** sheets to observe how the valuation automatically updates based on your driver inputs.

## Disclaimer
This project is for educational and portfolio demonstration purposes only. The forecasts, assumptions, and valuations contained within the model do not constitute financial or investment advice.