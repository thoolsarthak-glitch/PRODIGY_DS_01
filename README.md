# PRODIGY_DS_01 – Population Distribution Visualization

**Organization:** Prodigy InfoTech  
**Internship:** Data Science Internship  
**Task:** Task 01 – Population Distribution Visualization  
**Dataset:** World Bank – Population, total (`SP.POP.TOTL`)  
**Development Environment:** Visual Studio Code (VS Code) with the Jupyter extension

## 1. Objective

The objective of this task is to visualize population distribution across countries using:
- A horizontal bar chart showing the 10 most populous countries.
- A histogram showing the distribution of population across countries.

The analysis uses population data obtained from the World Bank API.

## 2. Tools and Technologies

- Python 3
- Visual Studio Code (VS Code)
- Jupyter extension for VS Code
- Requests
- Pandas
- NumPy
- Matplotlib

## 3. Dataset

The notebook retrieves the World Bank Population, total indicator (`SP.POP.TOTL`) through the World Bank API.

Population indicator API:

https://api.worldbank.org/v2/country/all/indicator/SP.POP.TOTL?format=json&per_page=20000

Country metadata API:

https://api.worldbank.org/v2/country?format=json&per_page=400

The notebook filters out regional and income aggregates, removes records with missing required values, and selects the latest year available in the downloaded data.

## 4. Project Structure

```text
PRODIGY_DS_01/
│
├── task01.ipynb
├── dataset.csv
├── output.png
├── README.md
│
└── outputs/
    ├── top_10_countries_bar_chart.png
    ├── population_distribution_histogram.png
    └── population_latest_year_cleaned.csv
```

The `outputs` files are generated when the notebook is executed. The `dataset.csv` file is also generated/updated by the notebook.

## 5. Implementation Steps

1. Imported the required Python libraries.
2. Created an output directory to store generated files.
3. Downloaded population data from the World Bank API using the Requests library.
4. Converted the API response into a Pandas DataFrame.
5. Renamed columns and converted year and population values to numeric data types.
6. Removed records with missing required values.
7. Retrieved country metadata and filtered out regional and income aggregates.
8. Selected the latest available year and removed duplicate country-code records.
9. Saved the cleaned population dataset as a CSV file.
10. Calculated descriptive statistics, including mean, median, minimum and maximum population.
11. Identified the 10 most populated countries.
12. Created and saved a horizontal bar chart and a population-distribution histogram.

## 6. Visualizations

### Top 10 Most Populous Countries

The horizontal bar chart compares the population of the 10 most populous countries in the latest available year.

### Population Distribution Histogram

The histogram shows how country populations are distributed. A logarithmic scale is used on the x-axis to make it easier to view countries with widely differing population sizes. Mean and median reference lines are also displayed.

The generated chart images are saved in the `outputs/` directory.

## 7. How to Run the Project in VS Code

1. Install Python 3 from https://www.python.org/downloads/.
2. Install Visual Studio Code from https://code.visualstudio.com/.
3. Open VS Code and install the **Python** and **Jupyter** extensions.
4. Open the `PRODIGY_DS_01` project folder in VS Code.
5. Open `task01.ipynb`.
6. Select an installed Python 3 kernel when prompted.
7. Open the VS Code terminal using **Terminal → New Terminal**.
8. Install the required libraries:

   ```bash
   pip install requests pandas numpy matplotlib
   ```

9. Ensure that your computer has an internet connection because the notebook downloads data from the World Bank API.
10. Click **Run All** in the notebook toolbar to execute all cells.
11. Check the generated CSV and chart files in the project folder and `outputs/` directory.

## 8. Results and Observations

The notebook:
- Displays the latest available year and the number of countries included.
- Reports missing values and duplicate country codes.
- Calculates descriptive population statistics.
- Lists the five most populated countries and visualizes the top ten.
- Calculates the share of the included population represented by the top ten countries.
- Compares the mean and median to provide a basic indication of distribution skew.

The exact year and values may change when the World Bank updates its data. Run the notebook to reproduce the latest results.

## 9. Conclusion

Task 01 was completed using Python in Visual Studio Code. World Bank population data was retrieved, cleaned and analyzed using Pandas and NumPy. Matplotlib was used to create a bar chart of the 10 most populous countries and a histogram of country population distribution. This task provided practical experience in data collection, data preprocessing, descriptive analysis and data visualization.

---

**Submitted as part of the Prodigy InfoTech Data Science Internship – Task 01.**

