<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101B86,50:4B0DAA,100:D83EAA&height=200&section=header&text=Student%20Performance%20Analytics&fontSize=38&fontColor=ffffff&fontAlignY=38" width="100%" alt="Student Performance Analytics banner"/>

# 🎓 Student Performance Analytics Dashboard
### Interactive Student Insights | Power BI | Academic Performance & Attendance

**A data-driven Power BI project to explore student results, attendance, subject-wise performance, student profiles, and behavior records.**

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Analytics](https://img.shields.io/badge/Project-Student%20Analytics-512DA8?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-D83EAA?style=for-the-badge)

</div>

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Project Purpose](#-project-purpose)
3. [Business and Academic Questions](#-business-and-academic-questions)
4. [Dashboard Gallery](#-dashboard-gallery)
5. [Dashboard Page Details](#-dashboard-page-details)
6. [KPI Dictionary](#-kpi-dictionary)
7. [Visuals and How to Read Them](#-visuals-and-how-to-read-them)
8. [Filters and Interactivity](#-filters-and-interactivity)
9. [Data and Dataset](#-data-and-dataset)
10. [Data Preparation Workflow](#-data-preparation-workflow)
11. [Data Model](#-data-model)
12. [Design System and Color Palette](#-design-system-and-color-palette)
13. [User Guide](#-user-guide)
14. [Insights and Potential Use Cases](#-insights-and-potential-use-cases)
15. [Quality Checks and Limitations](#-quality-checks-and-limitations)
16. [Future Enhancements](#-future-enhancements)
17. [Project Structure](#-project-structure)
18. [Conclusion](#-conclusion)

---

<a id="-project-overview"></a>

## ![📖 Project Overview](https://img.shields.io/badge/%F0%9F%93%96%20Project%20Overview-101B86?style=for-the-badge)

The **Student Performance Analytics Dashboard** is an interactive reporting project created in Microsoft Power BI. It presents student-related information through KPI cards, charts, slicers, detailed tables, and a dedicated student profile view.

The dashboard is designed to make academic information easier to explore. Instead of manually reviewing rows in a spreadsheet, a user can select a class, section, subject, or term and examine the available results in a visual report.

The project currently showcases several report experiences:
- **Performance Overview** — a summary of selected student and academic indicators.
- **Student Profile** — a focused view of an individual student's profile, performance, attendance, and behavior records.
- **Tooltip / Detail View** — a compact supporting view that can provide additional context when exploring a visual.
- **Welcome / Navigation Page** — a landing design to introduce the report and navigate to its main pages.

> [!IMPORTANT]
> This documentation describes the visuals and labels visible in the supplied Power BI screenshots. Exact source-table names, relationships, and measure definitions should be confirmed against the PBIX file and data model before presenting them as technical facts.

<a id="-project-purpose"></a>

## ![🎯 Project Purpose](https://img.shields.io/badge/%F0%9F%8E%AF%20Project%20Purpose-4B0DAA?style=for-the-badge)

The main goal is to turn student data into a clear and interactive academic monitoring experience.

### Main objectives
- Present important student performance indicators in one place.
- Explore score patterns across subjects, classes, and terms.
- Review attendance and academic performance together.
- Make it easier to focus on an individual student's profile.
- Display behavior-related records in a readable timeline-style table.
- Provide interactive slicers and page navigation.
- Improve the readability and presentation of student data through consistent visual design.

### Why a dashboard is useful
A dashboard helps users move from raw records to a visual summary. Charts can reveal patterns, cards can show headline values, and filters can narrow the report to a particular group or period. This can support academic conversations and help identify where further review may be useful.

<a id="-business-and-academic-questions"></a>

## ![❓ Business and Academic Questions](https://img.shields.io/badge/%E2%9D%93%20Business%20and%20Academic%20Questions-6F2DBD?style=for-the-badge)

The report can help explore questions such as:

1. What student or performance information is visible for the current filter selection?
2. How does score percentage vary by subject?
3. How does score percentage change across terms?
4. What is the attendance value for the selected student or filtered group?
5. What is the average score under the selected filters?
6. Which class, section, subject, or term is being examined?
7. What student profile details are available for the selected record?
8. What behavior types and notes are recorded for a student?
9. How can a student record be narrowed down for a closer review?

These are analysis questions, not automatic conclusions about a student's ability or future outcomes.

---

<a id="-dashboard-gallery"></a>

## ![🖼️ Dashboard Gallery](https://img.shields.io/badge/%F0%9F%96%BC%EF%B8%8F%20Dashboard%20Gallery-D83EAA?style=for-the-badge)

### 1. Welcome and Navigation Page
<img width="1145" height="647" alt="Screenshot 2026-12-22 115231" src="https://github.com/user-attachments/assets/6b4987b5-6fc7-42e7-b65a-d570d265b10e" />

**What it shows:** A designed landing page with project title, brief purpose statement, and navigation buttons for Overview and Student Profile.

### 2. Student Performance Overview
<img width="1257" height="706" alt="image" src="https://github.com/user-attachments/assets/6d7d0f41-fa6d-48b4-b623-a0550c0ed5bb" />

**What it shows:** Filter controls for Section, Class, Subject, and Term; summary cards; subject/class score percentage; score percentage by term; and a student-level table.

### 3. Student Profile Page
<img width="1273" height="712" alt="Screenshot 2026-12-22 120716" src="https://github.com/user-attachments/assets/35d86890-88a2-46a8-a31b-e3e3b00ecd57" />

**What it shows:** Student ID, name, class, section, gender, average score, attendance, behavior count, performance category, behavior records, term/subject score visual, and an attendance gauge.

### 4. Tooltip / Supporting Detail Page
<img width="532" height="402" alt="Screenshot 2026-12-22 120523" src="https://github.com/user-attachments/assets/09cc688d-6297-4317-b523-edea7567b263" />

**What it shows:** Subject score percentage bars and an attendance card in a compact view. This page can be used as a tooltip or supporting report view if configured that way in Power BI.

### 5. Overview Dashboard – Alternate Layout Screenshot
<img width="1575" height="720" alt="Screenshot 2026-12-22 120814" src="https://github.com/user-attachments/assets/2d135d45-6b37-4b7a-8045-a10972c05b43" />


**What it shows:** A wider overview composition with the navigation panel, filter row, KPI cards, subject chart, term trend, and detailed student table.

---

<a id="-dashboard-page-details"></a>

## ![📊 Dashboard Page Details](https://img.shields.io/badge/%F0%9F%93%8A%20Dashboard%20Page%20Details-2797E8?style=for-the-badge)

<a id="page-1--student-performance-overview"></a>

## ![Page 1 — Student Performance Overview](https://img.shields.io/badge/Page%201%20%E2%80%94%20Student%20Performance%20Overview-101B86?style=for-the-badge)

### Purpose
This page provides a high-level view of student performance indicators and lets the viewer filter the report before examining subject and term patterns.

### Slicers / Filters
- **Section:** Narrows the report to a selected section.
- **Class:** Selects a class level or class group.
- **Subject:** Focuses analysis on one subject or all available subjects.
- **Term:** Selects an academic term for comparison or review.

### KPI Cards
- **First StudentID:** Displays a Student ID value under the current filter context. Because the screenshot labels it “First StudentID,” it appears to show a first-value aggregation rather than a count of unique students. Check the measure/field aggregation in the PBIX to confirm.
- **Attendance %:** Shows the attendance value for the current report context. Confirm whether it is a ratio, percentage, or average before interpreting it.
- **Avg Score:** Displays an average score value for the selected context.

### Subject and Class Score Percentage
The horizontal bar chart compares score percentage across subject names. Longer bars represent higher displayed values. Use it to compare subjects within the current selection; check axis units and measure logic before treating the values as pass rates or marks.

### Score Percentage by Term
The line chart shows score percentage across terms. It can help the viewer see whether the displayed measure changes from one term to another. The screenshot's term order should be verified to ensure it follows the intended academic sequence rather than alphabetical sorting.

### Student Details Table
The table includes visible columns such as:
- StudentID
- Name
- Sum of Class
- Section
- Score Pct

Conditional symbols/colors appear beside score values. These can make values easier to scan, but the rules behind the symbols should be documented in Power BI (for example, what each icon/color represents).

### Clear All Slicers
The clear-slicers button is intended to reset filter selections and return the page to a broader/default view. Confirm that the button is connected to the correct bookmark or reset action.

---

<a id="page-2--student-profile"></a>

## ![Page 2 — Student Profile](https://img.shields.io/badge/Page%202%20%E2%80%94%20Student%20Profile-4B0DAA?style=for-the-badge)

### Purpose
This page focuses on a selected student's details rather than only showing a group-level overview. It combines profile information, academic indicators, and behavior-related records.

### Profile Cards
- **First StudentID:** Student identifier displayed for the current selection.
- **First Name:** Student name shown for the selected record.
- **Sum of Class:** Class value displayed using the current aggregation. For a class field, “First” or “Max” may be more suitable than “Sum,” depending on the data structure.
- **First Section:** Section value for the selected student.
- **First Gender:** Gender field displayed for the selected record.

### Academic and Supporting KPIs
- **Avg Score:** Average score in the current selection.
- **Attendance %:** Attendance value shown for the selected student or filtered context.
- **Behavior Count:** Number of behavior records or count measure, depending on the implemented calculation.
- **Performance Category:** A category label such as “Medium” displayed in the screenshot. The classification thresholds should be clearly defined in the report or project notes.

### Behavior Records Table
The table displays fields such as:
- Year
- Quarter
- Month
- Day
- BehaviorType
- Notes

This provides contextual information about recorded behavior events. Notes may be text-heavy, so table width, wrapping, and privacy should be considered before sharing the report publicly.

### Score Percentage by Term and Subject
The visual shows score percentage for the selected term/subject context. Check the axis, legend, and interaction settings so users can understand whether the visual is showing one subject, one term, or a filtered combination.

### Attendance Gauge
The gauge displays an attendance value and a visible scale. Confirm the measure's unit and the gauge's minimum/maximum settings. A value such as `0.97` may represent 97% if the measure is stored as a ratio, but the report should format it consistently as `97%` if that is the intended interpretation.

---

<a id="page-3--tooltip--supporting-detail"></a>

## ![Page 3 — Tooltip / Supporting Detail](https://img.shields.io/badge/Page%203%20%E2%80%94%20Tooltip%20%2F%20Supporting%20Detail-6F2DBD?style=for-the-badge)

### Purpose
A tooltip page can provide extra information without forcing the user to navigate away from the main chart. In Power BI, tooltip pages can be assigned to visuals through the visual's Tooltip settings.

### Visible components
- Subject score percentage horizontal bars.
- Attendance percentage card.
- Compact layout for quick reading.

### Recommended tooltip behavior
1. Hover over the relevant data point in the main report.
2. Show the tooltip page associated with that visual.
3. Display contextual values filtered to the hovered data point.
4. Keep labels and numbers large enough to read.
5. Avoid adding too many visuals to a tooltip, since the available space is limited.

---

<a id="page-4--overview-layout--report-composition"></a>

## ![Page 4 — Overview Layout / Report Composition](https://img.shields.io/badge/Page%204%20%E2%80%94%20Overview%20Layout%20%2F%20Report%20Composition-D83EAA?style=for-the-badge)

This screenshot shows the overview report in a broader layout. It highlights the page structure and visual hierarchy:

- A left-side navigation area.
- A header with the report title.
- A horizontal row of slicers.
- A row of summary KPI cards.
- A lower analysis area with subject bars, term trend, and student table.

The design gives the user a natural reading flow: **select filters → review headline values → compare charts → inspect detailed records**.

---

<a id="page-5--welcome--navigation-page"></a>

## ![Page 5 — Welcome / Navigation Page](https://img.shields.io/badge/Page%205%20%E2%80%94%20Welcome%20%2F%20Navigation%20Page-2797E8?style=for-the-badge)

### Purpose
The landing page introduces the report before the user enters the analytical pages.

### Visible elements
- Student Performance Dashboard title.
- Welcome message and short report description.
- Overview navigation button.
- Student Profile navigation button.
- Purple visual identity and academic iconography.

### Navigation setup
The buttons can be configured with Power BI page navigation or bookmarks. Make sure each button's Action setting points to the correct report page and that navigation works in Reading View as well as Desktop.

---

<a id="-kpi-dictionary"></a>

## ![📚 KPI Dictionary](https://img.shields.io/badge/%F0%9F%93%9A%20KPI%20Dictionary-101B86?style=for-the-badge)

| KPI / Field | Plain-English Meaning | Interpretation Notes |
|---|---|---|
| StudentID | Unique or identifying student code | Confirm uniqueness in the source |
| Attendance % | Attendance value in the current context | Confirm ratio vs percentage formatting |
| Avg Score | Average score under current filters | Confirm score scale and included records |
| Score Pct | Score percentage measure | Confirm denominator and aggregation |
| Behavior Count | Count of behavior records | Confirm whether it counts rows or distinct events |
| Performance Category | Grouped performance label | Document category thresholds |
| Class | Student's class value | Avoid summing categorical class numbers |
| Section | Section/group label | Typically categorical |
| Term | Academic period | Sort using a term order column if needed |

### KPI design principles
- Use consistent number formatting across pages.
- Display percentages with a `%` symbol when the value is intended as a percentage.
- Use the same decimal precision for comparable KPIs.
- Add tooltip descriptions for KPIs with non-obvious calculations.
- Avoid ambiguous aggregation labels such as “First” or “Sum” in user-facing titles where possible.

---

<a id="-visuals-and-how-to-read-them"></a>

## ![📈 Visuals and How to Read Them](https://img.shields.io/badge/%F0%9F%93%88%20Visuals%20and%20How%20to%20Read%20Them-4B0DAA?style=for-the-badge)

### Horizontal Bar Chart
Best for comparing category values, such as score percentage by subject. Read the category labels first, then compare bar lengths and the axis scale.

### Line Chart
Best for viewing a value across an ordered series, such as terms. Use a numeric or custom sort field to keep terms in the intended sequence.

### Table / Matrix
Best for showing exact values and multiple fields together. Conditional formatting can highlight patterns, but its legend and thresholds should be clear.

### KPI Cards
Best for communicating a few high-priority values quickly. Cards should have short labels, clear units, and sensible filter behavior.

### Gauge
Best for showing a value against a defined range or target. The maximum and target should reflect the real metric, not arbitrary display settings.

### Slicers
Slicers provide user-controlled filtering. Their selections should update the intended visuals and should not create confusing or unintended cross-filtering.

---

<a id="-filters-and-interactivity"></a>

## ![🎛️ Filters and Interactivity](https://img.shields.io/badge/%F0%9F%8E%9B%EF%B8%8F%20Filters%20and%20Interactivity-6F2DBD?style=for-the-badge)

The overview screenshot shows the following slicers:

| Filter | Use |
|---|---|
| Section | Explore records for a specific section |
| Class | Focus on a class |
| Subject | Compare or isolate subject data |
| Term | Review a selected term |

### Interaction checklist
- Verify slicer-to-visual interactions using **Format → Edit interactions**.
- Make sure all relevant charts respond as expected.
- Check that page navigation buttons work.
- Confirm that clear/reset buttons restore the intended default state.
- Keep the selected filters visible to users.
- Test drill-through or tooltip behavior, if configured.
- Use consistent slicer styles across pages.

---

<a id="-data-and-dataset"></a>

## ![🗂️ Data and Dataset](https://img.shields.io/badge/%F0%9F%97%82%EF%B8%8F%20Data%20and%20Dataset-D83EAA?style=for-the-badge)

The report appears to use student, academic performance, attendance, and behavior-related fields. The actual CSV file and column definitions were not provided with these screenshots, so this section is a documentation framework rather than a verified schema.

### Dataset screenshot

Add your CSV preview screenshot here:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5cf0c38f-c90b-46d9-97ef-3303e7eb4be9" />

> [!TIP]
> Replace `images/csv_dataset_placeholder.png` with your actual CSV screenshot filename. The README image will display once the file is added to the repository.

### Dataset documentation template

| Field | Description | Data Type | Example / Rule |
|---|---|---|---|
| StudentID | Student identifier | Text | Keep as text; do not sum |
| Name | Student name | Text | Apply privacy rules before public sharing |
| Class | Class or grade | Whole number / category | Validate allowed values |
| Section | Section name | Text / category | Standardize labels |
| Gender | Gender category | Text / category | Use only for legitimate analysis |
| Subject | Subject name | Text / category | Standardize spelling |
| Term | Academic term | Text / category | Create a custom sort order |
| Score | Academic score | Number | Validate range and missing values |
| Attendance | Attendance measure | Number | Confirm denominator and scale |
| BehaviorType | Behavior record category | Text / category | Standardize categories |
| Notes | Behavior note | Text | Review sensitive information before sharing |

> [!WARNING]
> **Please update this table to match your real CSV column names and definitions.**

---

<a id="-data-preparation-workflow"></a>

## ![🧹 Data Preparation Workflow](https://img.shields.io/badge/%F0%9F%A7%B9%20Data%20Preparation%20Workflow-2797E8?style=for-the-badge)

A typical Power BI data preparation workflow for this project may include the following steps. Only include steps that you actually performed in Power Query or another data-preparation tool.

1. **Import data:** Load the provided CSV or source tables into Power BI.
2. **Review columns:** Check field names, data types, and sample values.
3. **Clean identifiers:** Keep student identifiers as text and check for unexpected duplicates.
4. **Standardize categories:** Make class, section, subject, term, and behavior labels consistent.
5. **Handle missing values:** Review blanks and decide whether to keep, correct, or exclude them.
6. **Validate numeric fields:** Check score and attendance ranges.
7. **Prepare term ordering:** Create a sort key if terms are not naturally ordered.
8. **Create measures:** Define averages, percentages, counts, and categories using verified business rules.
9. **Build visuals:** Use cards, charts, tables, slicers, and tooltip/page navigation.
10. **Validate report behavior:** Test filters, relationships, totals, and interactions.

### Data quality checks
- Are StudentID values present and consistent?
- Are there duplicate student records where only one profile should exist?
- Are scores within the expected range?
- Is attendance stored as a fraction, percentage, or count?
- Are terms sorted in the correct academic order?
- Are category labels spelled consistently?
- Are behavior records linked to the intended student?
- Do totals and averages make sense for the selected filters?

---

<a id="-data-model"></a>

## ![🧩 Data Model](https://img.shields.io/badge/%F0%9F%A7%A9%20Data%20Model-101B86?style=for-the-badge)

Add your Power BI Model View screenshot here:

![Power BI Data Model](images/data_model_placeholder.png)

> [!TIP]
> Replace `images/data_model_placeholder.png` with your actual Model View screenshot.

### Model documentation
The exact model tables and relationships must be described from the real PBIX Model View. Do not assume a relationship just because two tables contain a StudentID column.

When documenting the model, include:
- Table name and purpose.
- Primary key or unique identifier, if one exists.
- Foreign key fields.
- Relationship direction and cardinality.
- Whether a date/term dimension is used.
- Which table contains student profile attributes.
- Which table contains score, attendance, or behavior records.
- Whether measures are calculated columns or DAX measures.

### Relationship review checklist
- Avoid unintended many-to-many relationships.
- Confirm the key fields use compatible data types.
- Check whether a student has multiple score or behavior records.
- Verify filter direction and the expected visual behavior.
- Test totals after filtering a student, subject, term, and section.

---

<a id="-design-system-and-color-palette"></a>

## ![🎨 Design System and Color Palette](https://img.shields.io/badge/%F0%9F%8E%A8%20Design%20System%20and%20Color%20Palette-4B0DAA?style=for-the-badge)

The report uses an academic and professional purple/blue theme with light backgrounds. This combination helps maintain a consistent visual identity while keeping charts and text readable.

| Design Role | Suggested Color | Hex Code |
|---|---|---|
| Primary navy | Deep academic blue | `#101B86` |
| Main purple | Strong purple | `#4B0DAA` |
| Dark purple | Deep violet | `#2B006E` |
| Accent purple | Bright purple | `#6F2DBD` |
| Light lavender | Header/background tint | `#F3EDFF` |
| White | Cards and canvas | `#FFFFFF` |
| Light gray | Page/canvas neutral | `#F5F5F7` |
| Dark text | Main labels | `#172554` |
| Magenta accent | Subject chart accent | `#D83EAA` |
| Teal/blue accent | Optional trend highlight | `#2797E8` |

### Formatting guidelines
- Use dark navy/purple for headings and navigation.
- Keep card backgrounds white or very light lavender.
- Use a consistent font family and hierarchy.
- Align KPI cards and chart edges carefully.
- Use one accent color for a chart unless category comparison requires multiple colors.
- Avoid excessive shadows, borders, and decorative elements.
- Maintain contrast between text and background.
- Keep page titles, slicers, and visual titles consistent.
- Use conditional colors only when they communicate a defined meaning.

---

<a id="-user-guide"></a>

## ![🧭 User Guide](https://img.shields.io/badge/%F0%9F%A7%AD%20User%20Guide-6F2DBD?style=for-the-badge)

1. Open the Power BI report.
2. Start from the Welcome / Navigation page.
3. Select **Overview** to explore group-level information.
4. Choose Section, Class, Subject, and Term filters.
5. Review KPI cards for a quick summary.
6. Compare subject score bars and term trend values.
7. Use the student table to locate a record.
8. Navigate to Student Profile for a focused view, if configured.
9. Review profile cards, attendance, average score, and behavior records.
10. Clear slicers or return to the overview when starting a new analysis.

---

<a id="-insights-and-potential-use-cases"></a>

## ![💡 Insights and Potential Use Cases](https://img.shields.io/badge/%F0%9F%92%A1%20Insights%20and%20Potential%20Use%20Cases-D83EAA?style=for-the-badge)

The visuals can support analysis such as:

- Comparing displayed score percentages across subjects.
- Reviewing score changes across academic terms.
- Examining attendance alongside average score.
- Finding a particular student record from the table.
- Reviewing behavior entries in their recorded context.
- Comparing groups after applying class or section filters.
- Supporting teacher or academic-team discussions with a visual summary.

### Responsible interpretation
A dashboard is a decision-support tool, not a complete assessment of a student. Score and attendance patterns should be interpreted alongside classroom context, data quality, and appropriate professional judgment. Behavior notes and student identifiers should be treated as confidential information.

---

<a id="-quality-checks-and-limitations"></a>

## ![✅ Quality Checks and Limitations](https://img.shields.io/badge/%E2%9C%85%20Quality%20Checks%20and%20Limitations-2797E8?style=for-the-badge)

Before sharing the report, validate:

- KPI values against the source data.
- Score and attendance units and formatting.
- Student-level card values when multiple records exist.
- Correct term order in charts.
- Conditional formatting rules and their legend.
- Slicer interactions on all pages.
- Navigation buttons and bookmark actions.
- Tooltip page assignment and filtering.
- Model relationships and filter direction.
- Privacy of student names, IDs, and behavior notes.

### Known documentation limitations
- Screenshots do not reveal the complete DAX definitions.
- The exact source CSV schema is not visible here.
- The full data model and relationships need confirmation from Power BI Model View.
- KPI aggregation and performance-category thresholds must be verified in the PBIX.
- Sample values in screenshots should not be presented as universal results.

---

<a id="-future-enhancements"></a>

## ![🚀 Future Enhancements](https://img.shields.io/badge/%F0%9F%9A%80%20Future%20Enhancements-101B86?style=for-the-badge)

Possible next steps, if relevant to the project:
- Add a dedicated attendance trend page.
- Add a score distribution view.
- Add a student search or drill-through experience.
- Create a clear performance-category legend.
- Add targets or benchmarks with meaningful definitions.
- Improve accessibility with stronger contrast and alt text.
- Add a date/term dimension for reliable ordering.
- Add a report-level explanation tooltip for complex KPIs.
- Add data refresh documentation and a validation checklist.
- Prepare a privacy-safe demo dataset for public GitHub sharing.

---

<a id="-project-structure"></a>

## ![📁 Project Structure](https://img.shields.io/badge/%F0%9F%93%81%20Project%20Structure-4B0DAA?style=for-the-badge)

```text
Student-Performance-Analytics/
│
├── README.md
├── Student_Performance_Dashboard.pbix
├── data/
│   └── student_dataset.csv
├── images/
│   ├── 01_student_performance_overview.webp
│   ├── 02_student_profile_page.webp
│   ├── 03_tooltip_page.webp
│   ├── 04_overview_dashboard_view.webp
│   ├── 05_project_welcome_page.webp
│   ├── data_model_placeholder.png
│   └── csv_dataset_placeholder.png
└── docs/
    └── data_dictionary.md
```

> [!CAUTION]
> Do not upload confidential student data or real student identifiers to a public repository. Use an anonymized sample dataset or remove sensitive fields before publishing.

<a id="-conclusion"></a>

## ![🏁 Conclusion](https://img.shields.io/badge/%F0%9F%8F%81%20Conclusion-6F2DBD?style=for-the-badge)

The **Student Performance Analytics Dashboard** brings student academic and supporting information into an interactive Power BI report. Its overview page supports filtered exploration, the student profile page provides a closer look at an individual record, and the supporting tooltip and navigation design improve the report experience.

The project demonstrates dashboard layout, KPI presentation, chart-based comparison, slicer-driven analysis, student-level reporting, and consistent visual styling. With verified measure definitions, a documented data model, and privacy-safe sample data, it can serve as a clear and professional analytics portfolio project.

---

<div align="center">

### 🎓 Student Performance Analytics
**Explore Data • Understand Patterns • Support Better Academic Decisions**

*Created with Microsoft Power BI*

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:D83EAA,50:4B0DAA,100:101B86&height=100&section=footer" width="100%" alt=""/>
