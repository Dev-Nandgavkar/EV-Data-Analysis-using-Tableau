# ⚡ Electric Vehicle Market Analysis

_Analyzing EV adoption, BEV vs PHEV mix, electric range, and geographic trends across U.S. states using Tableau and Excel._

---

## 📌 Table of Contents
- [Overview](#overview)  
- [Problem Statement & KPIs](#problem-statement--kpis)  
- [Dataset](#dataset)  
- [Tools & Technologies](#tools--technologies)  
- [Project Structure](#project-structure)   
- [KPIs & Chart Requirements](#kpis--chart-requirements)  
- [Dashboard](#dashboard)  
- [How to Run This Project](#how-to-run-this-project)  
- [Key Findings](#key-findings)  
- [Author & Contact](#author--contact)

---

## 🔎 Overview
This project analyzes electric vehicle (EV) registrations across all U.S. states. Using Excel for data prep and Tableau for visualization, it computes key performance indicators (KPIs) and builds an interactive dashboard to surface adoption trends, technology improvements (electric range), and BEV vs. PHEV market share.

---

## 🧭 Problem Statement & KPIs
**Objective:** Provide a clear view of EV market size, composition, range performance, and geographic adoption to inform policymakers, manufacturers, and stakeholders.

**KPIs required**
1. **Total Vehicles** — total EV registrations (BEV + PHEV).  
2. **Average Electric Range** — mean electric-only range for EVs.  
3. **Total BEV Vehicles & % of Total** — count and percent share of BEVs.  
4. **Total PHEV Vehicles & % of Total** — count and percent share of PHEVs.

---

## 📂 Dataset
- Download Link: https://drive.google.com/drive/folders/1YviyK5J_0LS9yBb2lNh2Fyap1xlyec7W
- Format: CSV (or Excel). Example file: `data/ev_registrations.csv`  
- Key columns (required):
  - `model_year` (e.g., 2018)  
  - `make` / `brand` (manufacturer)  
  - `model` (vehicle model)  
  - `ev_type` (BEV or PHEV)  
  - `cafv_eligibility` (Yes / No) — Clean Alternative Fuel Vehicle eligibility  
  - `electric_range` (numeric) — electric-only range (miles)  
  - `state` (US state code / name)  
  - `registration_id` or `count` (optional — unique id or aggregated counts)


## 🛠️ Tools & Technologies
- **Tableau Desktop / Tableau Public** — dashboard & KPIs (`.twb` / `.twbx`)  
- **Excel** — initial cleaning, quick transforms, pivot checks   
- **Git & GitHub** — repository and version control

---

## 📁 Project Structure
ev-market-analysis/
│
├── README.md
├── .gitignore
├── data/
│ └── ev_registrations.csv
│
├── tableau/
│ └── EV Dashboard.twbx
│
├── images/
│ └── Dashboard_preview_image.png
│
└── docs/
└── KPI_definitions.md

## 📈 KPIs & Chart Requirements (Tableau)

Below are the charts requested and how to implement them in Tableau:

### **1. Total Vehicles by Model Year (From 2010 Onwards)**
- **Chart Type:** Line / Area Chart  
- **Tableau Setup:**  
  - Rows: `SUM(total_vehicles)`  
  - Columns: `model_year`  
  - Filter: `model_year >= 2010`

---

### **2. Total Vehicles by State**
- **Chart Type:** Map Chart (Filled Choropleth)  
- **Tableau Setup:**  
  - Field: `State` (set to Geographic Role → State)  
  - Color: `SUM(total_vehicles)`

---

### **3. Top 10 Total Vehicles by Make**
- **Chart Type:** Horizontal Bar Chart  
- **Tableau Setup:**  
  - Dimension: `Make`  
  - Measure: `SUM(total_vehicles)`  
  - Sort descending  
  - Filter: Top 10 by `SUM(total_vehicles)`

---

### **4. Total Vehicles by CAFV Eligibility**
- **Chart Type:** Pie / Donut Chart  
- **Tableau Setup:**  
  - Dimension: `CAFV_eligibility`  
  - Measure: `SUM(total_vehicles)`  
  - Use `CAFV_eligibility` for color and `SUM(total_vehicles)` for angle

---

### **5. Top 10 Total Vehicles by Model**
- **Chart Type:** Treemap  
- **Tableau Setup:**  
  - Dimension: `Model`  
  - Measure: `SUM(total_vehicles)`  
  - Filter: Top 10 by `SUM(total_vehicles)`

---

### **KPIs to Display (Dashboard Header)**
- 🟢 **Total Vehicles (All)**  
- 🟡 **Average Electric Range (Overall)**  
- 🔵 **Total BEV Vehicles & % of Total**  
- 🔴 **Total PHEV Vehicles & % of Total**

---

## 🖥️ Dashboard

The Tableau dashboard should combine the following elements:

---

## Header KPI Tiles

- **Total Vehicles:** 127,527  
- **Average Electric Range:** 74.41 miles  
- **BEV Percentage:** 82.2% (104,850 vehicles)  
- **PHEV Percentage:** 17.8% (22,677 vehicles)

---

## Visuals

- **Time-Series Line Chart (Model Year):**  
  Displays total vehicles per year from 2011 to 2024, showing growth peaks (e.g., 28.5K in 2023).

- **Map View (State Distribution):**  
  Choropleth map indicating the number of EVs per state, with states labeled by vehicle count (e.g., CA: 127,244).

- **Top 10 Makes (Bar Chart):**  
  Bar chart showing leading EV manufacturers:  
  - TESLA (54.06%, 68,939)  
  - NISSAN (10.58%, 13,497)  
  - CHEVROLET, FORD, BMW, KIA, TOYOTA, VOLKSWAGEN, VOLVO

- **CAFV Eligibility (Pie Chart):**  
  Pie chart breaking down vehicles by Clean Air Fuel Vehicle (CAFV) eligibility:  
  - Eligible: 43.85% (55,921)  
  - Not Eligible: 8.62% (10,994)  
  - Unknown: 47.53% (60,612)

- **Top 10 Models (Treemap):**  
  Treemap listing leading EV models:  
  - Tesla Model Y (22.35%, 28,501)  
  - Tesla Model 3 (21.74%, 27,708)  
  - Nissan Leaf, Tesla Model S, Chevrolet Bolt EV, etc.

---

## Filters

- **Year Range Slider:** 2011–2024  
- **State Selector:** All U.S. states selectable  
- **EV Type Selector:** BEV or PHEV  
- **CAFV Eligibility Filter:** Eligible, Not Eligible, Unknown


📸 *Include a preview image:*  
`Images/Dashboard_preview_img.png` — screenshot of your Tableau dashboard.

## 📊 Key-Findings

### **Key Statistics**
- The dashboard tracks a total of **127,527 electric vehicles** in the USA.  
- **Battery Electric Vehicles (BEVs)** comprise **82.2% (104,850)** of the total, while **Plug-in Hybrid Electric Vehicles (PHEVs)** represent **17.8% (22,677)**.  
- The **average electric range** across all EVs is **74.41 miles**.

---

### **Adoption Trends**
- EV registrations have **risen sharply since 2019**, peaking in **2023 with 28,500 vehicles**.  
- The post-2023 decrease may suggest **data lag or a shift in market dynamics**.

---

### **Manufacturer Breakdown**
- **TESLA** is the leading EV brand, accounting for **54.06% (68,939)** of all EVs.  
- Other major manufacturers include **Nissan (10.58%)**, **Chevrolet (9.43%)**, and **Ford (5.96%)**.

---

### **Popular Models**
- **Tesla Model Y (22.35%)** and **Model 3 (21.74%)** are the top models by volume.  
- The **Nissan Leaf** ranks third at **7.34%**.

---

### **EV Distribution by State**
- Vehicle distribution is visualized by state, with some states showing far higher concentrations than others (e.g., **California: 127,244 vehicles**).

---

### **CAFV Eligibility**
- **43.85% (55,921)** of vehicles are eligible for **CAFV incentives**, but **47.53%** are marked as **“CAFV Unknown”**.  
- Only **8.62%** are categorized as **“CAFV Not Eligible”**.


## 🧑‍💻 Author & Contact

**Dev Nandgavkar**  
Data Analyst / Data Visualization Enthusiast  

📧 **Email:** devnandgavkar@gmail.com  

🔗 [GitHub](https://github.com/devnandgavkar) | 🔗 [LinkedIn](https://www.linkedin.com/in/dev-nandgavkar-935432330/)
