# Flask Todo App 🚀

**Fullstack Todo application** - Flask backend with SQLAlchemy, SASS styling, deployed on Render.

[![Deployed on Render](https://img.shields.io/badge/Deployed-Render-0468c4?style=flat&logo=render)](https://dashboard.render.com/web/srv-d5fkvv9r0fns73btceb0/deploys/dep-d5fl6b8gjchc73f8lv3g)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-2.3+-green.svg)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0+-orange.svg)](https://www.sqlalchemy.org/)

## ✨ **Live Demo**
https://flask-todo-app-0k46.onrender.com


## 🛠 **Tech Stack**
🔹 Backend: Flask + Flask-SQLAlchemy (SQLite)
🔹 Styling: SASS (SCSS) → CSS
🔹 Deployment: Render + Gunicorn
🔹 Database: SQLite (Production-ready)
🔹 Version Control: Git + GitHub


## ✨ **Features**
- ✅ **Create** new todo items
- ✅ **View** all todos with status
- ✅ **Mark Complete** / toggle status
- ✅ **Delete** todos
- ✅ **Responsive** SASS-powered UI
- ✅ **Persistent** data (SQLAlchemy)
- ✅ **Production Deployed** (Render)


## 🚀 **Quick Start (Local)**

1. **Clone the repo**
```bash
git clone https://github.com/vaishragh03/flask-todo-app-.git
cd flask-todo-app-
```
2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate  # Windows
```
3. **Install dependencies**
```bash
   pip install -r requirements.txt
```
4. **Run the app**
```bash
  python app.py
```
5. **Open browser**
```bash
  http://localhost:5000
```

🗄 Database Setup
✅ Auto-creates SQLite database (instance/todo.db)
✅ SQLAlchemy ORM models
✅ Flask-Migrate ready (if needed)


🔧 Project Structure
flask-todo-app-/
├── app.py                 # Main Flask app
├── requirements.txt       # Dependencies
├── instance/
│   └── todo.db           # SQLite DB
├── static/
│   └── styles.css        # Compiled SASS
├── templates/            # HTML Jinja2
└── testing.html          # Bonus page

🌐 API Endpoints
GET    /           → Home page
POST   /add-todo   → Create todo
POST   /complete   → Toggle complete
POST   /delete     → Delete todo


🚀 Production Deployment
✅ Render.com (Free hosting)
✅ Gunicorn WSGI server
✅ Auto-deploys from GitHub
✅ SQLite works out-of-box


👨‍💻 Author
Vaishragh
LinkedIn (https://www.linkedin.com/in/vaishnavi-raghavan-/)  

📄 License
MIT License - feel free to use and modify!

