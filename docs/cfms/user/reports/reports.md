---
alias: reports_user
---

# Reports

---

The CFMS provides a set of reports for usage and financial statistics. The reports are available to users through the [My Reports](../functions/myhomepage.md#7-my-reports) section in [My HomePage](../functions/myhomepage.md).


## Generating a report

Navigate to My HomePage > My Reports.

![](../../../assets/img/report_user_filter.png)

### Choosing a category
Reports are divided into categories based on the scope of the data.

- Facility Based Reports generate reports on facility usage.
- Lab Based Reports generate reports for the laboratory as a whole.
- Project - Lab Based Reports generate reports for individual projects within the laboratory.

>[!NOTE]
> For now, Project - Lab Based Reports are not used by CORE GIfMI.

### Choosing a report type
Choose now the report type to generate. The list of availabe reports depends on the selected category. The following table provides an overview of the available reports and their description.

| Report | Description | Facility Based Reports | Lab Based Reports | Project - Lab Based Reports | 
|----------|-------------|:---:|:---:|:---:|
| User Based Expenses | Displays expenses grouped by core facilities. | X |  |  |
| Expenses Over Period | Displays expenses incurred during the selected reporting period. |  | X | X |
| Expenses Month Over Month | Compares expenses across multiple months. |  | X | X |
| Usage Report | Provides usage report gropued by user. |  | X | X |
| Inventory | Provides an overview of inventory-related transactions and charges. |  | X | X  |

### Setting filter options

**Report Name**
:   Select a report. Leave this field empty, or select a previously saved report. Commonly used reports can be saved for quick access in the future. See Saving Reports below for details.

**Date Range**
:   Select the date range for the report. The fields available in this section vary depending on the selected Time Interval.

    - Monthly: Select a month and year.
    - Quarterly: Select a quarter and year.
    - Bi-annual: Select a half-year period and year.
    - Annual: Select a year.
    - Custom: Select a start date and time, and an end date and time.

**Attributes**
:   Select the attributes to include in the report.

    - Select All: Includes all available attributes for the selected report type.
    - Attributes: Select the attributes to filter the report. The available attributes depend on the selected report type. 

    By default, the report is generated using all available attributes. To filter the report, select the checkbox next to the attributes you want to include.


### Running and saving a report
Once you have configured the report options and filters, you can generate, save, or clear the report settings using the actions at the bottom of the page.

**Run Report**
:    Click *Run Report* to generate the report using the selected report type, filters, date range, and attributes. The report results are displayed on-screen and can be exported if required.

**Save and Run Report**
: If you regularly use the same report configuration, click *Save and Run Report* to save the selected report settings for future use. Saved reports can later be selected from the Report list when creating a new report, avoiding the need to reconfigure the filters each time.

**Clear Report**
: Click *Clear* to reset all selected report settings and filters to their default values.


## The report

The report is made of two parts.

### Chart
The graphical representation of the report is shown. The type of chart can be selected by clicking on the icons in the top left corner of the chart. The available display types are:

=== "pie chart"
    ![](../../../assets/img/report_pie_chart.png)

=== "bar chart"
    ![](../../../assets/img/report_bar_chart.png)

=== "line chart"
    ![](../../../assets/img/report_line_chart.png)

=== "donut chart"
    ![](../../../assets/img/report_donut_chart.png)

### Table

Report results are also presented in a hierarchical table that can be expanded to view additional details.
The data in the table depends on the report table.

The data in the table can be exported to Excel, Word or PDF.

![](../../../assets/img/report_table.png)