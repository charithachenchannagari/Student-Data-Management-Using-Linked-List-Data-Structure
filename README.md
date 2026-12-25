# Student Record Management System

## Mini Project – II
**Programming Language:** C  
**Data Structure:** Singly Linked List

## 1. Project Description
The Student Record Management System is a menu-driven application developed using C programming. It uses a singly linked list to store and manage student records dynamically.

The application allows users to add, delete, display, modify, search, sort, and reverse student records. It also supports file handling to save student information permanently in a file named `student.dat`.

## 2. Features
- Add new student records.
- Automatically assign unique roll numbers.
- Delete records using roll number or student name.
- Display all student records.
- Modify student details.
- Search records by roll number, name, or percentage.
- Sort records alphabetically by name.
- Sort records by percentage in descending order.
- Save student records into `student.dat`.
- Load previously saved records automatically.
- Delete all student records.
- Reverse the singly linked list.
- Validate student names and percentages.
- Release dynamically allocated memory before exiting.

## 3. Technologies Used
- C Programming Language
- Singly Linked List
- Dynamic Memory Allocation (`malloc`, `free`)
- File Handling (`fopen`, `fread`, `fwrite`, `fclose`)
- Modular Programming
- GCC Compiler

## 4. Project File Structure

```text
Student_Record_Management/
│
├── student.h
├── stud_main.c
├── stud_add.c
├── stud_del.c
├── stud_show.c
├── stud_mod.c
├── stud_save.c
├── stud_sort.c
├── stud_reverse.c
├── student.dat
└── README.md
```

## 5. Compilation

Compile all source files using GCC:

```bash
gcc stud_main.c stud_add.c stud_del.c stud_show.c stud_mod.c stud_save.c stud_sort.c stud_reverse.c -o student
```

## 6. Execution

Run the executable using:

```bash
./student
```

The executable name is `student`.

## 7. Main Menu

```text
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
```

## 8. File Handling

Student records are stored in a binary file named `student.dat`.

- When the application starts, previously saved records are loaded automatically.
- The user can save the current records using the Save option.
- The application supports Save and Exit or Exit Without Saving.

## 9. Memory Management

- Each student record is created dynamically using `malloc()`.
- Deleted nodes are released using `free()`.
- All remaining nodes are freed before program termination.
- The linked list is maintained using pointers.

## 10. Expected Outcome

The application provides an efficient way to manage student information using a singly linked list. It demonstrates practical applications of pointers, structures, dynamic memory allocation, file handling, searching, sorting, and modular programming.

## 11. Author

**Project:** Student Record Management System  
**Mini Project:** II  
**Language:** C
