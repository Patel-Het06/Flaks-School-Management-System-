# 🎓 Student Management System

A simple and user-friendly **Student Management System** built using Python, Flask, Flask-SQLAlchemy, Flask-WTF, SQLite, and Bootstrap.

This application allows users to manage student records efficiently by adding new students, viewing all registered students, and deleting student information.

## 🚀 Features

- **View All Students:** Display all registered students in a structured table.
- **Add Students:** Register new students with their name, age, standard, grade, and city.
- **Delete Students:** Remove student records from the database.
- **Grade Selection:** Choose grades from A, B, C, D, and F using a dropdown menu.
- **Form Validation:** Validate required fields and restrict student age between 5 and 25.
- **Database Integration:** Store student information using SQLite and Flask-SQLAlchemy.
- **Responsive UI:** Use Bootstrap to create a clean and user-friendly interface.
- **CSRF Protection:** Secure forms using Flask-WTF.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Flask-SQLAlchemy | Database ORM |
| SQLite | Database |
| Flask-WTF | Form handling and CSRF protection |
| WTForms | Form fields and validation |
| HTML5 | Webpage structure |
| Bootstrap 4 | UI styling |
| Jinja2 | Dynamic HTML templates |

## 📂 Project Structure

```text
Student-Management-System/
│
├── app.py
├── students.sqlite
│
├── templates/
│   ├── base.html
│   ├── index.html
│   └── add.html
│
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Student-Management-System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### 5. Install Required Dependencies

```bash
pip install Flask Flask-SQLAlchemy Flask-WTF WTForms
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

The SQLite database will be created automatically when the application starts for the first time.

## 🗄️ Database Structure

The application uses a SQLite database named `students.sqlite`.

### Students Table

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| name | Text | Student's full name |
| age | Integer | Student's age |
| std | Integer | Student's standard |
| grade | Text | Student's academic grade |
| city | Text | Student's city |

## 📸 Application Workflow

1. Open the home page to view all registered students.
2. Click **Add Student** to open the registration form.
3. Enter student details.
4. Select an academic grade.
5. Submit the form to save the student record.
6. View the newly added student on the home page.
7. Click **Delete Student** to remove a record.

## 📋 Form Validation

The application includes the following validations:

- Student name is required.
- Age is required.
- Age must be between 5 and 25.
- Standard is required.
- City is required.
- Grade is selected from predefined options.

## 🎯 Learning Objectives

This project helped me understand and practice:

- Building web applications using Flask.
- Implementing CRUD operations.
- Creating database models using SQLAlchemy.
- Connecting Flask applications with SQLite.
- Handling forms using Flask-WTF and WTForms.
- Implementing server-side form validation.
- Using Jinja2 template inheritance.
- Displaying dynamic database records.
- Applying Bootstrap for frontend styling.

## 🔮 Future Improvements

- Update and edit student records.
- Search students by name.
- Filter students by standard and grade.
- Add pagination.
- Add user authentication and authorization.
- Add student profile pages.
- Export student records to CSV or PDF.

## 👨‍💻 Author

**Het Patel**

Aspiring Software Developer | Python | Flask | React

---

⭐ If you find this project useful, consider giving the repository a star!
