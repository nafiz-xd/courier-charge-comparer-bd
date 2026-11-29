# Courier Charge Comparer BD

Compare approximate parcel delivery charges across Bangladesh in one place — inside Dhaka, outside Dhaka, and nationwide.

Live demo: https://nafiz-xd.github.io/courier-charge-comparer-bd/

## What it does

- Enter weight (0.1–30 kg), destination (Inside Dhaka / Outside Dhaka / Nationwide) and delivery type (Regular / Express) to get the calculation
- Compares 6 couriers: Sundarban Courier, SA Paribahan, Pathao Parcel, RedX, Paperfly, Steadfast
- Shows the **cheapest** and **fastest** options with separate badges and highlighting
- Per-courier breakdown: base rate (up to 1 kg) + extra per kg + express fee = total
- Estimated delivery time for each courier
- Sort by price or time; dark mode; fully responsive on mobile

## How the calculation works

- Base rate covers up to 1 kg; extra weight is charged per full kg (e.g. 2.3 kg counts as 2 kg extra)
- Express adds a fee and shortens the time; Sundarban and SA Paribahan have no express service — they show regular rates, and in Express mode they do not compete for "cheapest / fastest"
- COD charges, packaging and VAT are not included in this calculation

## Important warning

> **Rates can change — verify with the courier before sending.**

All rates on this page are **approximate**, based on the couriers' published estimates and general market rates. None of them are confirmed official rates. Check with the courier before sending to get the actual charge.

## Running it

No build step needed — open `index.html` in a browser; it works directly from GitHub Pages (main/root).
