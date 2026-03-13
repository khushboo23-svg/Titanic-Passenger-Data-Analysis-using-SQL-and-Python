# 🚢 Titanic Passenger Data Analysis using SQL and Python

![Titanic Ship](https://upload.wikimedia.org/wikipedia/commons/f/fd/RMS_Titanic_3.jpg)

## 📌 Project Overview

This project demonstrates how to combine **Python**, **SQL**, and **data analysis techniques** using a real-world dataset.
The dataset contains information about passengers aboard the Titanic, including their age, class, fare, and survival status.

The project shows how to:

* Load a dataset from the internet
* Store the dataset in a SQL database
* Execute SQL queries for data analysis
* Display results in formatted tables
* Perform basic database operations such as **INSERT, UPDATE, and DELETE**

---

## 🛠 Technologies Used

* **Python**
* **pandas**
* **SQLite**
* **tabulate**
* **Jupyter Notebook**

---

## 📊 Dataset

The dataset used in this project is the **Titanic passenger dataset**, which contains details such as:

* Passenger ID
* Survival status
* Passenger class
* Name
* Sex
* Age
* Number of siblings/spouses aboard
* Fare paid
* Cabin
* Port of embarkation

Dataset source:
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

---

## 📂 Project Workflow

1. Load the Titanic dataset from a CSV file
2. Clean column names to make them SQL-friendly
3. Create an SQLite database
4. Store the dataset as a SQL table
5. Run SQL queries for analysis
6. Display results in formatted tables

---

## 🔎 SQL Queries Demonstrated

The following SQL operations are implemented in this project:

### SELECT

Retrieve all rows from the table.

### LIMIT

Retrieve a limited number of rows.

### WHERE

Filter rows based on conditions.

### ORDER BY

Sort query results.

### GROUP BY

Aggregate data for analysis.

### INSERT

Add new records to the table.

### UPDATE

Modify existing records.

### DELETE

Remove records from the table.

---

## 📈 Example Analyses

Some analyses performed in this project include:

* Finding passengers who paid the highest fares
* Counting passengers by class
* Filtering passengers based on fare
* Viewing subsets of the dataset

---

## ▶️ How to Run the Project

1. Install required libraries:

```bash
pip install pandas tabulate
```

2. Open the Jupyter Notebook.

3. Run all cells to:

   * Load the dataset
   * Store it in the database
   * Execute SQL queries
   * Display results in formatted tables.

---

## 📷 Example Output

Query results are displayed in **beautiful formatted tables** using the `tabulate` library.

Example:

| passengerid | name                       | age | fare  |
| ----------- | -------------------------- | --- | ----- |
| 1           | Braund, Mr. Owen Harris    | 22  | 7.25  |
| 2           | Cumings, Mrs. John Bradley | 38  | 71.28 |

---

## 📚 Learning Outcomes

After completing this project you will understand:

* How Python interacts with SQL databases
* How to convert CSV datasets into SQL tables
* How to run SQL queries inside Python
* How to format and present data results

---

## 👨‍💻 Author

Data analysis project demonstrating **SQL + Python integration using the Titanic dataset** by Khushboo.
