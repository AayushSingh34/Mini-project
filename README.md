Student Management System
A simple, command-line interface (CLI) based Student Management System implemented in Python using Object-Oriented Programming (OOP) principles. This system allows users to manage student records efficiently by performing CRUD (Create, Read, Update, Delete) operations alongside specialized metrics like finding the class topper.

🚀 Features
Add Multiple Students: Input and store records for multiple students in one session.

View All Students: View a complete formatted list of all registered students.

Search Student: Find specific student details instantly using their unique Student ID.

Update Marks: Modify a student's marks by locating their record via ID.

Delete Student: Remove a student completely from the database using their ID.

Display Topper: Automatically calculate and display the details of the student with the highest marks.

🛠️ Concepts Used
Object-Oriented Programming (OOP): Utilizes classes (Student and StudentManagementSystem) to encapsulate data and behaviors.

Data Structures: Uses a Python list (self.store) to dynamically hold and manipulate custom student objects.

Control Flow: Employs while loops, for-each loops, and conditional statements (if-elif-else) to construct a continuous user menu.

📋 Prerequisites
To run this project, you only need to have Python installed on your machine:

Python 3.x or higher

💻 How to Run the Application
Clone or Download the Project:
Save the Python code into a file named main.py or sms.py.

Open Terminal / Command Prompt:
Navigate to the directory where your file is saved:

Bash
cd path/to/your/directory
Execute the Script:
Run the program using the following command:

Bash
python main.py
🎮 How to Use (Menu Options)
Once launched, an interactive menu will guide you through the process:

Plaintext
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Students
2. View Students
3. Search Student
4. Update Marks
5. Delete Student
6. Display Topper
7. Exit
Enter Your Choice : 
Simply input the corresponding number (1-7) to trigger your desired functionality.

🗂️ Code Structure Breakdown
class Student: Defines the blueprints of individual student objects containing properties like student_id, name, age, and marks, as well as a helper method display() to print student profiles.

class StudentManagementSystem: Contains the core logic and backend array storage for adding, searching, modifying, filtering, and removing students.

Main Program Loop: A continuous runtime loop processing user menu inputs until the exit option (7) is triggered.
