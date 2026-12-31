# Amazon India | Integrated Demand Forecasting & Supply Planning

### End-to-End Supply Chain Analytics Portfolio Project

**Tools:** Microsoft Excel, Power Query, PivotTables, Excel Dashboards

## Project Overview

This independent case study demonstrates how historical shipment data can support demand forecasting, inventory analysis, and replenishment planning.

The project integrates two key supply chain functions:

1. **Demand Planning:** Forecasting weekly SKU-level shipments and evaluating forecasting accuracy.
2. **Supply Planning:** Translating forecasts into simulated inventory requirements, safety stock, reorder points, and replenishment priorities.

## Key Results

| KPI | Result |
|---|---:|
| Products Analyzed | 10 SKUs |
| Historical Analysis Period | 12 weeks |
| Forecasted Weekly Shipments | 311 units |
| Average MAE Improvement vs. Naive | 27.1% |
| Initial Net Inventory Shortage | 80 units |
| Calculated Safety Stock | 440 units |
| Simulated Planned Replenishment | 761 units |
| SKUs with Potential Stockout Risk | 6 |
| Urgent Replenishment Priorities | 2 |

## Methodology

### Phase 1 — Demand Forecasting

- Imported and cleaned historical Amazon India order data using Power Query.
- Aggregated shipment quantities into complete SKU-level weeks.
- Evaluated Naive Forecasting, 3-Week Moving Average, and Simple Exponential Smoothing.
- Compared forecast performance using Mean Absolute Error (MAE).
- Selected the lowest-MAE method for each SKU and generated one-week-ahead forecasts.

### Phase 2 — Inventory & Supply Planning

- Integrated the shipment forecasts with simulated stock-on-hand and incoming inventory.
- Calculated inventory position and net replenishment requirements.
- Estimated safety stock using historical shipment variability and assumed supplier lead times.
- Calculated reorder points and planned replenishment quantities.
- Evaluated inventory coverage, potential stockout exposure, and replenishment priorities.

### Phase 3 — Reporting & Visualization

Developed Excel dashboards covering:

- SKU-level shipment forecasts and forecasting accuracy.
- Planned replenishment quantities by SKU.
- Inventory risk classification.
- Replenishment priority distribution.

A Power BI demand forecasting dashboard was also developed separately.

## Key Business Insights

- The 3-Week Moving Average delivered the lowest average MAE among the three forecasting methods evaluated.
- Replenishment requirements differed from forecast demand because inventory availability, supplier lead times, safety stock, and planning horizons were considered.
- Six SKUs were flagged for potential stockout exposure, with two requiring urgent replenishment review.
- SKU-level analysis demonstrated why aggregate inventory figures alone may not be sufficient for replenishment decisions.

## Project Limitations

This is an independent educational case study, not an official Amazon project.

Historical shipment records were used for the forecasting analysis. Inventory balances, supplier lead times, service-level targets, and replenishment policies were simulated for learning purposes.

The 761-unit replenishment result is an illustrative order-up-to calculation, not a mathematically cost-optimized purchasing plan. Shipment quantities may also differ from unconstrained customer demand.

## Author

**Md Ali Murtuza**

M.Sc. Business Administration – Supply Chain Management  
University of Cologne, Germany

**Focus Areas:** Demand Planning | Supply Planning | Inventory Management | Supply Chain Analytics
