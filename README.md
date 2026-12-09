# Water-Quality-Monitoring-Quality-Control-Dashboard
A Water Quality Dashboard designed for the Water Quality Monitoring (WQM) Quality Assurance team to track and evaluate quality control sample exceedances, assess instrument performance, and verify the effectiveness of sampling techniques to ensure the reliability and integrity of water quality data.
# Water Quality QC Monitoring Dashboard


can you desrcibe my dashbaord for github



An interactive Power BI dashboard for tracking field QC blank results across water quality monitoring programs. It gives a weekly view of how often blanks are returning hits, so contamination or sampling issues are caught early.

<img width="2048" height="1112" alt="{04078DFF-235A-4697-821D-3E2B65DD786E}" src="https://github.com/user-attachments/assets/6225a6a0-9c25-45c6-8bb8-81ef62019465" />


## Purpose

QC blanks are collected alongside routine samples to confirm that sampling and lab procedures aren't introducing contamination. This dashboard flags when the blank hit rate rises above the **10% acceptance threshold**. It also shows which parameters, stations and months are driving the problems.

## Features

- **Summary cards:** total QC analyses, overall hit rate, total blank hits, and the parameter (Acode) and station with the most hits
- **Region filter:** view results for OKEE, FOC or NON-WQM separately or together
- **Year selector:** filter results by year
- **Hit rate by parameter:** bar chart ranking each analyte (DOC, color, turbidity, nutrients, etc.) by blank hit percentage
- **Monthly trend:** line chart of total blank hits over time, to spot seasonal patterns or sudden spikes
- **Parameter × month heatmap:** color-coded table of hit rates, so problem months stand out at a glance
- **Drill-through tooltips:** hover over a cell to see total samples, hits, hit % and which stations were affected
- **Stations with the most hits:** ranked chart showing which sites need follow-up

## How It's Used

The dashboard is reviewed weekly. Any parameter or station above 10% is flagged for follow-up, such as checking field procedures, equipment cleaning, reagent water or lab results.

## Tools

- Power BI Desktop (data model, DAX measures, visuals)
- ODBC connection to the water quality database
- Conditional formatting and report-page tooltips
