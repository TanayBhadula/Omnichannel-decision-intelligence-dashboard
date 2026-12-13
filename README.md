# Omnichannel Decision Intelligence Dashboard

A prototype dashboard for the Cypher 2026 case (AnalytIQ MDI x Thoucentric): *Planning for Modern-Day FMCG, Reimagining Omnichannel Planning Through AI/ML and Advanced Analytics*.

**Team Vantage** - Tanay Bhadula, Sarv Yadav, Harsh Gupta - SPJIMR Mumbai

**Hosted version:** https://tanaybhadula.github.io/Omnichannel-decision-intelligence-dashboard/#over

> All figures are model outputs computed from the case dataset (Jan 2024 to Dec 2025). This is not a live feed.

## What it does

The dashboard helps management monitor four sales channels (General Trade, Modern Trade, E-commerce, Quick Commerce), understand why metrics move, and decide which planning strategy gives the best overall result.

| Screen | Purpose |
|---|---|
| Overview | One card per channel: fill rate, GMROI, cover against need, forecast error and the recommended action |
| Strategy simulator | Compare status quo, common cut and differentiated strategies. Shows contribution, GMROI, inventory, fill rate and a guardrail check per channel. A service-level selector (90%, 95%, 97.5%, 99%) tests how sensitive the answer is |
| Demand forecast | 13-week forecast with an 80% range and a backtest table of six models |
| Inventory health | Stock-outs and blocked or expired stock by month, and cover today against need |
| Supply risk | Supplier lateness and a buffer calculator showing how much cover supply variability forces |
| Promotions | Sales lift by channel and promotion type, with guidance on planning around promotions |
| Metric framework | Nine metrics in three tiers and the rule for resolving conflicts between them |

## Key result

Planning should share one engine across channels but set cover, service and promotion rules per channel.

- Stock above the cover each channel needs is about 45% of total stock (₹16.0 L of ₹35.3 L).
- A common cut that releases the same stock pushes Modern Trade to 1.7 weeks of cover against a need of 3.0, a guardrail breach.
- The differentiated plan releases the same stock with no breach.
- The result holds at service levels from 90% to 99%.

## Method

- **Data:** the eight supplied CSV files. Channel labels are mapped to four channels, duplicate order lines are removed, legacy SKU codes are mapped, and demand is defined as ordered quantity (104 full weeks kept).
- **Forecasting:** rolling-origin backtest (4 windows of 13 weeks, trained on past data only) of six models per channel. The lowest-error model per channel is used. Simple level models won on two years of history.
- **Cover need:** `L + z * sqrt(L * sd^2 + sL^2)` weeks, where L = 1.46 and sL = 0.87 weeks come from closed purchase orders, sd is the channel's weekly demand variation, and z follows the chosen service level. The 95% service level is a management choice and is the only parameter not taken from data.
- **GMROI:** annual contribution (file 07 margin) divided by stock at cost.

## Tools and AI use

- Analysis in Python (pandas, NumPy, SciPy, scikit-learn).
- Code was written and run with Claude (Anthropic) as the AI assistant. Every figure is computed from the supplied CSV files.
- The dashboard is a single self-contained HTML file with no external dependencies.

## Run locally

Open `index.html` in any modern browser. No build step or server is needed.

## Limits

- Two years of history is too short to learn a yearly seasonal pattern.
- Margins come from the case's economics file and are indicative.
- Promotion lift is a simple before/after comparison and does not remove trend or overlapping campaigns.
- The Overview and Inventory screens show needs at the 95% service level. Only the Strategy simulator responds to the service-level selector.
