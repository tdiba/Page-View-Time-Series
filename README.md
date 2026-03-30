# Page-View-Time-Series

### Table of Contents
- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Tasks Completed](#tasks-completed)
- [Technologies Used](#technologies-used)
- [Clone the Repository](#clone-the-repository)


### Project Overview
This project analyzes and visualizes time series data using Python. It focuses on daily page views from the freeCodeCamp forum between May 2016 and December 2019. The goal is to clean the dataset and create meaningful visualizations that reveal trends, seasonality, and patterns in user activity over time. The project was part of the Freecode camp Python Certification.



### Project Objectives
The project answers the following key questions through data visualization:
- How have daily page views changed over time?
- What are the long-term trends in forum activity?
- How do page views vary across months and years?
- What seasonal patterns exist in the data?
- How are page views distributed across different time periods?


### Tasks Completed
1. Data Loading and Formatting
   - Loaded dataset
   - Converted date column into datetime format
   - Set date as the index for time series analysis
  
2. Data Cleaning
   - Removed outliers by filtering:
     - Top 2.5% of values
     - Bottom 2.5% of values
    
   - Ensured more accurate and meaningful visualizations
  
3. Line Plot (Trend Over Time)
   - Line plot shows the following:
     - Daily page views from 2016 to 2019
     - Overall growth trend in forum usage
     - Spikes and dips in activity over time
    
4. Bar Plot (Yearly & Monthly Averages)
   - Bar Plot shows the following:
     - Average daily page views for each month, grouped by year
     - Comparison of monthly performance across years
     - Identification of high and low traffic periods
    
5. Box Plots (Distribution Analysis)
   - The year-wise box plot shows distribution of page views per year
   - The month-wise box plot shows distribution of page views per month
  


### Technologies Used
- Python
- Pandas – data manipulation
- Matplotlib – line & bar charts
- Seaborn – box plots


### Clone the Repository
```bash
git clone https://github.com/tdiba/page-view-time-series-visualizer.git
cd page-view-time-series-visualizer
```
   
