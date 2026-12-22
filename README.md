## Automotive SCM Control Tower — RM Visibility, Line Coverage & Expediting

End-to-end Supply Chain Management portfolio project built with **Excel, SQL (SQLite), Python (Pandas, NumPy, Matplotlib, Scikit-learn), and Power BI**. Tracks **254 stamping parts**, **43 assemblies**, **7 vehicle models**, and **8 Tier-1 suppliers** against **15-day RM** and **3-day FG** coverage norms.

# Source Excel Tracker (`RM_Tracker.xlsx`)

> **Download / View Excel File:** [`RM_Tracker.xlsx`](RM_Tracker.xlsx) *(Click the link, then click **Download raw file** on GitHub to open in Excel)*

## Power BI Executive Dashboard Preview

### 1. Executive Control Tower (Line Coverage & Risk Overview)
![Executive Control Tower](/page1_control_tower.png)

### 2. RM Grade & Steel Coil Expedite Planner
![RM Grade Expedite Planner](/page2_expedite_planner.png)

### 3. All 254 Parts — Live Inventory Status
![All 254 Parts Live Status](/page3_parts_status.png)

> **Download Power BI Report:** [`SCM_Control_Tower.pbix`](SCM_Control_Tower.pbix) (or open the PBIP source in `SCM_PowerBI_Package/SCM_Control_Tower.pbip`)

---

## Repository Contents
- **`RM_Tracker.xlsx`** — Synthetic automotive supplier RM & assembly stoppage dataset.
- **`Simple_SCM_Foundations_Project.ipynb`** — Google Colab notebook covering data cleaning, NumPy shortfall KPIs, SQL (`sqlite3`), Matplotlib visuals, and a Logistic Regression RM-shortage risk model.
- **`SCM_PowerBI_Package/`** — Full Power BI Project (`.pbip` TMDL/PBIR files + star-schema dataset + custom executive theme).
