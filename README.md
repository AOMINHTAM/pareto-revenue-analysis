# 📊 TeddyWorld — Revenue Contribution Analysis via Pareto Principle (80/20)

> 🌐 **Portfolio Case Study:** [View full Case Study & Inventory Caveats →](https://aominhtam-portfolio.vercel.app/projects/pareto-revenue.html)

An e-commerce revenue concentration case study exploring product sales using the **Maven Fuzzy Factory ("TeddyWorld" simulated scenario)** dataset (**32,313 orders**, Mar 2012 – Mar 2015, USD). Applies the **Pareto Principle (80/20 Rule)** after deducting item refunds to identify core revenue-driving SKUs and dependency risks.

---

## 📦 Dataset & Scope

* **Project Type:** Personal Project / Simulated Business Case (*"TeddyWorld"*)
* **Dataset Source:** Maven Fuzzy Factory Teaching Dataset (`orders`, `order_items`, `order_item_refunds`, `products`)
* **Scale & Range:** `32,313` orders &bull; Mar 2012 – Mar 2015 (3 Years) &bull; USD ($)
* **Metric Definitions:** `Net Revenue = Gross Revenue (price_usd) - Refunds`; `Gross Margin = price_usd - cogs_usd`. *(No inventory storage or warehouse holding-cost columns exist in this dataset.)*

---

## 🎯 1. Business Context & Objectives

* **Business Context:** TeddyWorld retails a 4-SKU plush toy catalog (Maven Fuzzy Factory teaching dataset). Management needed to assess portfolio revenue concentration to optimize marketing budget allocation and warehouse stock policies.
* **Core Objectives:**
  * Calculate accurate Net Revenue after refunds (*Net Revenue = Gross Revenue - Refunds*).
  * Determine the cumulative revenue contribution per SKU.
  * Segment products based on Pareto thresholds (Top 80% Core vs. Bottom 20% Tail).
  * Deliver actionable strategic recommendations for inventory management and sales operations.

---

## 🛠️ 2. Tech Stack & Tools

* **Language:** Python 3.x
* **Key Libraries:**
  * `pandas` / `numpy`: Data wrangling, table merges, and cumulative sum (`cumsum`) computations.
  * `matplotlib` / `seaborn`: Dual-axis Pareto chart visualization (Bar chart for sales + cumulative percentage line).
* **Environment:** Jupyter Notebook

---

## 📈 3. Key Findings & Pareto Analysis

![Dual-axis Pareto 80/20 chart of SKU Net Revenue After Refunds across 32,313 orders (4-SKU catalog)](images/pareto_revenue.png)


### Cumulative Revenue Contribution Breakdown

| Rank | Product Name | Units Sold | Net Revenue ($) | Share (%) | Cumulative (%) | Pareto Segment |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | The Original Mr. Fuzzy | 24,226 | 1,149,220 | 62.0% | 62.0% | **Top 80% (Core)** |
| **2** | The Forever Love Bear | 5,796 | 339,963 | 18.3% | 80.4% | **Top 80% (Core)** |
| **3** | The Birthday Sugar Panda | 4,985 | 215,417 | 11.6% | 92.0% | **Bottom 20% (Tail)** |
| **4** | The Hudson River Mini bear | 5,018 | 148,570 | 8.0% | 100.0% | **Bottom 20% (Tail)** |

> **80/20 Rule Context (4-SKU Catalog):** Across the 32,313-order Maven Fuzzy Factory catalog (`$1,853,171` total net revenue after deducting `$85,339` in refunds from `$1,938,510` gross sales), **2 of 4 SKUs** account for **80.4% of Net Revenue After Refunds** (*note: notebook exploratory cells print gross `price_usd`; this table reconciles Net Revenue = `order_items.price_usd - order_item_refunds.refund_amount_usd`. Individual SKU net revenue values are rounded to the nearest dollar, so the four displayed rows sum to `$1,853,170` vs. the exact `$1,853,171` total.*).

---

## 💡 4. Business Insights & Engineering Notes

* **Portfolio Dependency Risk:** The business relies heavily on a single SKU (*The Original Mr. Fuzzy* at **62.0%** of net revenue). Any supply chain disruption or quality issue with this SKU poses a severe risk to cash flow.
* **Underperforming Long Tail (Inventory Caveat):** Tail SKUs contribute a small share of net revenue and gross margin (`price_usd - cogs_usd`); because the dataset contains no warehouse-holding or storage-cost data, these items are flagged for assortment/margin review rather than assumed storage waste.
* **Technical Considerations:**
  * Refund records must be subtracted prior to grouping to prevent gross revenue inflation.
  * Data must be strictly sorted in descending order (`sort_values(ascending=False)`) before computing `.cumsum()` for cumulative percentage curves.

---

## 🚀 5. Proposed Inventory & Ad-Spend Experiments

1. **Prioritized Safety Stocks:** Implement tighter safety-stock buffers and supplier lead-time monitoring for the Top 2 core SKUs (**80.4%** net revenue share) to reduce stockout exposure.
2. **Tail-SKU Bundling:** Test pairing low-velocity accessories with high-traffic plush items to accelerate tail SKU turnover without margin-eroding clearance cuts.
3. **Hypothesis — Paid Ad Weighting (70–80%):** Test allocating 70–80% of paid acquisition spend toward Top 2 core revenue drivers while monitoring marginal **Incremental ROAS** and **Inventory Turnover** so tail-SKU discovery is not starved.

---

## ⚙️ 6. How to Reproduce

1. Clone the repository:
   ```bash
   git clone https://github.com/AOMINHTAM/pareto-revenue-analysis.git
   cd pareto-revenue-analysis
   ```
