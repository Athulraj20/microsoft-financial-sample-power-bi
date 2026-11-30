# Microsoft Financial Sample | Sales and Profit Analysis

A Power BI portfolio project that follows sales and profitability from MySQL data preparation to a two-page dashboard.

## Report pages

- **Sales Overview** compares monthly sales and profit, discount bands, quarterly product mix, and profit across products and customer segments.
- **Sales Growth & Market Mix** compares sales by month, product, country, discount band, and customer segment.

## Findings from the cleaned sample

| Metric | Value |
| --- | ---: |
| Net sales | 118,726,350.26 |
| Total profit | 16,893,702.25 |
| Profit margin | 14.23% |
| Discount rate | 7.20% |

All six products generated a profit overall. In the Enterprise segment, all six made a loss, with Carretera recording the largest loss at 222,711.87.

## Preview

**Sales Overview**

![Sales Overview screenshot](preview/sales-overview.png)

**Sales Growth & Market Mix**

![Sales Growth and Market Mix screenshot](/previewmarket-mix.png)

**Report note.** The screenshots and supplied PBIX show 223.9 on the Profit Margin card. The verified overall margin is 14.23%, calculated as total profit divided by total net sales. The supplied report version needs that card rebound to the weighted margin measure.

## Open the report

Download [Microsoft Financial Sample.pbix](Microsoft%20Financial%20Sample.pbix) and open it in Power BI Desktop. To refresh against your own source, update the source path in Power Query.

Data source: [Microsoft Financial Sample workbook](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download).
