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

**Console output:**

```text
STUDENT MARKS REPORT - K. SIDDHARTHA
------------------------------------------
Siddhartha  Total: 273 Grade: A
Anu         Total: 251 Grade: B
Latha       Total: 217 Grade: C
Rahul       Total: 199 Grade: D
------------------------------------------
Supplementary data loaded: Malla Reddy Technical Campus
Saved combined JSON file: combined_results.json
```

### Experiment 2: Data Cleaning, Analysis, and NumPy Vectorisation

**Program:** `exp-2.py`

- Loads retail sales data from `retail_sales.csv`.
- Displays dataset information and missing values.
- Removes duplicate rows and fills missing quantity values using the median.
- Converts relevant columns to numeric data types.
- Filters and sorts sales records.
- Groups data by category and calculates summary statistics.
- Compares NumPy vectorised calculations with a Python loop.

**Console output:**

```text
ORIGINAL DATASET
   OrderID  Product     Category  Quantity  Price   Sales
0      101   Laptop  Electronics       2.0  55000  110000
1      102    Mouse  Accessories       5.0    500    2500
2      103  Keyboard  Accessories       3.0   1200    3600
3      104   Monitor  Electronics       1.0  12000   12000
4      105    Mouse  Accessories       NaN    500    2500
5      106   Laptop  Electronics       1.0  55000   55000
6      106   Laptop  Electronics       1.0  55000   55000

DATASET INFORMATION
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 7 entries, 0 to 6
Data columns (total 6 columns):
#   Column    Non-Null Count  Dtype
0   OrderID   7 non-null      int64
1   Product   7 non-null      object
2   Category  7 non-null      object
3   Quantity  6 non-null      float64
4   Price     7 non-null      int64
5   Sales     7 non-null      int64

MISSING VALUES
OrderID     0
Product     0
Category    0
Quantity    1
Price       0
Sales       0
dtype: int64

CLEANED DATA
   OrderID  Product     Category  Quantity  Price   Sales
0      101   Laptop  Electronics       2.0  55000  110000
1      102    Mouse  Accessories       5.0    500    2500
2      103  Keyboard  Accessories       3.0   1200    3600
3      104   Monitor  Electronics       1.0  12000   12000
4      105    Mouse  Accessories       2.0    500    2500
5      106   Laptop  Electronics       1.0  55000   55000

SALES OF 10000 OR MORE
   OrderID Product   Sales
0      101  Laptop  110000
3      104  Monitor   12000
5      106  Laptop   55000

SORTED BY SALES
   OrderID Product   Sales
0      101  Laptop  110000
5      106  Laptop   55000
3      104  Monitor   12000
2      103  Keyboard    3600
1      102  Mouse     2500
4      105  Mouse     2500

CATEGORY-WISE SUMMARY
             Total_Quantity  Total_Sales  Average_Sales
Category
Accessories             10.0         8600    2866.666667
Electronics              4.0       177000   59000.000000

NUMPY VS PYTHON LOOP
Results are equal: True
NumPy vectorised time: 0.000625 seconds
Python loop time: 0.013412 seconds
```

The execution times shown above are representative and will vary between runs.

### Experiment 3: Descriptive Statistics, Probability, and Correlation

**Program:** `exp-3.py`

- Loads student performance data from `student_performance.csv`.
- Calculates mean, median, mode, variance, and standard deviation.
- Calculates the probability of passing.
- Calculates conditional probability for students studying more than four hours.
- Calculates the correlation between study hours and marks.

**Console output:**

```text
STUDENT PERFORMANCE DATASET
  Student  Study_Hours  Marks Result
0    Asha            2     45   Pass
1  Bharat            3     50   Pass
2  Charan            4     55   Pass
3   Divya            5     65   Pass
4    Esha            6     68   Pass
5  Farhan            7     72   Pass
6    Gita            8     80   Pass
7    Hari            2     42   Pass
8    Isha            9     90   Pass
9     Jay            5     60   Pass

STATISTICS FOR Study_Hours
Mean: 5.1
Median: 5.0
Mode: [2, 5]
Variance: 5.877777777777777
Standard Deviation: 2.4244128727957572

STATISTICS FOR Marks
Mean: 62.7
Median: 62.5
Mode: [42, 45, 50, 55, 60, 65, 68, 72, 80, 90]
Variance: 237.1222222222222
Standard Deviation: 15.398773399924496

PROBABILITY
Total students: 10
Students passed: 10
Probability of passing: 1.00
Students studying more than 4 hours: 6
Passed among them: 6
P(Pass | Study Hours > 4): 1.00

Correlation between study hours and marks: 0.992
```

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
