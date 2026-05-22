# Data Dictionary — Insurance Premium & KPI Analysis

---

## FCT_Insurance_Policy_Table (Fact Table)
*10,000 rows — Core transaction table linking all dimensions*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Policy Number | Text | Unique policy identifier | TRS-POL-287638 |
| Start Date | Date | Date policy became active | 28-01-2017 |
| Last Paid Date | Date | Most recent premium payment date | 28-Jan-25 |
| Tenure (Years) | Number | Total policy duration in years | 20 |
| Date of Purchase | Date | Original purchase date | 28-Jan-17 |
| Customer ID | Text | FK → DM_Customer_Detail_Table | CUST-912138 |
| Sum Assured INR / Coverage Amount | Decimal | Total coverage amount in INR | 1,837,929.13 |
| Premium Amount | Decimal | Premium paid per frequency cycle in INR | 18,946.30 |
| Payment Frequency | Text | How often premium is paid | Monthly / Quarterly / Annually |
| Loan Eligible | Text | Whether policy qualifies for loan | Yes / No |
| Loan Amount Allowed | Decimal | Maximum loan amount allowed against policy | 709,501.06 |
| Underwriting Expenses | Decimal | Cost to the company to issue this policy | 9,003.34 |
| Sales Agent Code | Text | FK → DM_Insurance_Agent_Table | AGT-6578 |
| Purchase Month | Text | Month policy was purchased | January |
| Purchase Quarter | Text | Quarter of purchase | Q1 / Q2 / Q3 / Q4 |
| Purchase Year | Number | Year policy was purchased | 2017 |
| Policy Anniversary Date | Date | Annual renewal date | 28-Jan-18 |
| Claim ID | Text | Associated claim reference | CLM-163983 |
| Policy Type Code | Text | FK → DM_Policy_Type | TR-UNCD988 |
| Policy Code | Text | FK → DM_Policy_Protection_Plan | UGP-TRCD-9834 |
| Policy Status | Text | Current status of policy | Active / Lapsed / Claimed |
| State | Text | State where policy was issued | Delhi |
| RM ID | Text | FK → DM_Regional_Manager | RMN7A3X1 |
| Zonal Manager ID | Text | FK → DM_Zonal_Manager | ZMN8K2L1 |

---

## DM_Customer_Detail_Table (Dimension)
*9,945 rows — Customer demographic information*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Customer ID | Text | Unique customer identifier (PK) | CUST-455423 |
| Policy Holder Name | Text | Full name of the insured | Gokul Borra |
| Gender | Text | Customer gender | Male / Female |
| Age at Entry | Number | Age when policy was first taken | 50 |
| Current Age | Number | Customer's current age | 73 |
| Occupation | Text | Customer's profession | Engineer, land |
| Smoker Status | Text | Whether customer is a smoker | Yes / No |
| Medical Exam Required | Text | Whether medical exam was needed | Yes / No |
| Nationality | Text | Customer nationality | India |
| State | Text | Customer's home state | Delhi |

---

## DM_Insurance_Agent_Table (Dimension)
*21 rows — Sales agent details*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Agent Code | Text | Unique agent identifier (PK) | AGT-3894 |
| Sales Agent | Text | Full name of the agent | Dhanush Sarraf |
| Agent Mail | Text | Agent's company email | DhanushSarraf@Trusecure.com |
| State | Text | State where agent operates | Maharashtra |

---

## DM_Policy_Protection_Plan (Dimension)
*6 rows — Insurance product types offered by TruSecure*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Policy Name | Text | Full product name | Life Growth Advantage |
| Policy Code | Text | Unique product code (PK) | LGA-TRCD-9829 |
| Business Code | Text | Business unit code | TRCD |
| Number | Number | Total policies sold under this plan | 2,807 |

**Plans available:**
- Life Growth Advantage
- Smart Term Protect
- Jeevan Suraksha
- Whole Life Shield
- ULIP Growth Plan
- Retire Secure

---

## DM_Policy_Type (Dimension)
*Policy classification codes*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Policy Type Code | Text | Unique type code (PK) | TR-ENDD989 |
| Policy Type | Text | Type name | Endowment Policy |
| Number | Number | Count of policies of this type | 989 |

---

## DM_Regional_Manager (Dimension)
*5 rows — Regional management hierarchy*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Regional Manager ID | Text | Unique RM identifier (PK) | RMN7A3X1 |
| Regional Manager Name | Text | Full name | Ananya Sharma |
| Mail | Text | Company email | Ananyasharma@Trusecure.com |
| Region | Text | Region managed | North |
| States Covered | Text | All states under this region | Delhi, UP, Haryana... |

**Regions:** North · South · East · West · Central

---

## DM_Zonal_Manager (Dimension)
*3 rows — Zonal management hierarchy (above regional)*

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| Zonal Manager ID | Text | Unique ZM identifier (PK) | ZMN8K2L1 |
| Zonal Manager Name | Text | Full name | Rohit Kapoor |
| Mail | Text | Company email | RohitKapoor@Trusecure.com |

---

## Data Model Relationships

```
FCT_Insurance_Policy_Table
    │
    ├── [Customer ID]        → DM_Customer_Detail_Table [Customer ID]
    ├── [Sales Agent Code]   → DM_Insurance_Agent_Table [Agent Code]
    ├── [Policy Code]        → DM_Policy_Protection_Plan [Policy Code]
    ├── [Policy Type Code]   → DM_Policy_Type [Policy Type Code]
    ├── [RM ID]              → DM_Regional_Manager [Regional Manager ID]
    └── [Zonal Manager ID]   → DM_Zonal_Manager [Zonal Manager ID]
```
