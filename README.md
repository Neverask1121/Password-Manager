# Password Manager

A secure, minimal, and beginner-friendly **Password Manager** built to understand how real-world applications handle sensitive data, authentication logic, and database operations.

This project focuses on **security fundamentals**, **clean backend logic**, and a **simple but functional UI** — no unnecessary fluff.

---

## Why this project?

Password managers are a real problem-space product. Building one forces you to think about:

* How passwords are stored (never plaintext)
* Input validation and security risks
* Backend–database interaction
* Practical full-stack flow

This project was built to move beyond tutorials and into **real application thinking**.

---

## Features

* Secure storage of user passwords
* Password hashing (no plaintext storage)
* Add, view, and manage stored credentials
* Database-backed persistence
* Clean and simple UI
* Server-side validation

---

## Tech Stack

**Backend**

* Python
* Flask

**Database**

* SQLite (sqlite3)

**Frontend**

* HTML
* CSS
* JavaScript
* Jinja Templates

**Version Control / Deployment**

* Git & GitHub

---

## Project Structure

```
password-manager/
│
├── app.py
├── database.db
├── templates/
│   ├── index.html
│   └── layout.html
├── static/
│   ├── styles.css
│   └── script.js
└── README.md
```

---

## How it works (High-level)

1. User submits credentials through the frontend
2. Backend validates the input
3. Passwords are hashed before storage
4. Data is stored securely in the SQLite database
5. Stored credentials can be retrieved and displayed safely

---

## Security Notes

* Passwords are **never stored in plaintext**
* Hashing is handled server-side
* Basic validation is enforced to avoid bad input

This is a learning project — not production-ready — but follows **correct security principles**.

---

## Setup Instructions

Clone the repository:

```bash
git clone https://github.com/your-username/password-manager.git
cd password-manager
```

Install dependencies:

```bash
pip install flask
```

Run the app:

```bash
python app.py
```

Open your browser and go to:

```
http://127.0.0.1:5000
```

---

## What I Learned

* Flask routing and request handling
* Working with SQLite databases
* Password hashing and security basics
* Jinja templating
* Structuring a real project

---

## Future Improvements

* User authentication system
* Encryption instead of only hashing
* Password strength meter
* Search and filter stored credentials
* Deployment with environment variables

---

## Disclaimer

This project is built for **learning and demonstration purposes only**.
Do **not** use it as a production password manager.

---

## Author

**Adi**
Student | Aspiring Software Engineer
Focused on backend, security fundamentals, and real-world problem solving

---

If you’re reviewing this project, feedback is welcome. I’m here to improve, not pretend I’m done.
