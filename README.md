# Student Record Management System (Mini Project – II)

A menu-driven C application that manages student records using a singly linked list, modular source files, dynamic memory allocation, searching, sorting, in-place list reversal, and persistent file storage in student.dat.

## Objective

Build a modular C program compiled into an executable named student that supports full CRUD operations, multi-field search, sorting, list reversal, input validation, and safe memory cleanup without leaks.

## Project Structure

| File / Module | Responsibility |
| --- | --- |
| student.h | struct student definition, constants, declarations, and function prototypes |
| stud_main.c | main(), menu loop, and overall program flow |
| stud_add.c | Dynamically allocate and insert a new student record (malloc()) |
| stud_del.c | Delete a student record by roll number or name (handling duplicates) |
| stud_show.c | Display all records in tabular format or report an empty list |
| stud_mod.c | Search and modify an existing record while keeping rollno unchanged |
| stud_save.c | Load from and save records to student.dat |

## Data Structure

```c
struct student {
    int rollno;
    char name[50];
    float percentage;
    struct student *next;
};
