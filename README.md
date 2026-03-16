# Student Record Management System

A robust console-based application built with C++ and MySQL to manage student records efficiently. This project demonstrates backend development skills, database integration, and software engineering best practices.

## Features
* **CRUD Operations:** Create, Read, and Delete student records through a clean Command Line Interface (CLI).
* **Database Persistence:** Integrated with a local MySQL relational database to ensure reliable data storage and querying.
* **Secure Configuration:** Implemented external configuration files to manage database credentials safely without hardcoding sensitive data.
* **Object-Oriented Design:** Utilizes OOP principles (Encapsulation, Abstraction) to separate database logic from the user interface, resulting in modular and maintainable code. 

## Tech Stack
* **Language:** C++ (Compiled via MSVC / x64 Native Tools)
* **Database:** MySQL Server 8.0
* **API:** MySQL C API

## Setup Instructions
1. Clone the repository.
2. Create a local MySQL database named `StudentRecordDB` and a `students` table.
3. Create a `db_config.txt` file in the root directory and place your MySQL root password on the first line.
4. Compile the application using the MSVC compiler (`cl.exe`) linking the `libmysql.lib` library.
5. Ensure `libmysql.dll` is in the same directory as the compiled executable before running.