# Automotive SCM Control Tower — RM Visibility, Line Coverage & Expediting

End-to-end Supply Chain Management analytics project built with **Excel, SQL (SQLite), Python (Pandas, NumPy, Matplotlib, Scikit-learn), and Power BI**. Using a synthetic automotive stamping dataset (**254 parts, 43 assemblies, 7 vehicle models, 8 Tier-1 suppliers, 10 steel grades**), this project tracks supplier-end Raw Material (RM) against a **15-day norm** and plant-end Finished Goods (FG) against a **3-day norm** to prevent assembly line stoppages.

---

## 1. Source Excel Tracker (`RM_Tracker.xlsx`)

> **Download / View Excel File:** [`RM_Tracker.xlsx`](RM_Tracker.xlsx) *(Click the link, then click **Download raw file** on GitHub to open in Excel)*

The operational workbook models Tier-1 supplier RM reconciliation and automatic assembly stoppage tracking across **3 structured sheets**:

| Sheet Name | What It Contains |
| :--- | :--- |
| **`RM at suppplier end`** | Master tracker for all **254 parts** (including **76 shared parts** across two assemblies), vehicle demand table (7 models, 26 working days/month), opening RM stock, receipts, consumption, and live RM/FG/Total coverage formulas. |
| **`Assembly_Stoppage_Tracker`** | Auto-updating line-stoppage monitor across all **43 assemblies** (`ASM-001` to `ASM-043`), identifying each assembly's bottleneck part, exact stop date, and shortage root cause (Both Short / RM Short Only / FG Short Only / Sufficient). |
| **`Data_Dictionary`** | Complete field-level documentation covering data types, business rules, and Excel formula logic. |

---

## 2. Power BI Executive Dashboard (`SCM_Control_Tower`)

> **Download Power BI Report:** [`SCM_Control_Tower.pbix`](SCM_Control_Tower.pbix)  


### Page 1 — SCM Control Tower: RM Expediting & Line Coverage
![SCM Control Tower](/page1_control_tower.png)

### Page 2 — Inventory Health Quadrant & Supplier RM Shortfall
![Inventory Health and Supplier Shortfall](/page2_expedite_planner.png)

### Page 3 — All 254 Parts Live Status (Interactive Decomposition Tree)
![All 254 Parts Live Status](/page3_parts_status.png)

## 3. Python, SQL & Machine Learning Project (`Simple_SCM_Foundations_Project.ipynb`)

> **View Notebook on GitHub:** [`Simple_SCM_Foundations_Project.ipynb`](Simple_SCM_Foundations_Project.ipynb)

### Business Objective
Automate manual Excel-based supplier tracking into a repeatable **Google Colab** workflow that cleans raw plant data, quantifies exact steel shortfall tonnage, answers core procurement questions in SQL, visualizes inventory health, flags RM shortage risk with Machine Learning, and exports a daily buyer follow-up sheet.

### Tech Stack
- **Data Cleaning & KPI Engineering:** Python (`pandas`, `numpy`)
- **Database Querying:** SQL (`sqlite3` in-memory relational table)
- **Visualization:** `matplotlib`
- **Machine Learning:** `scikit-learn` (`train_test_split`, `StandardScaler`, `LogisticRegression`)

### End-to-End Pipeline (6 Steps)

| Step | Library / Tool | What It Does |
| :--- | :--- | :--- |
| **1. Data Ingestion & Cleaning** | `pandas` | Reads `RM at suppplier end` (`skiprows=10`), removes the bottom `TOTAL / AVG` footer by filtering `PT-` part IDs, selects 14 clean columns, and verifies zero missing values across core inventory fields. |
| **2. SCM KPI Engineering** | `numpy` | Calculates `Daily_RM_kg`, clamps `RM_Shortfall_MT` at `0` using `np.maximum()` to prevent negative shortfalls on surplus stock, builds binary `RM_Short` (`<15d`) and `FG_Short` (`<3d`) flags with `np.where()`, and creates upstream stock ratios (`Opening_Days`, `Received_Days`). |
| **3. Core SQL Analytics** | `sqlite3` | Loads the cleaned dataset into `rm_inventory` and executes **3 business queries**:<br>• **Query 1 (`GROUP BY`, `COUNT`, `SUM`, `AVG`):** Supplier RM risk scorecard ranked by shortfall MT.<br>• **Query 2 (`CASE WHEN`):** Part classification into Critical (Both Short), RM Short Only, FG Short Only, and Healthy.<br>• **Query 3 (`WHERE`, `ORDER BY`, `LIMIT`):** Top 10 critical parts requiring immediate expediting. |
| **4. Visual Diagnostics** | `matplotlib` | Produces **2 executive charts**: a horizontal bar chart of **RM Shortfall by Supplier (MT)** and a **254-part RM vs. FG Coverage Scatter Plot** marked with 15-day RM and 3-day FG norm lines. |
| **5. Shortage Risk Modeling** | `scikit-learn` | Trains a **Logistic Regression** classifier (`class_weight='balanced'`, 75/25 stratified split, `StandardScaler`) to predict **RM Shortage (`<15 days`)** using only 3 upstream inputs (`Opening_Days`, `Received_Days`, `Daily_RM_kg`)—deliberately excluding `RM_Coverage_Days` to avoid **data leakage**. |
| **6. Automated Action Output** | `pandas` | Filters all **32 parts below norm**, sorts by lowest RM coverage first, and exports **`Priority_Shortage_List.xlsx`** for daily supplier follow-ups. |

### Machine Learning Model Performance (Test Set)
- **Test Accuracy:** **96.9%**
- **RM Shortage Recall:** **100%** (caught `6/6` RM-short parts in the test set, with only `2` false alarms)
- **Model Interpretability (Weights):** `Opening_Days` (`-3.34`) and `Received_Days` (`-2.84`) carry strong negative weights—confirming that higher opening stock and timely steel coil receipts directly reduce shortage risk.

### How to Run the Notebook in Google Colab
1. Open [`Simple_SCM_Foundations_Project.ipynb`](Simple_SCM_Foundations_Project.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Upload `RM_Tracker.xlsx` into the Colab session sidebar (or update `FILE_PATH` in Step 1 to the raw GitHub URL of `RM_Tracker.xlsx`).
3. Click **Runtime → Run all** to execute the full SQL, Python, Matplotlib, and Scikit-learn workflow and generate `Priority_Shortage_List.xlsx`.

---

## Conclusion & Business Impact

Managing automotive stamping supply chains manually in spreadsheets often leaves procurement teams reacting *after* a shortage hits the production line. This project demonstrates how combining **hands-on supply chain domain knowledge** with **Excel, SQL, Python, Machine Learning, and Power BI** turns raw supplier inventory data into a proactive **SCM Control Tower**:

- **Faster Daily Decision-Making:** Replaces manual spreadsheet reconciliation across **254 parts** and **43 assemblies** with automated KPIs, instantly surfacing the **32 at-risk assemblies** and exact **line-coverage days** for every vehicle model.
- **Targeted Steel Expediting:** Shifts buyers from chasing every vendor equally to prioritizing the **13.26 MT** emergency RM shortfall—showing that just **2 steel grades (`CRCA-EDD` and `SPFH-590`)** and **3 Tier-1 suppliers** drive the bulk of stoppage exposure.
- **End-to-End Analytics Workflow:** Connects messy real-world Excel ingestion (`pandas`/`numpy`), relational reporting (`sqlite3`), leakage-free risk flagging (`scikit-learn`), and interactive executive storytelling (`Power BI`) into a single repeatable pipeline.

### Future Enhancements (Scaling to Production)
- **Historical Trend & OTIF Tracking:** Store daily snapshots in PostgreSQL/SQL Server to measure supplier lead-time variability and On-Time In-Full (OTIF) reliability over time.
- **Interactive What-If Norms:** Add Power BI What-If parameters to test how adjusting the 15-day RM buffer impacts working capital and emergency coil tonnage.
- **Automated Daily Alerts:** Trigger scheduled morning email or WhatsApp notifications whenever a shared part or critical assembly drops below **3 days FG coverage**.

---

*Note: All part numbers, stock balances, and supplier allocations in this repository use synthetic data modeled on real automotive manufacturing workflows
