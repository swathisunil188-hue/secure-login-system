# Secure Login System

## Project Description
The Secure Login System is a web application developed using Python Flask. It allows users to register with a username, email, and password, securely stores user credentials using password hashing, and provides authenticated login with session management.

## Features
- User Registration
- User Login
- Password Hashing using Flask-Bcrypt
- Session Management using Flask-Login
- Protected Dashboard
- User Logout
- SQLite Database Integration

## Technologies Used
- Python
- Flask
- Flask-Bcrypt
- Flask-Login
- Flask-WTF
- SQLite
- HTML
- CSS

## Project Structure
```
secure-login-system/
│
├── app.py
├── forms.py
├── users.db
├── requirements.txt
├── README.md
├── templates/
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
└── static/
    └── style.css
```

## Installation

1. Clone the repository.
2. Create a virtual environment.
3. Install dependencies.

```
pip install -r requirements.txt
```

4. Run the application.

```
python app.py
```

5. Open your browser and visit:

```
http://127.0.0.1:5000
```

## How to Use

1. Register a new account.
2. Log in using your registered email and password.
3. Access the protected dashboard.
4. Log out when finished.

## Future Improvements

- Forgot Password Feature
- Email Verification
- Profile Management
- Password Reset
- Responsive UI Design

## Author

**Swathi Sunil**

Internship Project – Secure Login System