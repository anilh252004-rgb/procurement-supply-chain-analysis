# Procurement & Supply Chain Analysis: Q1/2027 Campaign Plan

> **Simulated data - portfolio project.** The company, products, campaign, and targets are fictional. This report does not describe real business results.

**Prepared by:** Huỳnh Bội Ngọc, Purchasing Officer and Data Analyst (simulated roles), with support from AI tools

## 1. Executive Summary

This project plans a skincare campaign for Sapinelle, a fictional beauty brand, using simulated data. Skincare was the largest product group in 2026, with 41.8% of revenue. However, the 12 campaign products have only 393 units in stock, and eight may sell out before new stock arrives.

The plan is to order 878 units from two suppliers on January 4, 2027, and launch the campaign on February 22. The campaign targets 571 units, 20% more than in the same period of 2026. The total budget is 1,403.21, or 15.2% of target revenue.

## 2. Business Context and Objectives

### The company and its suppliers

Sapinelle is a fictional beauty brand with 100 skincare, haircare, and cosmetics products. It owns the brand but not a factory. Five suppliers work as contract manufacturers and make the finished products.

| Task | The company (brand owner) | Suppliers (contract manufacturers) |
|---|---|---|
| Product range and brand | Decides what to sell | - |
| Quality | Sets the defect limit, approves samples, and inspects deliveries | Make products within the limit |
| Production | Tells suppliers how many units it needs | Make the finished products |
| Purchasing | Compares suppliers and issues purchase orders | Confirm price, quantity, and delivery date |
| Stock and sales | Holds the stock and sells to customers | - |

The company buys finished products because it has no factory. Its work is to choose the right supplier, check quality, and keep enough stock. This model avoids the cost of a factory, but the company depends on its suppliers for quality and delivery.

**This model is an assumption.** The source file does not explain the relationship. It links each product to one supplier and gives a supplier lead time, a manufacturing time, and a shipping time. These details fit outsourced production.

**Real companies that outsource production**

Sapinelle is fictional, but many real companies use a similar model.

| Company | Products | How production works | Source |
|---|---|---|---|
| Nike | Footwear and apparel | Independent contract manufacturers make nearly all products. Factories in Vietnam made about 52% of NIKE Brand footwear in fiscal 2026. | [Nike 10-K, fiscal 2026](https://www.sec.gov/Archives/edgar/data/0000320187/000032018726000088/nke-20260531.htm) |
| e.l.f. Beauty | Cosmetics | The company relies on third-party manufacturers, mainly in China. | [e.l.f. Beauty 10-K, fiscal 2026](https://www.sec.gov/Archives/edgar/data/0001600033/000160003326000020/elf-20260331.htm) |
| Coolmate | Clothing (Vietnam) | Its own team designs products. Smaller factories make test orders, and larger factories increase production. | [Vietcetera interview, 2026](https://vietcetera.com/en/coolmate-ceo-pham-chi-nhu-building-a-national-brand-means-looking-beyond-branding) |
| Saigon Co.op | Retail private labels (Vietnam) | More than 100 Vietnamese producers supply its private-label products. | [Nhan Dan, sponsored article, 2026](https://nhandan.vn/hang-nhan-rieng-coop-them-gia-tri-cho-gio-hang-viet-post991053.html) |

Sources were checked on December 24-26, 2026. These companies are examples only. They have no connection to this project.

**The two campaign suppliers**

- **Supplier 1** made all 12 campaign products in 2026. It keeps seven of them, including the six hero products.
- **Supplier 4** already makes four other skincare products for the company. It takes over five supporting products, so the company must approve samples first.

### The problem and the objectives

The company wants to run a skincare campaign in Q1/2027. Stock is low, and suppliers differ in quality, speed, and cost. The purchasing team must decide what to order, from whom, and when.

This report answers four questions:

1. Which products should the campaign promote?
2. Which suppliers should provide them?
3. How many units should the company order, and when can the campaign start?
4. What are the main risks, and how can the company reduce them?

The campaign aims to sell 571 units from February 22 to March 31, 2027. This is 20% more than the 476 units sold in the same period of 2026.

## 3. Data Source, Simulation Method, and Assumptions

### Data source

The source is a public dataset, [Supply Chain Analysis on Kaggle](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) (by Harsh Singh, license CC0: Public Domain, checked on December 23, 2026).

The source file has 100 rows (one for each product) and 24 columns. It has no dates, no currency, and no product names. The source file was not changed.

### Simulation method

| Step | What was done |
|---|---|
| 1 | Source figures were treated as full-year totals for 2026 |
| 2 | Units sold, revenue, order quantities, production volumes, and costs were split into 12 months |
| 3 | Price, supplier, location, and other fixed details stayed the same for each product |
| 4 | Other numeric columns, such as defect rates and lead times, vary by up to 15% around the source value |
| 5 | A simulated year, 2025, was added at a level about 5% lower than 2026 |
| 6 | Fictional product names and codes were added |

The final file has 2,400 rows: 100 products x 24 months. It has no blank cells and no duplicate product-month pairs. The 2026 totals match the source: 46,099 units sold and 577,604.86 in revenue (a rounding difference of 0.04).

### Main assumptions

- **Seasonality:** skincare and cosmetics sell more in November and December, and haircare sells more in June and July. These patterns were chosen for the simulation.
- **Growth:** the increase of about 5% from 2025 to 2026 is not a finding.
- **Time units:** lead times and shipping times are in days.
- **Lead time:** `Lead time` and `Lead times` are separate columns in the source. This report uses `Lead time` as the supplier's lead time.

All analysis below uses 2026 data only.

## 4. Company Roles and Responsibilities

| Position | Main responsibility | Main KPI | Played by |
|---|---|---|---|
| Director | Approves the goal and the budget | Costs as % of revenue | AI (Claude) |
| Purchasing Officer | Evaluates suppliers and plans orders | Supplier defect rate, `Lead time` | **Me** |
| Production Manager | Agrees production volume and time with suppliers | `Manufacturing lead time` | AI (Claude) |
| Quality Control (QC) Manager | Tracks defects and inspections | Average defect rate | AI (Claude) |
| Warehouse & Logistics Manager | Controls stock and shipping | Products with low stock | AI (Claude) |
| Marketing & Sales Manager | Chooses products, customers, and message | Units sold | AI (Claude) |
| Data Analyst | Checks data and reports KPIs | Data checks passed | **Me** |

**My work:** I compared the suppliers in an Excel PivotTable, set the 2.30% defect target, chose the campaign, and decided to use two suppliers.
**AI support:** simulated the data, calculated the order plan, built the charts and the web dashboard, and drafted this report.

## 5. Key Findings

### Finding 1: Skincare is the largest product group

Skincare brought in 241,628.17, or 41.8% of 2026 revenue. It was the largest group in every month.

| Product type | Products | Revenue | Share | Average defect rate |
|---|---|---|---|---|
| Skincare | 40 | 241,628.17 | 41.8% | 2.29% |
| Haircare | 34 | 174,455.42 | 30.2% | 2.47% |
| Cosmetics | 26 | 161,521.27 | 28.0% | 1.92% |

![Monthly revenue by product type in 2026](charts/01_monthly_revenue.png)

### Finding 2: Quality checks need attention

The average defect rate was 2.25%. Of 1,200 monthly inspection results, 597 were "Pass", 300 were "Fail", and 303 were "Pending". The simulation linked these results to defect rates, so they show the size of the task, not a real cause.

### Finding 3: Stock is low for many products

In December 2026, 16 of 100 products had a stock level of 10 or less. The 12 campaign products had 393 units in stock, but they sold 1,206 units in Q1/2026.

## 6. Supplier Performance Analysis

| Supplier | Average defect rate | Average `Lead time` | `Costs` as % of revenue | Share of revenue |
|---|---|---|---|---|
| Supplier 1 | **1.80%** | **14.57** | 9.85% | 27.3% |
| Supplier 2 | 2.34% | 18.17 | 9.03% | 21.7% |
| Supplier 3 | 2.46% | 19.76 | **7.19%** | 16.9% |
| Supplier 4 | 2.33% | 15.15 | 10.86% | 15.0% |
| Supplier 5 | 2.59% | 17.88 | 8.74% | 19.1% |

*Bold = best result in the column.*

![Average defect rate by supplier in 2026](charts/02_supplier_defects.png)

**No supplier is best in every area.**

- **Supplier 1** has the lowest defect rate and the shortest lead time. However, its cost ratio is the second highest.
- **Supplier 3** has the lowest cost ratio, but the longest lead time. Its defect rate is above the 2.30% target.
- **Supplier 5** has the highest defect rate. It must cut this rate by about 11% to reach the target.

**Skincare only.** The campaign sells skincare, so the two chosen suppliers were also compared on skincare products alone.

| Skincare products | Supplier 1 | Supplier 4 |
|---|---|---|
| Average defect rate | 1.66% | 1.97% |
| Average `Lead time` | 12.99 | 18.46 |
| `Costs` as % of revenue | 9.54% | 7.44% |

These are the only two skincare suppliers under the 2.30% target.

**Decision:** Supplier 1 keeps the six hero products and one supporting product. Supplier 4 provides five supporting products, or 23.5% of the units ordered. This reduces dependence on one supplier. The trade-off is a longer lead time.

## 7. Q1/2027 Campaign Plan

**Campaign name:** Healthy Skin Reset
**Dates:** February 22 to March 31, 2027
**Main message:** "Reset your routine. Feel good in your skin."

| Goal | 2026 baseline | Target |
|---|---|---|
| Units sold in the campaign period | 476 | 571 (+20%) |
| Revenue in the campaign period | 7,709.83 | 9,251.79 (+20%) |
| Defect rate of each campaign product | 0.10% to 2.25% | 2.30% or lower |
| Stock-outs of hero products | Not measured | 0 |

The +20% target is a planning assumption, not a forecast.

**Products.** The campaign includes 12 skincare products with an average defect rate of 1.11%. This rate comes from Supplier 1's history. Six of them are hero products, with 2026 revenue above 7,000 and a defect rate below 1.50%:

- Daily Sunscreen SPF 50 (SKN-067)
- Gentle Foam Cleanser (SKN-034)
- Overnight Face Cream (SKN-014)
- Bright Glow Serum (SKN-064)
- Oil-Control Face Gel (SKN-053)
- Daily Face Wash (SKN-047)

**Customers.** Men are the primary audience, because they bring in 30.9% of revenue from the 12 products. No group has a majority, so the message includes all customers.

**Timeline**

| Date | Action | Owner |
|---|---|---|
| By January 3 | Approve orders, budget, and Supplier 4 samples | Director, Purchasing, QC |
| January 4 | Issue purchase orders | Purchasing |
| January 26 - February 17 | Receive and inspect nine products | Warehouse, QC |
| February 19 | Make the go/no-go decision | Purchasing, Director |
| February 22 - March 31 | Run the campaign | Marketing |
| March 8 - 14 | Review sales and adjust the plan | Marketing, Director |

The tenth product, Renewal Eye Cream (SKN-056), is due on February 25. Its current stock should last until about March 28.

## 8. Purchasing, Inventory, and Budget Plan

### Why the campaign starts in late February

New stock takes 36 days on average, from 22 to 52 days by product. If demand stays at the 2026 level, eight products may sell out before new stock arrives. The estimated shortage is 313 units, or 4,063.71 in revenue.

![Estimated units short before new stock arrives](charts/03_units_short.png)

### Order plan

| Product | Supplier | Stock | Arrival | Order quantity | Estimated spend |
|---|---|---|---|---|---|
| Overnight Face Cream (SKN-014) | Supplier 1 | 46 | Feb 17 | 97 | 161.53 |
| Gentle Foam Cleanser (SKN-034) | Supplier 1 | 1 | Jan 26 | 136 | 153.56 |
| Daily Face Wash (SKN-047) | Supplier 1 | 4 | Feb 12 | 174 | 104.98 |
| Light Day Moisturizer (SKN-052) | Supplier 1 | 66 | Feb 11 | 159 | 131.86 |
| Oil-Control Face Gel (SKN-053) | Supplier 1 | 99 | No order | 0 | 0.00 |
| Bright Glow Serum (SKN-064) | Supplier 1 | 83 | No order | 0 | 0.00 |
| Daily Sunscreen SPF 50 (SKN-067) | Supplier 1 | 12 | Feb 3 | 106 | 90.62 |
| Daily Body Lotion (SKN-015) | Supplier 4 | 10 | Feb 7 | 94 | 20.72 |
| Hydrating Toner (SKN-016) | Supplier 4 | 2 | Feb 13 | 49 | 106.29 |
| Renewal Eye Cream (SKN-056) | Supplier 4 | 24 | Feb 25 | 6 | 6.05 |
| Clay Face Mask (SKN-075) | Supplier 4 | 17 | Feb 12 | 16 | 18.41 |
| Lip Care Balm (SKN-086) | Supplier 4 | 29 | Feb 16 | 41 | 19.04 |
| **Total** | | **393** | | **878** | **813.06** |

**Order quantity = demand from arrival to March 31 + safety stock - stock left at arrival.** Safety stock covers 14 days of campaign demand.

### Budget

| Item | Amount | Share | How it is calculated |
|---|---|---|---|
| Purchasing | 813.06 | 57.9% | Order quantity x 2026 costs per unit produced |
| Marketing | 462.59 | 33.0% | 5% of target revenue (assumed) |
| Contingency | 127.56 | 9.1% | 10% of purchasing and marketing (assumed) |
| **Total** | **1,403.21** | **100%** | 15.2% of target revenue |

![Campaign budget by category](charts/04_budget.png)

Supplier 4's prices are not known. The purchasing budget uses the same cost per unit for both suppliers.

## 9. Risks and Mitigation

| Risk | Why it matters | Mitigation |
|---|---|---|
| New supplier for five products | Supplier 4 has not made these products before | Approve samples before ordering. If they are not approved by January 3, order all products from Supplier 1. |
| Tet holiday | Tet begins on February 6, 2027. Seven products are due between February 7 and February 17. | Get holiday closing dates in writing before January 4 |
| Stock-outs before the launch | Eight products may sell out | Ask for faster or partial delivery of the products with the largest shortages |
| Dependence on Supplier 1 | It provides 76.5% of the units ordered and all hero products | Review Supplier 4's results before giving it more volume |
| Defects close to the limit | Daily Body Lotion is at 2.25% and Light Day Moisturizer at 2.11% | Inspect these products first. Hold any batch above 2.30%. |
| Demand below target | The +20% uplift is an assumption | Review sales in March and reduce April orders if stock is high |

## 10. Recommendations and Limitations

### Recommendations

1. **Approve the order of 878 units by January 3.** A delay can move the launch, because new stock takes 36 days on average.
2. **Approve Supplier 4's samples and confirm Tet closing dates before ordering.** If the samples are not approved by January 3, Supplier 1 should take all orders.
3. **Hold any batch with a defect rate above 2.30%.** Defects can lead to extra costs and lost sales.
4. **Review sales on March 8-14 and adjust the April orders.** The +20% target is an assumption, so the company should check it against real demand.

### Limitations

- **Simulated data.** Monthly patterns, growth, and product names are not real.
- **No on-time delivery data.** The file has no promised or actual delivery dates, so on-time, in-full delivery (OTIF) cannot be measured.
- **Unclear costs.** The source does not define `Costs`. The cost ratio compares suppliers, but it does not show profit.
- **Price and revenue do not match.** Price x units sold is about four times the revenue in the source file. The figures were kept unchanged.
- **Small groups.** Each supplier has 15 to 27 products, so small differences may not be meaningful.
- **Missing purchasing information.** Open orders, supplier capacity, minimum order quantities, and Supplier 4's prices are unknown.
- **Tet risk.** It applies only if the company or its suppliers close for the holiday. The source file lists locations in India.
