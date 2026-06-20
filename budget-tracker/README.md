# ₹ Monthly Budget Manager

A dynamic, self-contained personal budget app built from your **Budget 2025-26** sheet.
It upgrades the static spreadsheet into a live tool you can use every month — no server,
no login, no spreadsheet formulas to maintain.

## Quick start

Just open `budget/index.html` in any browser (double-click it, or host it on GitHub Pages).
Everything runs locally and saves automatically to your browser.

## What it does

- **50 · 30 · 20 framework** — tracks Needs / Wants / Savings & Investments against your
  income, exactly like your original sheet, but live.
- **Pre-loaded with your real data** (Feb'25): Home Loan, Car/Parking EMI, App & Personal
  Loans, groceries, Netflix, Credit Card, plus all your SIPs (Axis, HDFC, Mirae, Birla,
  Nippon, Quant, ELSS), Emergency Fund (LIC) and NPS — with current value vs 2027-28 targets.
- **Surplus / Deficit card** — instantly shows if you're within income (your Feb'25 sheet
  was running a ₹24,779 deficit at 80% on Needs).
- **Dynamic editing** — add / rename / delete any item or bucket line inline. Change
  amounts and charts + totals update instantly.
- **Multiple months** — create a new blank month or clone the current one to roll forward.
- **Adjustable split** — change the 50/30/20 ratio to whatever suits you.
- **Charts** — budget-vs-actual bars and a where-the-money-goes doughnut.
- **Investment tracker** — portfolio current value, target progress %, and monthly SIP total.
- **Backup** — Export / Import your whole history as a JSON file. Reset to demo anytime.

## Data & privacy

All data lives in your browser's `localStorage` only. Nothing is uploaded anywhere.
Use **Export** periodically to keep a backup file (and re-import on another device).

## Ideas for next iterations

- Year-over-year trend charts across months
- Loan payoff / amortization schedule for the EMIs
- Reminders for "Due" items by date
- CSV import from bank statements
