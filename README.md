# CPS School Performance (Historical)

## Project Overview
This project analyzes historical Chicago Public Schools data to explore how school performance patterns vary across communities and how behavioral, attendance, and 
academic indicators interact across schools.  The goal was to move beyond simple performance rankings and instead identify pattern differences between expected and 
unexpected school outcomes, particularly around student misconduct rates.

## Business / Policy Problem:
School districts and communities often rely on overall performance ratings, but those ratings can hide important patterns.
This analysis explores:

    -How student behavior trends align (or don’t align) with school performance levels
    -Whether attendance or academic indicators differ among behavioral outliers
    -How school performance patterns vary across communities

This type of analysis can support:

    -Targeted intervention strategies
    -Resource allocation decisions
Early identification of schools that may need additional support

## Tools Used
    -SQL: primary analysis and view creation
    -Excel: data cleaning and variable selection
    -Tableau: visualization and pattern storytelling

## Dataset
Historical CPS School Progress Report data including:

    -School performance level (Level 1–3)
    -Student attendance
    -Student misconduct rate (per 100 students)
    -Academic indicators (ISAT Exceeding Math & Reading)
    -School climate survey metrics (instruction, leadership, parent engagement)
    -Geographic community data

Framed as historical pattern analysis, not current policy evaluation.

## Data Preparation
Key preparation steps included:

    -Removing schools with insufficient performance data
    -Standardizing numeric metrics (attendance, misconduct rates, test scores)
    -Reducing high-noise test variables to core academic indicators
    -Handling missing survey data by using it only for exploratory context

## Key Analysis Performed
    -Behavioral Distribution Analysis
    -Identified top and bottom 25% misconduct rate thresholds
    -Classified schools into behavioral bands (low, typical, high)
    -Performance Alignment Modeling

Created custom classification groups:

    -Aligned expectations
    -Lower than expected misconduct
    -Higher than expected misconduct

This allowed identification of behavioral outlier schools within performance levels.

Pattern Comparison Analysis
Compared groups across:

    -Attendance patterns
    -Academic performance indicators
    -Community distribution

## Key Findings
    -Student misconduct showed the strongest separation across performance levels.
    -Attendance showed minimal variation across performance groups
    -Some lower-performing schools demonstrated unexpectedly low misconduct, suggesting additional internal or environmental factors may influence outcomes
    -Community patterns existed but were not fully deterministic of performance outcomes

## Analytical Insight
School performance appears to be influenced by multiple interacting factors rather than a single driver.
Behavioral indicators alone do not fully explain academic performance differences, reinforcing the importance of multi-factor analysis when evaluating school 
performance.

## Potential Real-World Applications
    -Early identification of schools showing early warning indicators
    -More targeted behavioral and academic intervention strategies
    -Community-level resource planning

## What This Project Demonstrates
    -Multi-layer SQL view modeling
    -Outlier detection using percentile banding
    -Translating messy real-world public data into structured analysis
    -Careful interpretation of incomplete or historical datasets
    -Moving from descriptive analysis → pattern insight

📁 Repository Contents

SQL analysis queries and view creation scripts

Cleaned dataset (or structure description if restricted)

Tableau visualization outputs

Project documentation
