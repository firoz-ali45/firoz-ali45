# Controls Matrix

| Risk | Control | Evidence |
|---|---|---|
| Paying without receiving | Three-way proof gate before PAY status | GRN + invoice + POS entry match |
| Discount leakage | Manager authority for open discount; daily discount % by branch/cashier | Discount report |
| Void abuse | Void % tracked by branch, anomaly flagged vs chain | Void report |
| Stock-out of king product | Critical-item list with days-of-cover, warehouse-zero alert | Inventory feed |
| Stale data decisions | Freshness stamp; data older than 48h = recheck, no decision | Report header |
| Duplicate supplier docs | Duplicate scan, originals retained, no silent deletion | Document register |
