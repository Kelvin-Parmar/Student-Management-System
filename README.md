# 🎓 Student Management System

A simple web app to add, view, search, edit and delete student records. Built with **Flask**, with no database needed: data is saved in a local JSON file.

## Features

- **Dashboard**: total students, number of classes, male/female count
- **Add / Edit / Delete** students
- **Search** by name, roll number or class
- **Validation** in the browser (Bootstrap) and on the server (Flask)
- **Unique roll numbers**: duplicates are rejected
- **Pages**: Home, Add Student, View Students, About, Contact (demo form, sends no email)

## Tech Stack

Python 3.8+, Flask, Jinja2, HTML, CSS, JavaScript, jQuery, Bootstrap 5

## Project Structure

```
Student-Management-System/
├── app.py              # Flask app and routes
├── data/students.json  # Student records (auto-created)
├── templates/          # base, index, add_student, view_students, about, contact
├── static/             # css/, js/, images/
└── README.md
```

##  How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Student-Management-System.git
cd Student-Management-System

# 2. Install Flask
pip install flask

# 3. Start the app
python app.py
```

Open **http://127.0.0.1:5001/** in your browser.

## 🔗 Routes

| URL | Purpose |
|-----|---------|
| `/` | Dashboard |
| `/add` | Add a student |
| `/edit/<id>` | Edit a student |
| `/delete/<id>` | Delete a student (POST) |
| `/students` | List and search students |
| `/about` | About the project |
| `/contact` | Contact form |

## 🗂️ Student Data Format

Each student is stored in `data/students.json` with: `id`, `name`, `rollNo`, `studentClass`, `gender`, `email`, `phone` (optional).


## 👤 Author

Made by 'Parmar Kelvin'. Feel free to fork and improve it!
