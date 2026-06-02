# 📊 Superstore Sales Dashboard — Data Analyst Internship Task 2

> **Data Visualization and Storytelling** using the Superstore dataset.

---

## 🎯 Objective

Create a compelling data story through interactive visualizations that reveal key business insights from the Superstore sales dataset (2021–2024).

---

## 🖥️ Live Dashboard

Open `index.html` directly in any browser — **no installation required**.

---

## 📁 Project Structure

```
superstore-dashboard/
├── index.html          ← Full interactive dashboard (self-contained)
├── README.md           ← Project documentation (this file)
└── data/
    └── superstore_summary.md   ← Key metrics and data notes
```

---

## 📊 Visualizations Included

| Chart Type | Purpose |
|---|---|
| **Line Chart** | Monthly Sales & Profit Trend (2021–2024) |
| **Donut Chart** | Sales breakdown by Category |
| **Grouped Bar** | Sales & Profit by Region |
| **Horizontal Bar** | Profit by Sub-Category (winners vs losers) |
| **Pie Chart** | Revenue split by Customer Segment |
| **Scatter Plot** | Discount rate vs Profit correlation |
| **Stacked Bar** | Quarterly performance by Segment |
| **Data Table** | Top 10 Products by Sales |

---

## 🔍 Key Business Insights

1. **Technology dominates** — 36.4% of total sales ($836K) with the highest revenue per order.
2. **Tables and Bookcases consistently lose money** despite decent sales volume — pricing and discount strategy needs review.
3. **West region outperforms** all others in both sales ($725K) and profit margin (~15%).
4. **Discounts above 30% almost always lead to losses** (clearly visible in scatter plot).
5. **Consumer segment** accounts for 51% of revenue — a critical segment to retain.
6. **Q4 is the strongest quarter** across all segments — seasonal demand peaks in Nov–Dec.

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| **HTML5 / CSS3** | Dashboard structure and styling |
| **JavaScript (ES6+)** | Data processing and interactivity |
| **Chart.js v4.4** | All charts and visualizations |
| **Google Fonts** | Syne + DM Mono typography |

> **Why not Tableau/Power BI?** This dashboard replicates all required chart types using free, open-source tools (Chart.js) accessible to everyone — no licenses needed.

---

## 📌 Dataset

- **Name:** Superstore Sales Dataset
- **Source:** [Kaggle — Sample Superstore](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Period:** 2021–2024
- **Records:** ~9,994 orders
- **Fields used:** Sales, Profit, Discount, Category, Sub-Category, Region, Segment, Order Date

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/superstore-dashboard.git

# Navigate into folder
cd superstore-dashboard

# Open in browser (no server needed)
open index.html   # macOS
# OR double-click index.html on Windows/Linux
```

---

## 💡 Design Decisions

- **Dark theme** chosen for reduced eye strain and better contrast on data visualizations
- **Color coding:** Green = profit, Red = loss — consistent across all charts
- **Minimal clutter** — no unnecessary gridlines, clean legends
- **KPI cards** at top for immediate executive summary
- **Insights section** converts visuals into business language

---

## ❓ Interview Q&A (Task Reference)

**Q1. What is the importance of data visualization?**  
Data visualization transforms raw numbers into visual patterns that humans can quickly understand. It accelerates decision-making, reveals trends invisible in spreadsheets, and communicates findings to non-technical stakeholders effectively.

**Q2. When do you use a pie chart vs bar chart?**  
Use a **pie chart** when showing part-to-whole relationships with ≤5 categories (e.g., segment revenue split). Use a **bar chart** when comparing values across categories or over time (e.g., sales by region) — bars are easier to compare precisely.

**Q3. How do you make visualizations more engaging?**  
Use consistent color palettes, meaningful titles, annotations on key data points, interactive tooltips, and a clean layout. Tell a story — lead with the "so what," not just the chart.

**Q4. What is data storytelling?**  
Data storytelling is the practice of combining data, visuals, and narrative to communicate insights in a way that drives action. It's not just showing charts — it's explaining what the data means and why it matters.

**Q5. How do you avoid misleading visualizations?**  
Always start Y-axis at zero for bar charts, avoid 3D effects, use consistent scales, label axes clearly, and never cherry-pick data. Distinguish correlation from causation in narratives.

**Q6. What are best practices in dashboard design?**  
Show KPIs first (top), use a Z-pattern layout, limit color palette to 3–4 colors, group related charts, avoid clutter, use tooltips for detail, and ensure mobile responsiveness.

**Q7. What tools have you used for visualization?**  
Chart.js, Power BI, Tableau (Public), Python (matplotlib, seaborn, plotly), and Excel pivot charts. For this project, Chart.js was chosen for its zero-cost, browser-native interactivity.

---

*Data Analyst Internship · Task 2 · Elevate Labs*
