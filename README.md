# Employee Attendance Tracker

## Introduction

The Employee Attendance Tracker is a Python console application that automates attendance evaluation for multiple employees over multiple working days. Using nested loops, the application processes attendance records, classifies attendance status based on check-in and check-out times, and generates both individual and overall attendance summaries.

This project demonstrates structured programming techniques and the use of nested iterations for processing grouped data.

---

## Features

* Processes attendance for multiple employees
* Supports multiple attendance records using nested loops
* Classifies attendance as Present, Overtime, Half Day, Short Day, or Absent
* Generates employee-wise attendance summaries
* Calculates overall attendance statistics
* Implements rule-based attendance evaluation
* Console-based interactive application

---

## Technology Stack

* **Language:** Python 3
* **Core Concepts:**

  * Nested Loops
  * Conditional Statements
  * Variables and Counters
  * User Input Handling
  * Logical Operators

---

## Project Structure

```text
employee-attendance-tracker/
├── attendance_tracker.py
└── README.md
```

---

## Attendance Rules

| Check-In                         | Check-Out | Status   |
| -------------------------------- | --------- | -------- |
| ≤ 08:00                          | 18:00     | Present  |
| ≤ 08:00                          | > 18:00   | Overtime |
| ≤ 08:00 & 13:00 or 13:00 & 18:00 | Half Day  |          |
| Late arrival or early departure  | Short Day |          |
| Invalid attendance record        | Absent    |          |

---

## How It Works

1. The application iterates through multiple employees.
2. For each employee, attendance records are processed over multiple days.
3. The attendance status is determined using predefined rules.
4. Employee-wise attendance counts are generated.
5. Overall attendance totals are calculated and displayed.

---

## Sample Output

```text
Employee 1

Day 1
Enter Morning Time: 8
Enter Evening Time: 18
Present

Day 2
Enter Morning Time: 8
Enter Evening Time: 19
Overtime

Employee Summary
Present: 1
Overtime: 1
Half Day: 0
Short Day: 0
Absent: 0

Overall Summary
Present: 2
Overtime: 1
Half Day: 1
Short Day: 0
Absent: 0
```

---

## Learning Outcomes

This project demonstrates:

* Nested loop implementation
* Rule-based decision making
* Attendance data processing
* Counter management
* Interactive console programming
* Summary report generation

---

## Future Enhancements

* Add employee names and unique IDs
* Read attendance records from CSV or Excel files
* Generate monthly attendance reports
* Store records in SQLite or MySQL
* Export attendance reports
* Develop a graphical user interface (GUI)
* Implement Object-Oriented Programming (OOP)

---

## License

This project is intended for educational purposes and Python programming practice.

---

## Author

**Sakshi Panchal**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Data Analytics
