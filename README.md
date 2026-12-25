Student Record Management System

A menu-driven student record management application developed in C using
a singly linked list, dynamic memory allocation, modular
programming, searching, sorting, and file handling.
Project Overview
The application allows users to manage student records through a menu.
Each record stores a student's roll number, name, and percentage.
Records are maintained in a singly linked list and can be saved to a
binary file named student.dat.
Features
- Add records: Create student nodes dynamically and assign the
  smallest available positive roll number.
- Delete records: Delete a student by roll number or name. If a
  name is duplicated, display matching records so the user can select
  the correct roll number.
- Display records: Show all student records in a readable table.
- Modify records: Find records by roll number, name, or percentage
  and update the student's name and percentage.
- Save and load: Save records to student.dat and load saved
  records automatically when the program starts.
- Sort records: Sort alphabetically by name or by percentage in
  descending order.
- Delete all records: Free every node and reset the list without
  automatically deleting student.dat.
- Reverse the list: Reverse the linked list by changing node
  pointers.
- Exit options: Save and exit, or exit without saving.
Technologies and Concepts
- Language: C
- Data structure: Singly linked list
- Compiler: GCC
- Memory management: malloc() and free()
- File handling: fopen(), fread(), fwrite(), and fclose()
- Concepts: Structures, pointers, modular programming, searching,
  and sorting
Student Record Structure
struct student
{
    int rollno;
    char name[50];
    float percentage;
    struct student *next;
};
The next pointer stores the address of the next node in the linked
list.
Project Structure
Student_Record_Management/
├── student.h
├── stud_main.c
├── stud_add.c
├── stud_del.c
├── stud_show.c
├── stud_mod.c
├── stud_save.c
├── stud_sort.c
├── stud_reverse.c
├── README.md
└── student.dat          # Created when records are saved
Keep the filenames in this structure consistent with the source files
in your repository. If sorting and reversing are implemented in other
modules, update the filenames and compile command accordingly.

Compilation
Open a terminal in the project directory and compile all source files:
gcc stud_main.c stud_add.c stud_del.c stud_show.c stud_mod.c stud_save.c stud_sort.c stud_reverse.c -o student
If compilation succeeds, GCC creates an executable named student.
Run the Application
On Linux:
./student
On Windows, if compiled with a Windows GCC toolchain:
student.exe
Main Menu
******** STUDENT RECORD MENU ********

a/A : Add new record
d/D : Delete a record
s/S : Show the list
m/M : Modify a record
v/V : Save records
e/E : Exit
t/T : Sort the list
l/L : Delete all the records
r/R : Reverse the list

Enter your choice:
The menu continues to appear until the user selects e/E.
Data Storage
Student records are stored in the binary file student.dat.
- When the application starts, it attempts to load records from
  student.dat.
- Select v/V to save the current records.
- Select e/E, then choose S/s to save and exit or E/e to exit
  without saving.
- Deleting all records from memory does not automatically remove or
  overwrite the saved file. The file changes only when a save
  operation is performed.
Input Validation and Memory Management
The program should enforce these assignment requirements:
- Student names must not be empty.
- Percentages must be between 0.00 and 100.00.
- Roll numbers must be positive and unique.
- Invalid menu choices and unavailable records must be handled
  appropriately.
- Allocate each new node dynamically and free nodes when deleted.
- Release all remaining allocated nodes before the program terminates.
Author
Project: Student Record Management System
Project: Mini Project -- II
Programming Language: C
