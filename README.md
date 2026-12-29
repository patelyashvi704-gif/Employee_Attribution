# 📊 Employee Attrition Analysis Dashboard

An interactive **Microsoft Excel dashboard** for exploring employee attrition and workforce information. This project brings together data preparation, PivotTables, Excel formulas, charts, slicers, and a date timeline in one workbook.

<img width="526" height="277" alt="DASHBOARD1" src="https://github.com/user-attachments/assets/97b78ecf-1af3-4859-ada2-6dba4f586d2d" />


> 🖼️ **Dashboard preview:** The screenshot above shows the project dashboard, including KPI cards, five charts, slicers, and the Joining Date timeline. Some values shown reflect the filters selected when the screenshot was captured.

---

## 🎯 Project Objectives

- Organize and prepare employee data for analysis.
- Summarize workforce information using PivotTables.
- Apply Excel formulas for lookup and conditional analysis.
- Visualize employee information and attrition-related measures.
- Build an interactive dashboard using slicers and a timeline.
- Document the workbook structure and dashboard usage.

## 🧰 Tools & Excel Features

- **Microsoft Excel**
- Data cleaning and formatting
- Excel Tables
- PivotTables and PivotCharts
- VLOOKUP and INDEX-MATCH
- IF and nested IF conditions
- COUNTIF, SUMIFS, and AVERAGEIF
- Conditional formatting
- Slicers and a date timeline
- Charts and KPI cards

## 📁 Workbook Structure

| Worksheet | Purpose |
|---|---|
| `Dashboard` | Main interactive dashboard and visual summaries |
| `Pivot_Tables` | PivotTables used to summarize employee information |
| `Formulas` | Formula examples and calculated analysis |
| `Clean_Data` | Prepared dataset used for analysis |
| `Raw_Data` | Imported source dataset |
| `Lookup` | Lookup/reference information |
| `Documentation` | Project notes, sheet descriptions, and usage guidance |

## 📈 Dashboard Highlights

The dashboard includes five visualizations:

1. **Employees by City** – compares employee counts across cities.
2. **Employees by Education** – compares employees across education categories.
3. **Gender Split** – shows the gender distribution.
4. **Joining Trend** – presents the employee joining-year summary.
5. **Attrition Rate by Age Group** – compares attrition measures across age groups.

It also includes KPI cards for:

- Total Employees
- Employees Left
- Attrition Rate
- Average Age
- Average Experience (Years)

### 🎛️ Interactive Filters

- **City slicer** – filter by city.
- **Gender slicer** – filter by gender.
- **Education slicer** – filter by education category.
- **Joining Date timeline** – filter PivotTable-based views by joining date.

*Displayed KPI values and chart results can change when filters are applied.*

## 🔄 Project Workflow

```mermaid
flowchart TD
    A([📥 Start]) --> B[Import employee dataset]
    B --> C[Inspect and clean the data]
    C --> D[Prepare the clean dataset]
    D --> E[Create PivotTables]
    E --> F[Apply Excel formulas]
    F --> G[Build charts and KPI summaries]
    G --> H[Add slicers and Joining Date timeline]
    H --> I[Test filters and dashboard views]
    I --> J([📊 Final Employee Attrition Dashboard])
```

## 🧭 How to Use the Dashboard

1. Open the Excel workbook in Microsoft Excel.
2. Select the **Dashboard** worksheet.
3. Choose a city, gender, or education category using the slicers.
4. Use the **Joining Date** timeline to filter by year or period.
5. Review the KPI cards and charts after applying filters.
6. Clear slicer and timeline selections to return to the unfiltered view.
7. If the source data changes, refresh the relevant PivotTables/PivotCharts.

## 🧪 Skills Demonstrated

- Data import and preparation
- Duplicate and missing-value checks
- Data type and format handling
- Data summarization with PivotTables
- Lookup and logical formulas
- Data visualization
- Interactive Excel dashboard development
- Workbook organization and documentation

## 📌 Notes

- The dashboard screenshot is stored in `assets/dashboard-screenshot.jpg` and is embedded above using a relative path. Keep the `assets` folder beside this README file so the image displays correctly on GitHub.
- The screenshot captures one filtered dashboard view. Clear the filters in Excel to see the unfiltered view.
- Check the workbook's `Documentation` worksheet for additional project-specific notes.

## 👩‍💻 Project

**Project Name:** Employee Attrition Analysis Dashboard  
**Platform:** Microsoft Excel  
**Project Type:** Data Analysis & Interactive Dashboard

---

