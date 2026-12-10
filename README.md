# Hostel Visitor Management System

## About the Project

The Hostel Visitor Management System is a console-based application developed using the C programming language.

It helps hostel gate staff maintain records of visitors entering and leaving the hostel. The system allows the staff to verify students, record visitor details, and maintain entry and exit records.

The main purpose of this project is to make visitor management easier, faster, and more organized.

## Features

- Student verification using student records.
- Visitor name and details entry.
- Records visitor entry date and time.
- Maintains visitor entry and exit records.
- Prevents unauthorized visits by checking student availability.
- Stores visitor records in text files.
- Displays visitor information when required.

## Technologies Used

- **Programming Language:** C
- **File Handling:** Text Files
- **Libraries:** 
  - stdio.h
  - stdlib.h
  - string.h
  - time.h

## Data Structures Used

- **Structures:** To store student and visitor information.
- **File Handling:** To permanently store student and visitor records.

## Project Files

| File Name | Purpose |
|---|---|
| main.c | Main source code |
| student.txt | Stores registered student names |
| entries.txt | Stores visitor entry and exit records |
| README.md | Project documentation |

## How It Works

1. The hostel gate staff operates the system.
2. The staff enters the student's name.
3. The system checks whether the student is registered.
4. If the student is found, visitor details are entered.
5. The system records the visitor's entry.
6. When the visitor leaves, the exit record is updated or stored.
7. All records are maintained using file handling.

## Applications

- College hostels
- University campuses
- Private hostels
- Student accommodation facilities

## Future Improvements

- Add a graphical user interface.
- Add student ID verification.
- Generate daily visitor reports.
- Add password-based staff login.
- Add search functionality for previous visitor records.

## Author

Developed as a college project using C programming.
