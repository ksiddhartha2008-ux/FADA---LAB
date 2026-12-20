# FADA Lab

This repository contains the Python programs and datasets for the FADA Lab practical experiments.

## Experiments

### Experiment 1: Reading CSV and JSON Files and Combining Data

**Program:** `exp-1.py`

- Reads student marks from `students.csv`.
- Reads college and subject information from `supplementary.json`.
- Calculates each student's total marks and grade.
- Combines the student records and supplementary information.
- Saves the combined output in `combined_results.json`.

### Experiment 2: Data Cleaning, Analysis, and NumPy Vectorisation

**Program:** `exp-2.py`

- Loads retail sales data from `retail_sales.csv`.
- Displays dataset information and missing values.
- Removes duplicate rows and fills missing quantity values using the median.
- Converts relevant columns to numeric data types.
- Filters and sorts sales records.
- Groups data by category and calculates summary statistics.
- Compares NumPy vectorised calculations with a Python loop.

### Experiment 3: Descriptive Statistics, Probability, and Correlation

**Program:** `exp-3.py`

- Loads student performance data from `student_performance.csv`.
- Calculates mean, median, mode, variance, and standard deviation.
- Calculates the probability of passing.
- Calculates conditional probability for students studying more than four hours.
- Calculates the correlation between study hours and marks.

## Repository Structure

```text
FADA---LAB/
├── exp-1.py
├── exp-2.py
├── exp-3.py
├── students.csv
├── supplementary.json
├── combined_results.json
├── retail_sales.csv
├── student_performance.csv
└── README.md
```

## Requirements

- Python 3
- pandas
- NumPy

Install the required Python packages:

```bash
python -m pip install pandas numpy
```

## How to Run

Open a terminal in the repository folder.

Run Experiment 1:

```bash
python exp-1.py
```

Run Experiment 2:

```bash
python exp-2.py
```

Run Experiment 3:

```bash
python exp-3.py
```

The programs use the CSV and JSON files stored alongside the Python scripts. Experiment 1 writes its combined output to `combined_results.json`.

## Academic Details

- **Subject:** FADA Lab
- **Academic Year:** 2026–2027
- **Prepared by:** K. Siddhartha
- **College:** Malla Reddy Technical Campus
