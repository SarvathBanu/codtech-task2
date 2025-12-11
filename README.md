

# CODTECH INTERNSHIP – TASK 2

## 📌 Task Overview  
In this task, I performed basic SQL operations including  
creating a database, creating a table, inserting sample records,  
and executing SELECT, UPDATE, and DELETE queries.

---

## 📂 Files Included  
- **task2.txt** – Contains the SQL code and explanation  
- **output.txt** – Output confirmation  

---

## 🧪 Sample SQL Used  

```sql
CREATE DATABASE task2_db;
USE task2_db;

CREATE TABLE students (
  id INT,
  name VARCHAR(50),
  marks INT
);

INSERT INTO students VALUES (1, 'Asha', 90);
SELECT * FROM students;

