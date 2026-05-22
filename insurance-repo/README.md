# 🏦 Insurance Premium & KPI Analysis Dashboard
### Built with Power BI | DAX | Power Query

![Dashboard Preview](screenshots/dashboard_main.png)

---

## 📌 Project Overview

This project involves building an end-to-end **interactive Power BI dashboard** for a fictional insurance company called **TruSecure**, analysing policy performance, premium collection, and sales hierarchy across India.

The dataset contains **10,000 insurance policies** linked to **9,945 customers**, **21 sales agents**, **5 regional managers**, and **3 zonal managers** — spread across multiple states and product types.

---

## 🎯 Business Problem

Insurance companies deal with massive volumes of policy data spread across agents, regions, and product types. Without a centralised view, tracking KPIs like premium growth, policy status, and agent performance becomes manual and error-prone.

**This dashboard solves that by providing:**
- A single consolidated view of all key business metrics
- Real-time filtering by region, agent, policy type, and time period
- Automated KPI tracking without any manual reporting

---

## 📊 Dashboard Features & KPIs Tracked

| KPI | Description |
|-----|-------------|
| **Total Premium Collected** | Sum of all premium amounts across active policies |
| **Total Sum Assured** | Total coverage amount across all 10,000 policies |
| **Policy Count by Status** | Active vs. lapsed vs. claimed policy breakdown |
| **Premium by Payment Frequency** | Monthly / Quarterly / Annually split |
| **Top Performing Agents** | Agent-wise premium contribution ranking |
| **Sales by Region & Zone** | North / South / East / West / Central performance |
| **Policy Distribution by Type** | Endowment / Whole Life / Universal / ULIP breakdown |
| **Premium Trend Over Years** | Year-wise premium growth from 2015 to 2025 |
| **Loan Eligibility Analysis** | % of policies eligible for loans vs. not |

---

## 🗂️ Dataset Structure

This project uses a **star schema** — 1 fact table connected to 6 dimension tables.

```
FCT_Insurance_Policy_Table (10,000 rows) ← FACT TABLE
    ├── DM_Customer_Detail_Table     (9,945 customers)
    ├── DM_Insurance_Agent_Table     (21 agents)
    ├── DM_Policy_Protection_Plan    (6 policy plans)
    ├── DM_Policy_Type               (policy type codes)
    ├── DM_Regional_Manager          (5 regional managers)
    └── DM_Zonal_Manager             (3 zonal managers)
```

### Key Columns in Fact Table
| Column | Description |
|--------|-------------|
| `Policy Number` | Unique policy ID (e.g. TRS-POL-287638) |
| `Premium Amount` | Annual/monthly/quarterly premium in INR |
| `Sum Assured INR` | Coverage amount per policy |
| `Payment Frequency` | Monthly / Quarterly / Annually |
| `Policy Status` | Active / Lapsed / Claimed |
| `Purchase Year` | Year policy was purchased (2015–2025) |
| `State` | State where policy was issued |
| `Loan Eligible` | Whether policy qualifies for loan |
| `Underwriting Expenses` | Cost of issuing each policy |

### Customer Demographics
- **Age at Entry:** Ranges from early 20s to 60s
- **Occupations:** Engineers, Designers, Psychologists, and more
- **States Covered:** Delhi, Maharashtra, Karnataka, Tamil Nadu, West Bengal, and 15+ more
- **Smoker Status & Medical Exam flags** included

---

## 🛠️ Tools & Techniques Used

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | Dashboard design, visualisations, publishing |
| **Power Query** | Data cleaning, merging 7 tables, removing blank rows, fixing data types |
| **DAX** | Custom KPI measures — Total Premium, YoY Growth, Policy Count, Loan %, etc. |
| **Star Schema Modelling** | Relationships built between fact and all 6 dimension tables |

---

## 🔍 Key Insights from the Dashboard

- 📍 **North region (Delhi, UP, Haryana)** accounted for the highest premium volume among all 5 regions
- 💳 **Monthly payment frequency** was the most popular — chosen by the majority of policyholders
- 🏆 **ULIP Growth Plan** was the top-selling policy protection plan with 15,451 policies
- 🔁 **Loan-eligible policies** formed a significant share — indicating high-value long-term policy preference
- 📈 Premium collection showed consistent **year-on-year growth** from 2015 to 2023 before stabilising
- 👤 Customers aged **40–60** held the highest sum assured values

---

## 📁 Repository Structure

```
insurance-premium-kpi-analysis/
│
├── README.md                         ← You are here
│
├── dataset/
│   ├── FCT_Insurance_Policy_Table.csv       ← Main fact table (10,000 rows)
│   ├── DM_Customer_Detail_Table.csv         ← Customer demographics
│   ├── DM_Insurance_Agent_Table.csv         ← Agent details
│   ├── DM_Policy_Protection_Plan.csv        ← Policy plan types
│   ├── DM_Policy_Type.csv                   ← Policy type codes
│   ├── DM_Regional_Manager.csv              ← Regional manager hierarchy
│   └── DM_Zonal_Manager.csv                 ← Zonal manager hierarchy
│
├── screenshots/
│   ├── dashboard_main.png                   ← Main dashboard overview
│   ├── dashboard_agent_view.png             ← Agent performance page
│   └── dashboard_region_view.png            ← Regional breakdown page
│
└── docs/
    └── data_dictionary.md                   ← Column descriptions for all tables
```

---

## ⚙️ How to Use This Project

1. **Clone the repository**
   ```
   git clone https://github.com/shaliniupreti/insurance-premium-kpi-analysis
   ```

2. **Open Power BI Desktop** (free download from Microsoft)

3. **Load the datasets** from the `dataset/` folder — connect all 7 CSV files

4. **Build relationships** in Model View using:
   - `FCT → DM_Customer` via `Customer ID`
   - `FCT → DM_Agent` via `Sales Agent Code`
   - `FCT → DM_Policy_Type` via `Policy Type Code`
   - `FCT → DM_Policy_Plan` via `Policy Code`
   - `FCT → DM_Regional_Manager` via `RM ID`
   - `FCT → DM_Zonal_Manager` via `Zonal Manager ID`

5. **Recreate the dashboard** using the screenshots as reference

---

## 👩‍💻 About Me

**Shalini Upreti** — Aspiring Data Analyst | Delhi, India

BCA Final Year Student (2026) | CGPA: 8.65

Skills: Power BI • SQL • Excel • Python • DAX • Power Query

📧 shaliniupreti35@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/shaliniupreti)
🐙 [GitHub](https://github.com/shaliniupreti)

---

*This project was built as part of my data analytics portfolio to demonstrate end-to-end BI development skills.*
