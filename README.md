# 🎓 SQLite Student Database with Pandas

![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)  
![SQLite](https://img.shields.io/badge/SQLite-3.x-green.svg)  
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange.svg)

A Python project demonstrating how to use **SQLite** with **Pandas** for performing data analysis on a student database.  
It creates a table, inserts student records, and allows various operations such as querying, summarizing, and exporting data.

---

## ✨ Features
- 🗃️ Automatic database (`college.db`) and `students` table creation  
- ➕ Insert multiple student records  
- 👁️ Fetch and display records using **Pandas DataFrame**  
- 📊 Perform data analysis with Pandas:
  - Mean, statistics, and summaries
  - Grouping by `department` and `gender`
  - Filtering students by conditions (e.g., marks > 80)  
- 📤 Export results to **CSV (`output.csv`)**  

---

## ⚙️ Installation

##Clone the repository:

##git clone https://github.com/Dhivya-ramasamy123/Sqlite_Analysis.git

##Install required dependencies:
pip install pandas db-sqlite3

##Database Schema

##The project creates a students table with this schema:

CREATE TABLE IF NOT EXISTS students (
  student_id INTEGER PRIMARY KEY,
  name TEXT,
  department TEXT,
  marks INTEGER,
  gender TEXT,
  city TEXT
);
##📊 Sample Operations
##🔹 Viewing DataFrame
df = pd.read_sql("SELECT * FROM students", conn)
print(df.head())  # First 5 rows

##🔹 Data Summary
print(df.describe())  # Statistics
print(df.groupby('department')['marks'].mean())  # Avg marks per dept
print(df.groupby('gender')['marks'].mean())      # Avg marks by gender

##🔹 Filtering Records
print(df[df['marks'] > 80])  # St



















udents with marks > 80

##🔹 Exporting to CSV
df.to_csv("output.csv", index=False)

##📂 Project Structure
sqlite-student-db/
├── student_db.py      # Main application file
├── college.db         # SQLite database (auto-created)
├── output.csv         # Exported CSV file
└── README.md          # Documentation