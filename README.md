# 🗳️ Online Polling System

An interactive online polling system that allows users to create, vote on, and manage polls efficiently. Built with Django's Class-Based Views (CBVs) for a structured and maintainable backend.

<p align="center">
  <img src="https://img.shields.io/badge/Django-4.x-green?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/HTML%2FCSS-orange?style=for-the-badge" />
</p>

---

## 📖 Overview

**Online Polling System** is a Django web application that lets users create polls with multiple choices, vote securely, share poll links, and view results. Poll creators can set expiration timers and manage their polls.

## 🚀 Features

- **User Authentication** — sign up, log in, manage polls securely
- **Poll Creation** — create polls with multiple choices and allowed selections
- **Voting System** — vote on polls with valid participation checks
- **Poll Sharing** — share poll links for external voting
- **Poll Management** — close polls manually or set expiration timers
- **User Poll History** — view past polls and participation

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Django, CBVs |
| Database | SQLite (default, configurable) |
| Frontend | HTML, CSS, JavaScript |
| Auth | Django built-in user model |

## 🔧 Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/alirezz2030/Online-Polling-System.git
cd Online-Polling-System

# 2. Create a Virtual Environment
python -m venv venv
#   macOS/Linux: source venv/bin/activate
#   Windows:     venv\Scripts\activate

# 3. Install Dependencies
pip install -r requirements.txt

# 4. Apply Migrations
python manage.py migrate

# 5. Create a Superuser (Optional for Admin Access)
python manage.py createsuperuser

# 6. Run the Development Server
python manage.py runserver

# 7. Access the App: http://127.0.0.1:8000/
```

## 🤝 Contributing

I'm not a frontend developer, so the UI is minimal — the focus is on backend functionality. Feel free to improve the design! Contributions are welcome.

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature"
git push origin feature/your-feature
```

## 📜 License

This project is licensed under the MIT License.

---

## 👤 Author

**Alireza (alirezz2030)**  
Python & Django Developer | Data Analysis  
GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [www.linkedin.com/in/narimannamjo](https://www.www.linkedin.com/in/narimannamjo)

## 🔗 Share

[![Share on LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/shareArticle?mini=true&url=https://github.com/alirezz2030/Online-Polling-System&title=Online%20Polling%20System&summary=A%20Django-based%20polling%20system%20for%20creating%2C%20voting%20on%2C%20and%20managing%20polls.&source=https://github.com/alirezz2030)

