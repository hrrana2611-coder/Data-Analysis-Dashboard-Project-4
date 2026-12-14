# ☕ Coffee Sales Analysis Dashboard (Excel)

An interactive Excel dashboard that analyses 3,547 coffee shop transactions (March 2024 – March 2025) to uncover revenue trends, best-selling drinks, peak sales hours and weekday patterns, and to support better inventory, staffing and promotion decisions.

---

## 🎯 Objectives

- Clean and prepare raw coffee sales data for analysis.
- Track total revenue, number of transactions and average sale value.
- Identify the best-selling and highest-revenue coffee products.
- Understand sales trends by month, weekday, hour and time of day.
- Find the busiest and slowest periods to plan staffing and stock.
- Help the business decide where to focus promotions and inventory.

---

## 📁 Dataset Used

- **File:** [Coffe_sales_project.xlsx](https://github.com/hrrana2611-coder/Data-Analysis-Dashboard-Project-4/blob/main/Coffe_sales_project.xlsx)

---

## ❓ Questions / KPIs Solved

1. What is the total revenue? **(112,245.58)**
2. How many transactions were made? **(3,547)**
3. What is the average sale value per transaction? **(31.65)**
4. Which coffee products generate the most revenue and sales?
5. How do sales change month by month?
6. Which weekday has the highest and lowest sales?
7. Which hours of the day are the busiest?
8. Which time of day (Morning, Afternoon, Evening, Night) earns the most?
9. How does each drink's average price compare?

---

## 💡 Key Insights

- **Total revenue:** 112,245.58 from 3,547 transactions, with an average sale of **31.65**.
- **Top product:** **Latte** earns the most revenue (26,875.30, about 24% of the total), followed by **Americano with Milk** (24,751.12, about 22%) and **Cappuccino** (17,439.14, about 16%). The top four drinks, which add **Americano** (14,650.26), bring in about 75% of revenue.
- **Most popular by orders:** Americano with Milk sells the most cups (809), ahead of Latte (757).
- **Lowest performer:** **Espresso** earns only 2,690.28 (about 2.4% of revenue) and has the lowest average price (20.85).
- **Busiest hour:** **10 AM** has the most transactions (328) and the highest revenue (10,198.52), followed by 4 PM and 11 AM.
- **Best time of day:** **Morning** leads with 35,929.20 in revenue, then Afternoon (29,098.20), Evening (23,854.20) and Night (23,363.98).
- **Best weekday:** **Tuesday** earns the most (18,168.38), while **Sunday** is the slowest (13,336.06).
- **Peak month:** **October 2024** is the strongest month with 13,891.16 from 426 transactions. February 2025 is next (13,215.48). April 2024 is the weakest (5,719.56).
- **Payments:** all transactions were paid by **card**, so there is no cash vs. card split to analyse.

---

## ⚙️ Process of the Project

1. **Data Collection:** Loaded the raw coffee sales data into Excel.
2. **Data Cleaning:** Checked for missing values and duplicates and fixed data types (none were found).
3. **Data Preparation:** Created helper columns for `Weekday`, `Month`, `year`, `Time_of_Day`, `Day Time` and the sort keys `Weekdaysort` and `Monthsort`.
4. **Pivot Tables:** Built pivot tables for revenue by coffee type, weekday, month, time of day and a coffee-by-weekday matrix.
5. **KPI Calculation:** Calculated total revenue, total transactions and average sale value.
6. **Dashboard Creation:** Combined the pivot tables, charts and slicers into one interactive dashboard.
7. **Insight Generation:** Interpreted the results to draw business recommendations.

---

## 🖼️ Dashboard Preview

*Dashboard image: [Coffee_sales_dashboard.png](https://github.com/hrrana2611-coder/Data-Analysis-Dashboard-Project-4/blob/main/Coffee_sales_dashboard.png)*

---

## ✅ Conclusion

Coffee sales are concentrated in a few products and in clear time patterns. Latte, Americano with Milk and Cappuccino bring in over 60% of revenue, mornings (especially 10 AM) are the busiest period, and Tuesday is the strongest weekday while Sunday is the weakest. Sales also vary a lot by month, with October 2024 as the peak.

**Recommendations:**
- Keep Latte, Americano with Milk and Cappuccino well stocked, especially before the 10 AM peak.
- Schedule more staff in the morning and on Tuesdays and Mondays.
- Run promotions or combo offers on Sundays and in evening and night slots to lift slower periods.
- Review Espresso: promote it, bundle it, or reconsider its place on the menu.
- Study what drove October 2024 and February 2025 and repeat those campaigns or conditions.
- Offer cash or other payment options only if the business wants to widen access, since all current sales are card-based.

---

## 👤 Author

**Harsh Rana**
GitHub: [@hrrana2611-coder](https://github.com/hrrana2611-coder)

⭐ If you found this project useful, consider giving the repository a star!
