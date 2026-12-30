Live Dashboard - https://vastu-an.github.io/Hospital-Network-Executive-Dashboard/healthcare_executive_dashboard.html
# Healthcare Data Analytics

What should hospital management know from 54,966 admission records? This project cleans and analyses healthcare data with Python, then presents the results in an executive dashboard.

## Key findings

- Admissions are spread almost evenly across six medical conditions (9,095 to 9,218 each).
- Five insurance providers each cover about 20% of admissions.
- Average billing per admission is about 25,595, with no sustained rise or fall from May 2019 to May 2024.
- Patients aged 60 and over have a similar average bill to the overall average.
- 6,038 emergency admissions had abnormal test results.
- 5,497 admissions fall in the top 10% by billing amount.

## Questions explored

1. Which medical condition affects the most patients?
2. How is patient age distributed?
3. How has average cost changed over time?
4. Is there a relationship between patient age and treatment cost?
5. Which insurance provider covers the most patients?

Ad-hoc analyses: emergency admissions by month, high-cost patient groups, and emergency cases with abnormal results.

## Data

`healthcare_dataset.csv` has 55,500 rows and 15 columns. Source: https://www.kaggle.com/datasets/prasad22/healthcare-dataset?resource=download

## Data preparation

- Removed 534 duplicate rows.
- Standardised the capitalisation of patient names.
- Replaced negative billing amounts with the column mean.
- Converted admission and discharge dates to date types.
- Added a length-of-stay column.

## Tools

Python, pandas, NumPy, Matplotlib and Jupyter Notebook. The HTML dashboard was built with AI assistance.

## Files

| File | Description |
|---|---|
| `Healthcare.ipynb` | Cleaning and analysis |
| `healthcare_executive_dashboard.html` | Executive dashboard |

## How to run

1. Clone this repository.
2. Install the libraries: `pip install pandas numpy matplotlib jupyter`
3. Place `healthcare_dataset.csv` in the same folder as the notebook.
4. Run `jupyter notebook Healthcare.ipynb`.

To view the dashboard, download the HTML file and open it in a browser.

## Limitations

- The dashboard's condition and insurer filters update only their own admission figures and chart highlight. The year filter updates only the billing trend.
- Monthly billing and age-group values in the dashboard are estimates measured from the notebook's charts.
- Negative billing amounts may be refunds or errors, so replacing them affects billing figures.

## Author

Utsav Anand · www.linkedin.com/in/vastuan
