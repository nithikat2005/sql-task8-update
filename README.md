TASK8:
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    marks INT
);

-- Inserting sample data
INSERT INTO students VALUES 
(1, 'Priya', 85),
(2, 'Arun', 45),
(3, 'Divya', 72),
(4, 'Kumar', 30);

-------------------------------------------------------------
-- 1️⃣ CREATE FUNCTION with parameters + conditional logic
--    This function returns the Grade based on marks
-------------------------------------------------------------

DELIMITER $$

CREATE FUNCTION getGrade(mark INT)
RETURNS VARCHAR(10)
DETERMINISTIC
BEGIN
    DECLARE grade VARCHAR(10);

    IF mark >= 90 THEN
        SET grade = 'A+';
    ELSEIF mark >= 75 THEN
        SET grade = 'A';
    ELSEIF mark >= 60 THEN
        SET grade = 'B';
    ELSEIF mark >= 40 THEN
        SET grade = 'C';
    ELSE
        SET grade = 'Fail';
    END IF;

    RETURN grade;
END $$

DELIMITER ;

-------------------------------------------------------------
-- 2️⃣ CREATE PROCEDURE with parameters + conditional logic
--    This procedure inserts new student records 
--    and checks if marks are valid
-------------------------------------------------------------

DELIMITER $$

CREATE PROCEDURE addStudent(
    IN p_id INT,
    IN p_name VARCHAR(50),
    IN p_marks INT
)
BEGIN
    -- Conditional logic
    IF p_marks < 0 OR p_marks > 100 THEN
        SELECT 'Invalid marks! Must be between 0 and 100' AS Message;
    ELSE
        INSERT INTO students(student_id, student_name, marks)
        VALUES (p_id, p_name, p_marks);

        SELECT 'Student added successfully!' AS Message;
    END IF;
END $$

DELIMITER ;

-------------------------------------------------------------
-- 3️⃣ Test the Function
-------------------------------------------------------------
SELECT student_name, marks, getGrade(marks) AS Grade
FROM students;

-------------------------------------------------------------
-- 4️⃣ Test the Procedure
-------------------------------------------------------------
CALL addStudent(5, 'Meena', 95);   -- valid insert
CALL addStudent(6, 'Karan', 150);  -- invalid marks..... give readme file

Here's a README file explaining your Task 2 SQL code for Data Insertion and Null Handling, including the function and procedure you created:

***

# README - Task 2: Data Insertion & Null Handling with SQL Functions and Procedures

## Overview
This task demonstrates how to create a SQL table, insert sample data, define a user-defined function to compute grades based on marks, and create a stored procedure to insert student data with validation.

## Table Creation
- Created a students table with columns:
  - student_id (INT, primary key)
  - student_name (VARCHAR(50))
  - marks (INT)

## Sample Data Insertion
- Inserted sample student records with varying marks to test grading:
  - Priya (85), Arun (45), Divya (72), Kumar (30)

## User-Defined Function: getGrade
- Takes an integer mark as input parameter.
- Returns a grade as a VARCHAR(10) based on the following logic:
  - 90 and above: 'A+'
  - 75 to 89: 'A'
  - 60 to 74: 'B'
  - 40 to 59: 'C'
  - Below 40: 'Fail'
- Used to dynamically compute grades when selecting records.

## Stored Procedure: addStudent
- Takes inputs: student ID, name, and marks.
- Checks if marks parameter is valid (between 0 and 100).
  - If invalid, returns a message indicating invalid marks.
  - If valid, inserts a new student record into students table.
  - Returns a success message after insertion.

## Testing the Function and Procedure
- Query to test the function: Select student name, marks, and grade computed by getGrade(marks).
- Procedure calls to test insertion:
  - CALL addStudent(5, 'Meena', 95); inserts a valid student.
  - CALL addStudent(6, 'Karan', 150); returns an invalid marks message.

## Notes
- Ensure delimiter changes (DELIMITER $$ ... DELIMITER ;) when creating functions/procedures in MySQL.
- The procedure handles simple validation and feedback for data integrity.
- The grading logic is easily customizable by modifying the function.

  OUTPUT:
  <img width="1900" height="1004" alt="Screenshot 2025-11-25 214841" src="https://github.com/user-attachments/assets/1d7428bb-e345-4386-b870-4aa61344d5bf" />


