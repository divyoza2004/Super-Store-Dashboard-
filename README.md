# Power BI Practical Report 1: Superstore Sales Dashboard

## Objective

Build a clean, interactive sales dashboard in Power BI Desktop using the Superstore dataset. The work covers connecting data, cleaning it in Power Query, creating KPI cards and charts, adding slicers and filters, formatting the report, and setting up visual interactions.

---

## ▶ Demo Video

<a href="https://drive.google.com/file/d/1nbVZaQ3YuRXYZnbgz7qX1-A7oWOnN7sA/view?usp=sharing" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/▶-Watch%20Demo%20Video-181717?style=for-the-badge&logo=github&logoColor=white" alt="Watch Demo Video" />
</a>


## Task 1: Connect to Data Source
1. Open Power BI Desktop → **Home → Get Data → Excel/CSV**.
2. Browse and select the Superstore file.
3. Preview the data in the Navigator window.
4. Click **Transform Data** to open Power Query Editor.

## Task 2: Explore Power Query Editor
1. Identify the Queries Pane (left), Data Preview (center) and Applied Steps (right).
2. In the **View** tab, enable Column Quality, Column Distribution and Column Profile.
3. Watch the Formula Bar, which shows the M code for each step.

## Task 3: Table Transformations
1. **Rename columns:** right-click header → Rename (e.g., `Sub-Category` → `Sub Category`). Rename at least 3.
2. **Change data types:** Order Date → Date; Sales, Discount, Profit → Decimal; Quantity → Whole Number.
3. **Remove nulls:** check Sales and Profit; use column filter or **Remove Rows → Remove Blank Rows** if nulls exist.
4. **Filter rows:** in Segment, keep only *Consumer* and *Corporate* (untick *Home Office*).
5. **Split column:** select Order ID → **Split Column → By Delimiter** → `-` to get the region code.
6. **Remove columns:** delete Row ID, Country and Postal Code.
7. **Close & Apply:** Home → Close & Apply to load the data into the model.

## Task 4: Explore Fields Pane
1. In Report View, check the Fields Pane (right) for all tables and columns.
2. Note Σ icons (numeric, auto-aggregate) versus Abc icons (text).
3. Drag **Sales** onto the canvas and see it auto-create a visual.

## Task 5: Explore Visualizations Pane
1. Find the Visualizations Pane (right, above Fields).
2. Hover over icons to learn the types: Card, Bar Chart, Table, Slicer, Pie Chart, etc.
3. Click an empty canvas area, then click the **Card** icon to insert a blank card.

## Task 6: Create KPI Cards
1. Card 1: drag **Sales** → Total Sales (Sum).
2. Card 2: drag **Profit** into a new Card.
3. Card 3: drag **Quantity** into a new Card.
4. Card 4: drag **Discount** into a new Card → change aggregation to **Average**.
5. Place all 4 cards in a row at the top of the page.

## Task 7: Create Bar Charts
1. Clustered Bar: **Axis** = Category, **Values** = Sales.
2. Clustered Bar: **Axis** = Region, **Values** = Profit.
3. Turn on **Format → Data Labels** for both charts.
4. Click the ellipsis (…) → **Sort descending**.

## Task 8: Visual Formatting
1. Give every visual a meaningful title (e.g., *Total Revenue by Product Category*).
2. Set bar colours: Red `#CC0000` (primary), Charcoal `#4A4A4A` (secondary).
3. Format data labels: font size 10 pt; display units K/M if needed.
4. Format KPI card values: 28 pt, bold, Charcoal.
5. Add a subtitle on at least 1 visual (e.g., *FY 2024 · Consumer & Corporate Segments*).
6. Turn off vertical gridlines on the bar charts.

## Task 9: Add Slicers
1. Slicer 1: drag **Region** → style Tile or Dropdown.
2. Slicer 2: drag **Category** → style List or Dropdown.
3. Place both slicers in a horizontal bar below the header.
4. Test: select a region and verify all visuals filter.

## Task 10: Configure Filter Panel
1. **Page-level filter:** Ship Mode = *Standard Class* and *Second Class*.
2. **Visual-level filter:** on one bar chart, Sub-Category → Top N = 5 by Sales.
3. Verify the filters work correctly and do not conflict with the slicers.

## Task 11: Report Page Formatting
1. Format pane → Page → Size → **16:9 (1280 × 720)**.
2. Canvas background → colour `#F5F5F5` (light grey).
3. View tab → enable **Snap to Grid** and **Gridlines**.
4. Align all visuals with consistent spacing using alignment guides.
5. Add a new page and insert a **Table** visual with detailed order data.

## Task 12: Apply Theme
1. View → **Themes** → select a built-in professional theme.
2. Verify that colours and fonts update across all visuals.

## Task 13: Configure Visual Interactions
1. Select the **Sales by Category** bar chart (source visual).
2. Go to **Format → Edit Interactions**.
3. On *Profit by Region*, click the **Filter** (funnel) icon.
4. On the KPI cards, click **Highlight** or **None**.
5. Test: click the *Technology* bar and check that other visuals respond.
6. Repeat for at least 2 more source visuals (3+ visual pairs in total).

---

## Final Output
A two-page Power BI report: a dashboard page (KPI cards, bar charts, slicers, theme, filters) and a detail page (order data table).

<img width="1060" height="594" alt="image" src="https://github.com/user-attachments/assets/572c3feb-654f-4a5f-8133-d31bf23ab2ef" /> <br>
<img width="1074" height="591" alt="image" src="https://github.com/user-attachments/assets/2725135d-77d6-4700-841f-acbc56350476" /> <br> 
<img width="1058" height="590" alt="image" src="https://github.com/user-attachments/assets/bd879715-1504-440c-9a2c-aa453c6e7ab8" />



