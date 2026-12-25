1. Project Description
The Student Record Management System is a menu-driven C application that
stores and manages student records using a singly linked list.

Each student record contains a roll number, name, percentage, and a
pointer to the next node. The application uses dynamic memory allocation
to create records and file handling to save records in student.dat so
that they can be loaded when the application starts again.
2. Project Objectives
- Implement a singly linked list using structures and pointers.
- Allocate memory dynamically for each new student record.
- Perform insertion, deletion, modification, display, and searching
  operations.
- Sort student records by name or percentage.
- Reverse the linked list by changing its pointers.
- Save and load student records using file handling.
- Release all dynamically allocated memory before the program
  terminates.
- Organize the application into separate source modules.
3. Features
  Menu option                         Functionality
  a/A                               Add a new student record. Assign
the smallest available positive
roll number.

  d/D                               Delete a record by roll number or
name.

  s/S                               Display all student records in
tabular form.

  m/M                               Modify a record by roll number,
name, or percentage.

  v/V                               Save all records to student.dat.

  e/E                               Save and exit, or exit without
saving.

  t/T                               Sort records by name or percentage.

  l/L                               Delete all records and free their
memory.
r/R                               Reverse the singly linked list.
Additional behaviour
- If multiple students have the same name, the matching records and
  roll numbers are displayed so the user can select the correct
  record.
- Percentage sorting is in descending order (highest percentage
  first).
- Name sorting is alphabetical.
- At startup, the application loads records from student.dat if the
  file exists.
- Deleting all records from memory does not automatically delete or
  update student.dat. The file changes only when a save operation is
  performed.
4. Student Record Structure
The assignment specifies the following structure:
struct student
{
    int rollno;
    char name[50];
    float percentage;
    struct student *next;
};
- rollno -- identifies the student.
- name -- stores the student's name.
- percentage -- stores the student's percentage.
- next -- points to the next node in the linked list.
5. Source Files and Modules
The assignment recommends the following modules:
  File                                Responsibility
  student.h                         Structure definition, declarations,
and function prototypes

  stud_main.c                       Main function, menu, and overall
program flow

  stud_add.c                        Add a student record

  stud_del.c                        Delete a student record

  stud_show.c                       Display the complete student list

  stud_mod.c                        Modify an existing student record
stud_save.c                       Save and load records and handle
save-related operations
Sorting, deleting all records, and reversing the list must also be
implemented. These operations may be placed in the modules above or in
separate source files.
6. Input Validation
The application must validate the following:
- Student name must not be empty.
- Percentage must be between 0.00 and 100.00.
- Roll numbers must be positive and unique.
- Invalid menu choices must be handled without unexpectedly
  terminating the program.
- Attempts to delete or modify records that do not exist must be
  handled appropriately.
7. File Handling
Student records are stored in a file named student.dat.
- Application startup: Load saved records if student.dat exists.
  Otherwise, start with an empty list.
- Save option (v/V): Save the complete current list to
  student.dat.
- Save and Exit (e/E, then s/S): Save the records, free
  allocated nodes, and terminate.
- Exit Without Saving (e/E, then e/E): Do not save current
  changes; free allocated nodes and terminate.
8. Memory Management
- Use malloc() to allocate memory for each new node.
- Use free() whenever a node is deleted.
- When deleting all records, free every node and set the head pointer
  to NULL.
- Free all remaining nodes before the application terminates.
- Avoid memory leaks and invalid pointer access.
9. Compilation
Compile the source files using GCC from the project directory.

If you use the six recommended .c modules listed above:
gcc stud_main.c stud_add.c stud_del.c stud_show.c stud_mod.c stud_save.c -o student
If you implement sorting, reversing, or other operations in additional
.c files, include those files in the compilation command as well.
10. Execution
On Linux:
./student
On Windows with a GCC toolchain:
student.exe
The generated executable must be named student.
11. Expected Deliverables
- C source files containing the project modules.
- student.h containing the structure definition and declarations.
- Executable named student.
- student.dat after records have been saved.
- This README.md file explaining the project, compilation, and
  execution.
12. Evaluation Requirements
The project should correctly demonstrate:
- Creation and linking of nodes.
- Deletion without damaging the linked list.
- Handling of duplicate student names.
- Modification of the intended student record.
- Saving and loading records from student.dat.
- Sorting by name and percentage.
- Deleting all nodes and freeing memory.
- Reversing the linked list using pointer changes.
- Correct memory allocation and deallocation.
- Handling of an empty list and records that cannot be found.
