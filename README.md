[README.md](https://github.com/user-attachments/files/35838246/README.md)
# The Mental Cost of Housing Insecurity
### Exploring County-Level Health Patterns Using Python

**Savannah Phillips | Howard University**  
MATH 014 – Introduction to Data Science  
Instructor: Almaz Abebe | Fall 2026

## Project Overview

Growing up on the South Side of Chicago and studying economics at Howard University in Washington, DC, has shaped my interest in understanding how access to basic resources differs across communities. I wanted to take that interest beyond personal observations and use data to examine the relationship between housing insecurity and mental health.

For my final data science project, I used Python to clean, organize, analyze and visualize county-level health estimates. My goal was to identify meaningful patterns and better understand how housing and food insecurity relate to frequent mental distress, without assuming that one directly causes the other.

## Research Questions

**Main question:** Is higher housing insecurity associated with higher rates of frequent mental distress across included U.S. counties?

I also explored which counties had the highest and lowest housing insecurity estimates, how average county mental distress varied across represented states, and how food insecurity related to the other two measures.

## Dataset

I used the CDC PLACES: Local Data for Better Health, County Data, 2025 Release, accessed December 1, 2026. Although the dataset was released in 2025, the selected estimates are from 2023.

- Original dataset: 229,298 records, 22 columns and 40 unique measures.
- Final cleaned dataset: 2,299 counties and county equivalents across 39 states and Washington, DC.
- Main variables: housing insecurity, frequent mental distress and food insecurity.
- All three measures are modeled adult crude prevalence estimates expressed as percentages. Frequent mental distress refers to at least 14 mentally unhealthy days in the past 30 days.

[Access the original CDC dataset](https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/swc5-untb/about_data)

The original CSV exceeds GitHub's browser upload limit, so I have provided its source link here. The cleaned dataset is included in this repository.

## Data Cleaning and Analysis

I began by examining all 22 columns and directly used eight original columns during data preparation. I checked for missing values, duplicate records and invalid percentages, selected the relevant 2023 crude prevalence estimates, and removed the national aggregate.

I then reshaped the dataset so each county had one row and a separate column for each health measure. I excluded 658 incomplete county records instead of replacing missing estimates with zeros. The final cleaned dataset contains eight columns, including derived variables.

Using pandas, Matplotlib and Plotly, I calculated descriptive statistics, identified potential outliers, measured Pearson correlations and compared county and state-level patterns. My notebook contains nine visualizations, including two interactive charts.

## Key Findings

| Measure | Result |
| --- | --- |
| Average county housing insecurity | 12.46% |
| Average county frequent mental distress | 17.07% |
| Average county food insecurity | 16.27% |
| Housing insecurity and mental distress correlation | 0.63 |
| Food insecurity and mental distress correlation | 0.64 |
| Housing and food insecurity correlation | 0.98 |

Counties with higher housing insecurity generally had higher mental distress estimates. Average mental distress increased from 15.09% in the lowest housing insecurity group to 18.61% in the highest group, a difference of 3.52 percentage points.

One finding that stood out to me was the strong correlation between housing and food insecurity. As an economics student, I found this especially interesting because it raises questions about how different forms of resource insecurity may overlap. However, the analysis cannot isolate housing insecurity as the cause of mental distress.

## Visualizations

The notebook includes a housing insecurity histogram, a mental distress boxplot, a scatterplot of the main relationship, a correlation heatmap, an interactive county ranking, an interactive three-variable scatterplot, a housing insecurity quartile comparison, a comparison of county extremes, and a comparison of average mental distress across represented states.

## Project Files

| File | Description |
| --- | --- |
| `savannah_phillips_final_project.ipynb` | Complete Python analysis, code comments and visualizations |
| `savannah_phillips_final_project.html` | Rendered notebook with results and interactive charts |
| `savannah_phillips_final_project.csv` | Cleaned county-level dataset |
| Final report (PDF) | Research methodology, findings, discussion and references |
| `README.md` | Project overview and reproduction instructions |

## How to Run the Project

1. Download the original CSV from the CDC source linked above. Use the same dataset release and snapshot where available.
2. Name the original file `cdc_data.csv` and place it in the same folder as the Python notebook.
3. Install Python, Jupyter, pandas, Matplotlib and Plotly if needed.
4. Open `savannah_phillips_final_project.ipynb` in Jupyter and select Restart Kernel and Run All Cells.
5. The notebook will generate the cleaned CSV and all nine charts. To explore the interactive charts without running Python, download the HTML file and open it in a web browser.

A different snapshot of the source data may produce different results.

## Limitations and Conclusion

The final sample does not include every U.S. county. The estimates are modeled, the county averages are not population-weighted, and crude prevalence does not account for differences in age distributions. My findings describe associations between counties, not causal relationships or individual experiences.

This project helped me understand that data science is not simply about creating graphs or identifying correlations. It is also about asking thoughtful questions, making intentional decisions when cleaning data, recognizing limitations and communicating findings responsibly. I was able to connect my interest in economics and community development with the analytical skills I developed throughout this course.
