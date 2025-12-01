# 📘 Student Registration System (Java)

A console-based Student Registration & Management System built in Java, featuring exception handling, input validation, grading logic, and a menu-driven interface.
The system allows users to add students, search for a student by roll number, view all students, and calculate grades automatically.

🔥 Features
✅ Add Student

Takes roll number, name, email, course, and marks

Validates all inputs (empty, invalid email, out-of-range marks, duplicate roll numbers)

Automatically calculates grade

Shows a loading effect while adding

🔍 Search Student

Search student by roll number

Throws a custom exception StudentNotFoundException if not found

📄 Display All Students

Prints details of every student in the system

Clean formatted output with separators

🎓 Auto Grade Calculation

Marks → Grade mapping:

Marks	Grade
≥ 90	A+
≥ 80	A
≥ 70	B
≥ 60	C
≥ 50	D
< 50	F
🧩 Code Structure
StudentRegistrationSystem.java
├── StudentNotFoundException  (Custom exception)
├── RecordActions             (Interface)
├── StudentRecord             (Model class)
├── StudentManager            (Business logic)
└── main()                    (Menu-driven UI)

▶️ How to Run

Compile

javac StudentRegistrationSystem.java


Run

java StudentRegistrationSystem

🖥️ Menu Options
1. Add Student
2. Display Student by Roll No
3. Display All Students
4. Exit

✨ Highlights

Uses LinkedHashMap to store records in insertion order

Demonstrates OOP concepts (interfaces, exceptions, encapsulation)

Robust input validation

Clear & formatted console output

Easy to extend (update/delete features can be added)
