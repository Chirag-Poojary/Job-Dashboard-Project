# Job Market Analytics Dashboard (Power BI)

## Project Overview

This project presents an interactive **Job Market Analytics Dashboard** built using Microsoft Power BI. The dashboard provides comprehensive insights into global job demand, salary benchmarks, hiring platforms, and role-specific analytics.

The solution is designed to simulate a real-world workforce intelligence system that helps:

- Job seekers understand market demand and salary trends
- Recruiters analyze hiring distribution
- Organizations benchmark compensation strategies

---

## Dashboard Architecture

The project consists of two main report views:

### 1. Executive Overview – "Jobs Dashboard"
![Dashboard Page 1](images/Page1.png)

### 2. Role-Level Drill Through – Example: "Data Engineer"
![Dashboard Page 1](images/Page2.png)

Both dashboards are fully interactive and connected through dynamic filtering and drill-through functionality.

---

# Executive Dashboard – Key Highlights

## High-Level KPIs

- **Total Job Listings:** 479K  
- **Median Yearly Salary:** $113K  
- **Median Hourly Salary:** $48  
- **Salary Star Rating Indicator**

This section provides an executive summary of overall job market performance.

---

## Job Trend Analysis (2024)

- Monthly job posting trends visualized across the year
- Clear identification of peak hiring months
- Observed decline toward Q4 with recovery toward year-end

Business Insight:
Hiring demand fluctuates seasonally, with strong mid-year hiring and noticeable slowdown in later months.

---

## Salary Comparison (Yearly vs Hourly)

Scatter plot comparing:

- Median Yearly Salary
- Median Hourly Salary
- Different job roles (Data Engineer, Data Scientist, Machine Learning Engineer, etc.)

Insight:
Technical engineering roles command higher compensation bands compared to analytical roles.

---

## Highest Paying Jobs

Bar chart ranking job roles by total job count and salary strength.

Top roles include:
- Data Engineer
- Data Analyst
- Data Scientist
- Senior Data Engineer
- Machine Learning Engineer

---

## Detailed Role Table

Interactive matrix displaying:

- Job Title
- Job Count
- Median Yearly Salary
- Median Hourly Salary
- Trend Indicator (Sparkline)

This provides structured role-level comparison in a single consolidated view.

---

# Drill-Through Dashboard – Data Engineer (Example)

This page enables deep analysis of a specific job title.

## Salary Range Indicators

- Yearly Salary Gauge (Min to Max range)
- Hourly Salary Gauge
- Current Average Highlighted

Data Engineer Snapshot:
- Average Yearly Salary: ~$126K
- Average Hourly Salary: ~$59

---

## Work From Home (WFH %)

Donut chart indicating remote work availability.

Insight:
Majority of listings are non-remote, with a smaller but significant percentage offering WFH.

---

## Degree Requirement Analysis

- Percentage of job postings requiring a formal degree
- Percentage without degree mention

Insight:
A notable portion of roles do not explicitly mandate a degree, indicating skills-based hiring trends.

---

## Health Insurance Offering

Percentage of listings that mention health insurance benefits.

---

## Job Count per Country (Global Map)

Geographical distribution of job postings using interactive world map visualization.

Insight:
North America and Europe dominate job opportunities, with emerging demand in Asia-Pacific regions.

---

## Hiring Platform Analysis

Bar chart identifying which platforms contribute the most job listings:

- LinkedIn (Highest)
- Indeed
- BeBee
- Dice
- Other platforms

Insight:
LinkedIn is the dominant hiring channel in the dataset.

---

## Job Type Distribution

Treemap visualization of job types:

- Full-time (Majority share ~89%)
- Contract
- Part-time
- Others

Insight:
Full-time roles overwhelmingly dominate hiring patterns.

---

# Data Model & Technical Implementation

## Data Preparation (Power Query)

- Cleaned salary ranges
- Standardized categorical fields
- Removed duplicates
- Extracted experience-level information
- Structured location data

## Data Modeling

- Implemented relational data modeling
- Fact-based job listing structure
- Optimized relationships for performance

Additional measures include:

- Salary range calculations
- Percentage contribution metrics
- Dynamic drill-through filters
- Trend indicators using time intelligence functions

---

# Key Business Insights

- Data Engineer roles offer competitive compensation compared to most analytical roles.
- Hiring activity shows seasonal fluctuations across 2024.
- LinkedIn is the primary job listing platform.
- Full-time positions dominate market demand.
- Remote work availability exists but remains limited relative to on-site roles.
- Geographic concentration remains strongest in North America and Europe.

---

# Skills Demonstrated

- End-to-end data cleaning and transformation
- DAX measure creation
- Interactive drill-through implementation
- Executive dashboard storytelling
- KPI identification and business insight extraction
- Visual hierarchy and UX optimization

---

# How to Use

1. Download the `Job Dashboard.pbix` file.
2. Open using Microsoft Power BI Desktop.
3. Interact with slicers and filters.
4. Use drill-through to analyze individual job roles in detail.

---

# Author

Chirag Poojary  
Aspiring Data Scientist | Data Analyst  
Mumbai, India  

---

# Project Purpose

This project was developed as part of my data analytics portfolio to demonstrate practical dashboarding skills, business-focused thinking, and real-world workforce analytics capability.
