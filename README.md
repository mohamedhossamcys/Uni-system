# UniversitySystem

A desktop database management application built with **C# Windows Forms (.NET Framework)** and **Microsoft SQL Server**. **UniversitySystem** provides a clean, multi-form graphical interface to manage core academic entities—**Departments, Professors, Courses, Students, and Course Enrollments**—backed by a normalized relational database and stored procedures.

---

## Features

- **User Authentication:** Secure login screen validating credentials against a SQL Server `USERS` table (default test account: `admin` / `1234`).
- **Multi-Form Navigation:** Intuitive dashboard (`MainForm`) with sequential `Back` and `Next` navigation across all five management modules.
- **Full CRUD Operations:** Create, Read, Update, and Delete records across every entity using parameterized **SQL Server Stored Procedures** (`ADO.NET`).
- **Interactive Data Grids:** Live `DataGridView` tables that auto-populate input fields upon row selection for quick editing or deletion.
- **Relational Integrity & Lookups:** Dynamic `ComboBox` controls bound to foreign-key tables (e.g., assigning professors to departments, courses to professors, and students to courses) with safe foreign-key constraint handling.

---

## Tech Stack

- **Language & Framework:** C#, .NET Framework (Windows Forms)
- **Database:** Microsoft SQL Server 2014+ (`UniversityDB`)
- **Data Access:** ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`, `DataTable`)

---

## Database Schema (`UniversityDB`)

The database consists of five core relational tables plus a `USERS` table for authentication:

| Table | Primary Key | Foreign Keys | Description |
| :--- | :--- | :--- | :--- |
| **`DEPARTMENT`** | `Dept_ID` | — | Academic departments, buildings, and budgets |
| **`PROFESSOR`** | `Prof_ID` | `Dept_ID` → `DEPARTMENT` | Faculty members, specialties, and salaries |
| **`COURSE`** | `Course_ID` | `Prof_ID` → `PROFESSOR` | University courses, academic levels, and credit hours |
| **`STUDENT`** | `Student_ID` | — | Student profiles, contact info, and GPA |
| **`ENROLLS_IN`** | `(Student_ID, Course_ID, Semester)` | `Student_ID` → `STUDENT`<br>`Course_ID` → `COURSE` | Many-to-many student course registrations and grades |
| **`USERS`** | `Username` | — | Application login credentials |

---

## Application Screens

1. **Login Screen (`Login`):** Authenticates system administrators before granting access.
2. **Main Menu (`MainForm`):** Central hub providing direct access to all management modules and logout functionality.
3. **Departments (`DepartmentForm`):** Add, update, view, and delete university departments.
4. **Professors (`ProfessorForm`):** Manage faculty records and link each professor to an existing department.
5. **Courses (`CourseForm`):** Manage course catalogs and assign instructors.
6. **Students (`StudentForm`):** Maintain student records and GPAs.
7. **Enrollments (`EnrollmentForm`):** Register students in courses per semester and update student grades.

---

## Getting Started

### 1. Database Setup
1. Open **SQL Server Management Studio (SSMS)**.
2. Run the included SQL script (`UniversityDB.sql`) to create the `UniversityDB` database, tables, stored procedures, and default `admin` user.

### 2. Run the Application
1. Open the solution (`.sln`) in **Visual Studio**.
2. Verify the connection string in the forms matches your local SQL Server instance: `Data Source=.;Initial Catalog=UniversityDB;Integrated Security=True`
3. Build and run the project (`F5`), then log in using:
   - **Username:** `admin`
   - **Password:** `1234`

---

## Author

- LinkedIn: **[Mohamed Hossam](https://www.linkedin.com/in/mohamed-hossam-3b0654415)**
  
