# Student_Database_Management_System

## Overview

A relational database project built using **PostgreSQL and Bash scripting** to manage student information, academic majors, and course enrolments.

The project focuses on designing a structured relational database, establishing relationships between tables, automating data insertion through shell scripts, and retrieving meaningful information using SQL queries.

## Features

- **Relational Database Design:** Created four interconnected tables (`students`, `majors`, `courses`, and `majors_courses`) to organise student and academic information.
- **Database Relationships:** Implemented primary keys, foreign keys, and composite primary keys to maintain referential integrity and establish relationships between students, majors, and courses.
- **Data Insertion:** Populated database tables with student, major, and course records using SQL INSERT statements.
- **Bash Automation:** Developed a Bash script (`insert_data.sh`) to automate CSV data processing and database insertion using PostgreSQL commands.
- **Data Validation:** Incorporated conditional checks to handle existing records, missing values, and database insertion results.
- **SQL Data Analysis:** Developed queries using filtering, sorting, pattern matching, aggregate functions, grouping, and multiple table joins to retrieve relevant academic information.
- **Database Backup:** Explored PostgreSQL database backup using `pg_dump`.

## Database Structure

The project consists of four relational tables:

| Table | Description |
|---|---|
| `students` | Stores student IDs, names, major assignments, and GPA. |
| `majors` | Contains available academic majors. |
| `courses` | Stores available course information. |
| `majors_courses` | Establishes relationships between majors and their associated courses. |

## SQL Querying and Analysis

The `student_info.sh` script executes SQL queries to retrieve and analyse information, including:

- Identifying students with a 4.0 GPA.
- Filtering students based on GPA and surname conditions.
- Identifying students who have not declared a major.
- Calculating average GPA across the student population.
- Grouping students by major and calculating student counts and average GPAs.
- Identifying majors with no enrolled students or students matching specific criteria.
- Retrieving courses based on major and student enrolment relationships.
- Identifying courses with only one enrolled student.

## Technologies Used

- **PostgreSQL** – Relational database management and SQL querying.
- **SQL** – Database creation, table relationships, data manipulation, and analysis.
- **Bash Scripting** – Automating database operations and CSV data processing.
- **Linux Terminal** – Executing shell commands, managing scripts, and interacting with PostgreSQL.

## Key Learning Outcomes

This project provided practical experience in relational database design, SQL query development, data integrity, Bash scripting, and database automation. It also strengthened my understanding of how structured data can be organised, maintained, and retrieved efficiently using PostgreSQL.
