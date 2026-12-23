# Warehouse Process Analytics

Power BI report that shows warehouse managers the big picture and shows warehouse staff the pay they have earned from completed work.

## Business context
The warehouse was moving from manual document entry in 1C to barcode scanning. The report showed process by process how much work came from RF scanners and how much from 1C, which helped the warehouse head move all processes to scanners smoothly and with confidence.

## Report pages
1. Key metrics: completed work by process, source system share, daily trend
2. Staff workload: shown on a TV in the warehouse, earnings by employee
3. By employee and hour: drill-through for a selected day
4. Details: drill-through to task and product level

## Tech
Power BI, Power Query (SQL Server), DAX, dynamic metric and period selection

## Files
- WarehouseProcessAnalytics.pbit: report template. Connection parameters are replaced with placeholders, so it will not refresh without your own data source.
- screenshots/: report pages
- Warehouse Process Analytics carousel.pdf: summary

## Note
All names, products and task numbers are fictional demo data. Amounts are in conditional currency units.

![Key metrics](screenshots/key-metrics.png)
