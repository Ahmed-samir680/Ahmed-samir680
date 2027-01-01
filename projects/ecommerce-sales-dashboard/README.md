# Executive Sales Dashboard

A Power BI report built by Ahmed Samir on 5,000 e-commerce orders (4 Oct 2023 to 3 Oct 2025). It shows how much the business sells, how much profit it keeps, and where, in which products and through which payment modes.

![Welcome page](screenshots/welcome.webp)
![Overview page](screenshots/overview.webp)
![Products page](screenshots/products.webp)
![Markets page](screenshots/markets.webp)

## Headline numbers
| Measure | Value |
|---|---|
| Total sales | 533.67M |
| Total profit | 79.71M |
| Profit margin | 14.9% |
| Orders | 5,000 |
| Units sold | 14,963 |
| Average order value | 106.73K |
| Effective discount | 10.0% |

The data does not state a currency.

## What is inside
- `Data/02_Cleaned_Data.xlsx`: the order data (14 columns, 4 regions, 20 cities, 10 categories, 50 sub-categories).
- `Ecommerce.pbip`: the Power BI project. Open it in Power BI Desktop and choose **Refresh now** on first open.
- `Ecommerce.SemanticModel/`: the data model. A `Sales` fact table linked to `Product`, `Geography`, `Payment` and `Calendar` dimensions.
- `Ecommerce.Report/`: four pages (Welcome, Overview, Products, Markets) and the AS emblem artwork.

## DAX measures
Total Sales, Total Profit, Profit Margin, Orders, Units Sold, Average Order Value, Gross Sales, Discount Value, Effective Discount, Sales Prior Year and Sales YoY %.

## What the data shows
- North is the top region with 143.6M in sales (26.9%). South is lowest at 123.2M.
- Home Decor leads the categories at 57.2M. Groceries is lowest at 47.9M.
- Net Banking is the most used payment mode with 111.5M in sales, just ahead of COD at 108.9M.
- Monthly sales mostly sit between 20M and 26M. October 2025 looks like a drop only because the data stops on 3 October.

If you move the folder, update `File.Contents` in the Sales, Product, Geography and Payment tables to point to `Data/02_Cleaned_Data.xlsx`.

Part of the portfolio: https://ahmed-samir680.github.io/Ahmed-samir680/#ecommerce-sales
