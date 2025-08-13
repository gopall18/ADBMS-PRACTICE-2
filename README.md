Database Schema Overview
The database consists of two related tables:

Departments – Stores department details with:

dept_id (Primary Key) – Unique identifier for each department.

dept_name – Name of the department (Unique, NOT NULL).

Courses – Stores course details with:

course_id (Primary Key) – Unique identifier for each course.

course_name – Name of the course (NOT NULL).

dept_id (Foreign Key) – References Departments.dept_id to associate each course with a department.

The Foreign Key constraint ensures that each course belongs to a valid department, maintaining referential integrity.

<img width="1536" height="1024" alt="e10cdee1-f8c6-432f-bc72-2a5e90060ce9" src="https://github.com/user-attachments/assets/b07debdf-6b63-4a2b-9e61-aed14fba838c" />
