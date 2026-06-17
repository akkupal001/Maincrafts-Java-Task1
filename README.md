# Employee Management System (Core Java)

This is a console-based, menu-driven application built as part of the Maincrafts Internship Task 1. It simulates basic CRUD (Create, Read, Update) operations to manage employee records dynamically within an organization.

## 🚀 Features Implemented
1. **Add Employee**: Dynamically registers a new employee with a unique ID, Name, and Department.
2. **View Employees**: Displays a complete list of all registered employee records.
3. **Search Employee**: Searches and retrieves detailed information of an employee using their unique ID.
4. **Update Department**: Modifies the department of an existing employee based on their ID.
5. **Exit**: Gracefully terminates the console application.

## 🛠️ Core Concepts Covered
- **Object-Oriented Programming (OOP)**: Designed a dedicated `Employee` class to represent real-world data models.
- **Java Collections Framework**: Utilized an `ArrayList` to handle dynamic data storage seamlessly without fixed-size constraints.
- **User Input Handling**: Implemented the `Scanner` class to read user choices and details dynamically from the terminal.
- **Control Flow**: Used a `while(true)` loop paired with a `switch-case` block to drive the continuous interactive menu.

## 📁 Project Structure
- `src/Employee.java` : Defines the data model, variables, and the constructor for initializing employee records.
- `src/EmployeeApp.java` : Contains the main driver method, interactive terminal menu, and business logic functions.
- `README.md` : Explains the overall project summary and technical workflow.