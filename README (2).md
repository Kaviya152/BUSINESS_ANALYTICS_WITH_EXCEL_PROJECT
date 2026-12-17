# Business Analytics Projects with Microsoft Excel

This repository contains two hands-on business analytics case studies built in **Microsoft Excel**. Each project uses a business scenario, a supporting dataset, formula-driven summaries, and dashboard visualizations to make business information easier to explore.

## Projects at a glance

| Project | Business focus | Main dashboard outputs |
|---|---|---|
| **E-Commerce Analytics** | Product-category performance and order shipping patterns | Sales, quantity and profit KPIs; monthly sales and profit; region-wise sales; shipping-days aging histogram |
| **Pharmaceutical Analytics** | Sales and external-agent commissions by country and company | Monthly sales and commission charts controlled by country and company selections |

---

## 1. E-Commerce Business Analytics

**Workbook:** [`E Commerce Dashboard.xlsx`](<E Commerce Dashboard.xlsx>)  
**Business scenario:** [`Business Scenario(E COMMERCE PROJECT).docx`](<Business Scenario(E COMMERCE PROJECT).docx>)

### Business objective

Explore e-commerce performance across product categories and regions, while also examining how long orders take to ship. The dashboard includes a product-category selector so the summary views can be updated for the selected category.

### Dashboard features

- **KPI summary:** Sales, Quantity, and Profit for the selected product category.
- **Monthly performance:** Column chart comparing monthly Sales and Profit.
- **Regional performance:** Region-wise Sales chart.
- **Shipping analysis:** Histogram showing the distribution of orders by shipping-day aging.
- **Interactive category selection:** Excel Combo Box control connected to formula-driven summary tables.

### Excel techniques used

- `SUMIFS` for category-filtered, month-wise, and region-wise summaries.
- `OFFSET` to retrieve the selected product category from the Combo Box control.
- Column charts and a histogram to communicate trends and distributions.
- A supporting Working sheet for calculations and dashboard inputs.

### Workbook structure

- `Dashboard` – KPI summary and charts.
- `Working` – supporting summary tables, category list, and histogram frequency data.
- `Sales Data` – source data with **51,290 order records** and fields such as order date, ship date, shipping-day aging, product category, product, sales, quantity, discount, profit, customer segment, country, region, and month.

---

## 2. Pharmaceutical Business Analytics

**Workbook:** [`Pharma Project.xlsx`](<Pharma Project.xlsx>)  
**Business scenario:** [`Business Scenario(PHARMA PROJECT).docx`](<Business Scenario(PHARMA PROJECT).docx>)

### Business objective

Analyze pharmaceutical sales and external-agent commissions across countries and companies. The dashboard uses selection controls to let users explore the monthly results for a chosen country and a chosen company.

### Dashboard features

- **Country-based analysis:** Monthly Sales and External Agent Commission for the selected country.
- **Company-based analysis:** Monthly Sales and External Agent Commission for the selected company.
- **Interactive selections:** Separate Excel Combo Box controls for country and company.
- **Visual reporting:** Four column charts on the main Dashboard sheet, supported by formula-driven summary tables.

### Excel techniques used

- `SUMIFS` to calculate monthly Sales and External Agent Commission based on the selected country or company.
- `OFFSET` to return the selected country and company from the Combo Box controls.
- Column charts to compare monthly sales and commission patterns.
- A supporting Working sheet for the summary tables and selection lists.

### Workbook structure

- `Dashboard` – country- and company-based charts.
- `Working` – monthly summary tables, selection lists, and formula calculations.
- `Data` – source data with **3,326 transaction records** and fields such as generic name, brand name, company, disease medical use, invoice date, ship-to and sold-to country, external agent, sales quantity, price per kg, revenue, external commissions, and month.

---

## Tools and skills demonstrated

- **Microsoft Excel** for data analysis and dashboard development.
- **Excel formulas:** `SUMIFS` and `OFFSET`.
- **Interactive controls:** Form Control Combo Boxes for user-driven filtering.
- **Data visualization:** Column charts and a shipping-days histogram.
- **Business analysis:** Monthly, regional, country-based, company-based, product-category, and shipping-pattern analysis.
- **Dashboard design:** KPI summaries and supporting calculation sheets.

## How to explore the projects

1. Clone or download this repository.
2. Open the relevant business scenario document to understand the business requirement.
3. Open the corresponding `.xlsx` workbook in Microsoft Excel.
4. Go to the `Dashboard` sheet and use the available Combo Box controls to change the selected category, country, or company.
5. Review the charts and KPI values, and refer to the `Working` sheet to see the supporting calculations.

For the intended interactive experience, open the workbooks in the **desktop version of Microsoft Excel**, as some spreadsheet previews may not support Excel Form Control Combo Boxes fully.

### Clone the repository

```bash
git clone https://github.com/Kaviya152/BUSINESS_ANALYTICS_WITH_EXCEL_PROJECT.git
```

## Repository structure

```text
BUSINESS_ANALYTICS_WITH_EXCEL_PROJECT/
│
├── Business Scenario(E COMMERCE PROJECT).docx
├── Business Scenario(PHARMA PROJECT).docx
├── E Commerce Dashboard.xlsx
├── Pharma Project.xlsx
└── README.md
```

## About

This repository is part of my practical learning portfolio in business analytics. It demonstrates how Microsoft Excel can be used to organize business data, calculate relevant summaries, and present results through interactive dashboards.

Thank you for visiting this repository. Feedback and suggestions are welcome!
