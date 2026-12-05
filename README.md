# 🏥 US Healthcare RCM Analytics — Power BI

> **End-to-end Revenue Cycle Management analytics dashboard for claims, denials, AR aging and team performance**

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-5A5A5A?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)](https://learn.microsoft.com/en-us/power-query/)
[![Healthcare Analytics](https://img.shields.io/badge/Domain-US%20Healthcare%20RCM-2E7D32?style=for-the-badge)](https://www.hhs.gov/)

## 🎯 Business Objective

Analyze the healthcare claims lifecycle to help RCM teams monitor **denials, collections, AR aging, payment speed and specialist performance** — with a focus on identifying operational risks and actionable improvement areas.

**Dataset:** 2,000 synthetic claims | Jan 2023 – Jun 2024  
**Domain:** US Healthcare — Revenue Cycle Management  
**Tools:** Power BI Desktop, DAX and Power Query

> **Portfolio note:** The dataset is synthetic and is used to demonstrate analytics, KPI design and dashboard development without exposing real patient information.

## 🔗 Project Files & Dashboard Pages

- [Open the Power BI report](powerbi/US_Healthcare_RCM_Analytics_Dashboard.pbix)
- [Download the synthetic source workbook](data/RCM_Dataset.xlsx)
- [Executive Overview](screenshots/01_Executive_Overview.png)
- [Denial Management](screenshots/02_Denial_Management.png)
- [AR Aging](screenshots/03_AR_Aging.png)
- [Claim Status](screenshots/04_Claim_Status.png)
- [Team Performance](screenshots/05_Team_Performance.png)

**Interpretation note:** KPI thresholds listed in this portfolio project are analytical targets configured for this demonstration. They should not be interpreted as universal healthcare-industry benchmarks.

## Dashboard Preview

### Executive Overview
![Healthcare RCM Executive Overview](screenshots/01_Executive_Overview.png)

### Denial Management
![Healthcare RCM Denial Management](screenshots/02_Denial_Management.png)

### AR Aging
![Healthcare RCM AR Aging](screenshots/03_AR_Aging.png)

---

## 🧩 Data Model

| Table | Rows | Purpose |
|---|---:|---|
| `Claims_Data` | 2,000 | Claim lifecycle, status, amounts and denial information |
| `AR_Aging` | ~700 | Outstanding claims and aging buckets |
| `Date_Table` | 548 | Calendar and time-intelligence analysis |
| `Payer_Ref` | 7 | Payer reference and segmentation |

### Relationships

- `Claims_Data[DateOfService]` → `Date_Table[Date]`
- `Claims_Data[PayerName]` → `Payer_Ref[PayerName]`
- `AR_Aging[ClaimID]` → `Claims_Data[ClaimID]`

The model uses a dedicated date table and separates business measures into a `_Measures` table for maintainability.

---

## 📊 Dashboard Pages

### 1. Executive Overview
Executive KPI view covering claim status, payer mix and overall RCM performance.

### 2. Denial Management
Denial rate, denial-code trends, payer analysis and opportunities for prevention.

### 3. AR Aging
Aging buckets, outstanding balances, payer exposure and claims requiring follow-up.

### 4. Claim Status Pipeline
Claim lifecycle funnel, submission trends and CPT-level analysis.

### 5. Team Performance
Specialist-level denial rate, productivity and collection performance.

---

## 🔑 Key KPIs

- **Denial Rate %** — target: <15%
- **First Pass Resolution Rate %** — target: >65%
- **AR Over 90 Days %** — target: <25%
- **Average Days to Payment** — target: <35 days
- **Net Collection Rate %** — target: >45%
- **Clean Claim Rate %**

### DAX Measures

The dashboard includes measures for:

- Denial Rate and First Pass Resolution
- Clean Claim Rate
- Revenue at Risk
- Net Collection Rate
- AR Over 90 Days
- Average Days to Payment
- Month-over-Month Denial Rate change
- YTD Claims and MTD Revenue

---

## 💡 Key Findings → Business Actions

### Denials are above the dashboard target
The overall denial rate is approximately **16.6%**, above the dashboard target of <15%.

**Action:** prioritize denial-prevention workflows and monitor denial rate by payer, code and specialist.

### CO-16 is the leading denial reason
CO-16 (missing/incomplete information) is the top denial category in the dataset.

**Action:** strengthen pre-submission validation and charge-entry checks for missing or incomplete claim information.

### 90+ day AR is a material collection risk
The dashboard highlights aged AR as an area requiring focused follow-up.

**Action:** prioritize high-value aged claims and establish payer-specific escalation queues.

### Payment speed varies by payer
Medicare has the fastest average payment time in the analysis, while Medicaid is the slowest.

**Action:** use payer-level turnaround visibility to prioritize follow-up and understand collection bottlenecks.

### Specialist-level variation is visible
Carol Davis has the highest denial rate at **17.85%** in the dataset.

**Action:** investigate denial mix and provide targeted coaching rather than treating specialist performance as a single aggregate metric.

### Blue Cross Blue Shield has the highest claim volume and denial count
High volume makes this payer particularly important when evaluating denial-prevention opportunities.

**Action:** combine volume with denial rate and denial reason to identify the highest-impact process improvements.

---

## 🛠️ How to Explore the Project

1. Download `data/RCM_Dataset.xlsx`.
2. Open Power BI Desktop.
3. Load all four sheets from Excel.
4. Recreate the relationships listed in the **Data Model** section.
5. Mark `Date_Table` as the model's Date Table.
6. Create or review measures in the `_Measures` table.
7. Open the supplied `.pbix` file to explore the completed dashboard.

---

## 📂 Repository Structure

```text
RCM-PowerBI-Dashboard/
├── README.md
├── data/
│   └── RCM_Dataset.xlsx
├── powerbi/
│   └── US_Healthcare_RCM_Analytics_Dashboard.pbix
└── screenshots/
    ├── 01_Executive_Overview.png
    ├── 02_Denial_Management.png
    ├── 03_AR_Aging.png
    ├── 04_Claim_Status.png
    └── 05_Team_Performance.png
```

---

## 🚀 Skills Demonstrated

**Power BI · DAX · Data Modeling · KPI Development · Healthcare Analytics · RCM Analytics · Denial Analysis · AR Aging · Business Reporting · Dashboard Design**

## 👤 Author

**Kushank Kashyap**  
Business Analyst | Data Analyst | BI & Reporting | US Healthcare RCM

Focused on turning operational data into **clear KPIs, root-cause insights and decision-ready reporting**.
