# FMCG Manufacturing Business Performance Analysis

**An Excel-Based Business Analytics Case Study | January–December 2025**

## 1. Business Context and Problems

This project analyses the 2025 performance of a simulated Nigerian FMCG manufacturing company operating across three production plants.

The analysis focuses on identifying performance gaps and business risks across sales, order fulfilment, production, quality control, procurement, inventory and operating expenses.

The key management questions were:

1. **Sales Performance:** Which products and customers generate the most revenue, and how concentrated is revenue across them?
2. **Order Fulfilment:** What proportion of recorded orders are delivered, pending or returned, and how much demand is not converted into completed sales?
3. **Production Performance:** Is actual production meeting planned targets, and which products, plants or production lines have the largest output gaps?
4. **Quality Control:** What proportion of QC inspections fail, which defects occur most frequently, and where are failures concentrated?
5. **Supplier Performance:** How much received material is rejected, and which suppliers have the highest rejected-receipt rates?
6. **Inventory Accuracy:** Do recorded closing stock balances reconcile with opening stock, receipts and stock issues? Where do discrepancies occur?
7. **Operating Cost Performance:** How are operating expenses distributed across plants and expense categories, and which plants incur the highest operating expense per unit produced?
8. **Cross-Functional Performance:** What gaps emerge when sales, production, procurement, inventory and operating expenses are examined together?

The objective was to quantify these issues, identify areas requiring management attention and provide evidence-based recommendations to support business decisions.

## 2. Datasets and Project Structure

The project uses simulated data for a Nigerian FMCG manufacturer covering January to December 2025.

Two workbooks are provided:

- **Raw Data Workbook:** Contains the original datasets used for the analysis. It is preserved separately and remains unchanged.
- **Analysis Workbook:** Contains the cleaned datasets, data quality log, PivotTables, analytical worksheets, management findings and executive dashboard.

### Repository Folders

| Folder | Contents |
|---|---|
| `Data` | Original simulated raw-data workbook |
| `Analysis` | Completed Excel analysis workbook |
| `Dashboard` | Executive dashboard screenshot |
| `Reports` | Management reports and supporting documents |

## 3. Data Cleaning and Preparation

Before analysis, the raw datasets were reviewed and prepared to improve consistency, accuracy and usability.

The preparation process included:

- **Data inspection:** Reviewed worksheets, column structures, data types and missing values.
- **Data quality checks:** Checked for duplicate records, blank fields, inconsistent entries and invalid values.
- **Data standardisation:** Reviewed text formats, dates, product names, supplier names and other categorical fields.
- **Data validation:** Checked relationships between datasets, including product and master-data references.
- **Calculated fields:** Recalculated net sales for delivered orders and checked inventory movements against recorded closing balances.
- **Data quality documentation:** Recorded identified issues, validation checks and corrective actions in a dedicated Data Quality Log.

The original raw-data workbook was preserved separately, while the cleaned datasets were used for the analysis.

The cleaning process focused on making the data suitable for reliable analysis without assuming that every identified discrepancy represented a confirmed operational loss.

## 4. Analytical Approach

The analysis used Excel to examine individual business functions and identify relationships across departments.

The main analytical methods included:

- **Sales Analysis:** Evaluated revenue, order status, sales volume, product performance and revenue contribution.
- **Production Analysis:** Compared planned production targets with actual output, good units and rejected units.
- **Quality Control Analysis:** Examined inspection outcomes, failure rates and recurring defect categories.
- **Procurement Analysis:** Assessed received quantities, rejected quantities, rejection rates and associated receipt values by supplier.
- **Inventory Analysis:** Reconciled stock movements and examined discrepancies between calculated and recorded closing balances.
- **Operating Expenses Analysis:** Compared expenses across plants and categories, including operating expense per unit produced.
- **Cross-Functional Analysis:** Examined related performance indicators across sales, production, procurement, inventory and operating expenses to identify areas requiring further investigation.

PivotTables, calculated fields, formulas and charts were used to summarise performance, compare categories and communicate findings.

The analysis moved beyond reporting figures to interpret what the results could mean for management decisions.

## 5. Key Findings and Business Implications

The analysis revealed several performance gaps and areas requiring management attention.

### 5.1 Sales and Order Fulfilment

- Total recorded sales revenue was approximately **₦958.38 million**.
- Only 971 of 1,600 orders (60.69%) were delivered.
- Pending orders accounted for 19.75%, while returned orders accounted for 19.56%.
- Three products — Palm Oil 5L, Granulated Sugar 5kg and Tomato Paste 2.2kg — contributed approximately 62.88% of total revenue.

**Business implication:** Revenue is concentrated among a small group of products, while pending and returned orders represent significant fulfilment concerns requiring investigation.

### 5.2 Production Performance

- Actual production achieved 93.77% of the planned production target.
- Total production was 754,684 units, comprising 722,510 good units and 32,174 rejected units.
- The production rejection rate was 4.26%.

**Business implication:** Production fell short of the planned target, while rejected output represents an opportunity to investigate production efficiency and process control.

### 5.3 Quality Control

- A total of 500 QC inspections were recorded.
- 374 inspections failed, representing a failure rate of 74.80%.
- Seal defects and underweight products were the most frequently recorded failure reasons.

**Business implication:** The high inspection failure rate warrants management attention, particularly around packaging integrity, product weight compliance and quality assurance processes.

### 5.4 Procurement Performance

- Total received quantity was 1,922,227 units.
- Fully rejected receipts amounted to 121,428 units, representing 6.32%.
- The associated rejected receipt value was approximately ₦233.67 million.

**Business implication:** Supplier quality and incoming-material inspection require further review. The associated value should not automatically be treated as a financial loss because replacements, credits or recoveries were not established.

### 5.5 Inventory Accuracy

- The cumulative annual stock variance was 36,297 units.
- December recorded a variance of 261 units, entirely attributable to Palm Oil 5L.
- No product was below its recorded reorder level.

**Business implication:** Inventory reconciliation and stock-record accuracy require attention, even though the December snapshot did not show products below reorder levels.

### 5.6 Operating Expenses

- Total recorded operating expenses were approximately ₦1.060 billion.
- Ibadan recorded the highest operating expense per unit produced at ₦1,478.45.
- Ogun recorded the lowest at ₦1,301.23.

**Business implication:** Plant-level cost differences should be investigated to identify possible efficiency improvements. Comparisons should also consider product mix, plant capacity and the nature of expenses recorded.

### 5.7 Cross-Functional Findings

- Recorded operating expenses exceeded delivered sales revenue by approximately ₦101.85 million.
- Estimated contribution was approximately ₦207.79 million, representing a 21.68% contribution margin.

**Business implication:** The relationship between revenue, contribution and operating expenses requires further financial review. These figures do not establish net profit or loss because complete cost of goods sold, inventory valuation and financial statement information were not available.

## 6. Management Recommendations

Based on the findings, the following actions are recommended:

1. **Improve order fulfilment:** Investigate pending and returned orders to identify delivery, customer service and distribution bottlenecks.
2. **Manage product concentration:** Monitor the performance of the three leading products while reviewing the growth potential of other products.
3. **Improve production efficiency:** Investigate production target gaps and rejection patterns across plants and production lines.
4. **Strengthen quality control:** Prioritise recurring seal defects and underweight products through process reviews, operator training and preventive checks.
5. **Review supplier performance:** Investigate rejected receipts by supplier and strengthen incoming-material quality monitoring.
6. **Improve inventory reconciliation:** Establish regular stock reconciliations and investigate unexplained differences between expected and recorded balances.
7. **Review plant operating costs:** Investigate differences in operating expense per unit produced, considering capacity, product mix and expense composition.
8. **Strengthen financial reporting:** Reconcile operational performance with complete cost of goods sold, inventory valuation and financial statements before drawing profitability conclusions.

These recommendations are proposed management actions based on the patterns observed. Their effectiveness would need to be assessed using additional operational and financial information.

## 7. Executive Dashboard

The dashboard provides a consolidated view of the company's key performance indicators across sales, production, quality control, procurement, inventory and operating expenses.

![Executive Dashboard](Dashboard/Executive_Dashboard.png)

## 8. Tools and Skills Demonstrated

**Tools:** Microsoft Excel, GitHub.

**Excel techniques:**
- Data cleaning and validation
- Excel formulas and calculated fields
- PivotTables and PivotCharts
- Data analysis and interpretation
- Dashboard development
- Business reporting

**Skills demonstrated:**
- Business problem identification
- Data quality assessment
- Operational performance analysis
- KPI development and interpretation
- Evidence-based recommendations
- Communicating analytical findings

## 9. Project Limitations

- The datasets are simulated and do not represent actual company records.
- The analysis covers January to December 2025.
- Some operational discrepancies require further investigation before their root causes can be established.
- Complete financial statements, cost of goods sold and inventory valuation data were not available.
- The analysis therefore does not establish the company's actual profitability.

## 10. Conclusion

This project demonstrates how Excel can be used to transform operational data into business insights. By examining performance across multiple business functions, the analysis identifies gaps, highlights areas requiring management attention and proposes practical recommendations to support better decision-making.

## 11. Project Files

The following files are available for review and download:

1. [Original Raw Data Workbook](Data/FMCG_Manufacturing_Raw_Data.xlsx)
2. [Completed Excel Analysis Workbook](Analysis/FMCG_Analysis_Workbook.xlsx)
3. [Management Summary Report](Reports/FMCG_Management_Summary.pdf)
