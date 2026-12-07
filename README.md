# Smart Campus Resource Dashboard

A CSV-driven energy and water monitoring prototype that turns scattered campus records into one validated, comparable dashboard.

> **Synthetic demonstration data only.** All figures in this repository are synthetic and for demonstration. Nothing here is a measured saving or a causal claim.

Course project for **2026CSAE102 Technology and Sustainability**, Bennett University.
Supports **SDG 7 (Affordable and Clean Energy)** and **SDG 12 (Responsible Consumption and Production)**.
Mentor: Saurabh Mittal.

---

## The problem

Campus energy and water records sit in separate power bills, water bills and spreadsheets. Facilities and sustainability teams cannot easily compare buildings or spot unusual days, and any saving claim is hard to support without one checked view of the data.

## What it does

The prototype reads a CSV of daily readings, validates it, runs the analysis and shows a dashboard.

- **Validation first:** rejects invalid dates, blank building names, non-numeric values and negative readings before any analysis.
- **Daily charts:** daily energy (kWh) and water (litres) usage patterns.
- **Building comparison:** total use by building, side by side.
- **Threshold screening:** users choose an alert limit; records above it are flagged for review.
- **Hypothetical reduction scenario:** a slider shows modeled potential (for example, 10% of 10,000 kWh = 1,000 kWh). This is modeled, not measured.

## How it works

```
Data input  ->  Validation  ->  Analysis  ->  Dashboard
(CSV)           (fields, dates,  (summaries,    (charts, tables,
                 numeric units)   comparison,    scenario and
                                  thresholds)    data notes)
```

There is no live meter connection and there are no user accounts.

### Worked example

- **Threshold rule:** a building-day is flagged when its reading is above the user-set limit. With a 42 kWh limit, 8 of the 14 sample days are flagged.
- **Scenario rule:** modeled saving = total x reduction %. At 10%, 10,000 kWh gives 1,000 kWh and 200,000 L gives 20,000 L.

## Expected CSV format

| Column | Description |
| --- | --- |
| `date` | Reading date (valid calendar date) |
| `building` | Building name (not blank) |
| `energy_kwh` | Energy use in kWh (numeric, not negative) |
| `water_litres` | Water use in litres (numeric, not negative) |

Rows that fail these checks are rejected with a reason (for example, "Invalid date", "Negative value", "Non-numeric").

## Getting started

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd <repository-folder>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the prototype
python <main-file>.py
```

Replace the placeholders above with your actual repository URL, folder and entry file. The bundled synthetic CSV is used by default. Only upload your own CSV if you are authorized to use that data.

## Responsible use

- Synthetic data only, clearly labelled.
- Screening, not diagnosis: confirm flagged records with facilities staff.
- Thresholds are screening values, not standards.
- No causal claims; scenario figures are modeled potential.
- Get permission before uploading any real data.

## Limitations

- Uses synthetic data; no measured savings.
- No live meter connection or user accounts.
- Thresholds are user-selected screening values.

## Future scope

- Pilot with campus facilities using authorized real data.
- Add live meter feeds and more buildings.
- Confirm flagged records with facilities staff before any action.

## Team

| Member | Enrollment |
| --- | --- |
| Yaseen (team leader) | 3448 |
| Sagar Bhati | 3437 |
| Tanishk Goyal | 3464 |
| Garv | 3441 |
| Vaibhav | 3451 |
| Geetika | 3607 |

Contact: s26cseu3448@bennett.edu.in

## Project links

- Milestone 2 animated video: https://youtu.be/nR_zqox5q8g
- Final presentation: https://youtu.be/nR_zqox5q8g
- Blog: https://lnkd.in/p/dp-uSmvn
