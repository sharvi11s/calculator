# MyCalc — Online Calculator

MyCalc is a web-based calculator application built to provide both everyday arithmetic operations and advanced engineering calculations through a simple, responsive interface.

The project combines frontend development with PHP and MySQL to provide user authentication and persistent calculation history.

## ✨ Features

### 🧮 Simple Calculator
- Basic arithmetic operations: Addition, Subtraction, Multiplication and Division.
- Parentheses and decimal calculations.
- **AC (All Clear):** Clears the entire expression.
- **DEL (Delete):** Removes the last entered character.
- Keyboard support for entering and evaluating expressions.

### 📐 Engineering Calculator
- Advanced scientific and engineering calculations.
- ES-991-style calculator interface.
- Degree (DEG) and Radian (RAD) angle modes.
- Shift functionality.
- Expression evaluation using a custom calculator parser.

### 👤 User Authentication
- User registration and login.
- Email and password-based authentication.
- Individual user accounts.
- Persistent user data using MySQL.

### 📜 Calculation History
- Saves users' calculation history.
- Stores calculations in a MySQL database.
- Allows users to access their previous calculations after logging in again.

### 📱 Responsive Interface
- Designed to work across desktop and mobile screens.
- Separate interfaces for simple and engineering calculations.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Calculator logic and interactions |
| PHP | Backend development and authentication |
| MySQL | User accounts and calculation history |
| XAMPP | Local development environment |

## 📂 Project Structure

```text
MyCalc/
│
├── css/
│
├── html/
│   ├── index.html
│   ├── calculators.html
│   ├── manual.html
│   ├── login.html
│   └── register.html
│
├── simpleCalc/
│   ├── simple.html
│   ├── simple.css
│   └── simple.js
│
├── enggCalc/
│   ├── Engineering calculator files
│
├── php/
│   ├── config.php
│   ├── register.php
│   ├── login.php
│   ├── logout.php
│   └── history.php
│
└── database/
    └── mycalc.sql
```

*The structure above is representative; adjust filenames to match the current repository.*

## 🚀 Getting Started

### Prerequisites

- XAMPP
- PHP
- MySQL
- Web browser
- VS Code (recommended)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/sharvi11s/calculator.git
   ```

2. Move the project into your XAMPP `htdocs` directory.

3. Start Apache and MySQL from the XAMPP Control Panel.

4. Open phpMyAdmin:

   ```text
   http://localhost/phpmyadmin
   ```

5. Create the required database and import the provided SQL file, if included in the repository.

6. Configure the database credentials in the PHP configuration file.

7. Open the application in your browser using the appropriate project entry point.

## 🧪 Testing

The application has been tested for:

- Basic arithmetic calculations.
- Engineering calculator operations.
- Degree and Radian modes.
- Keyboard-based expression evaluation.
- User registration and login.
- Calculation history storage.
- Mobile responsiveness.
- Database connectivity.

## 🌐 Live Demo

Try MyCalc here:

[MyCalc — Live Website](https://my-calc.nfy.fyi/)

## 🎯 What I Learned

Building MyCalc helped me explore:

- Developing interactive web applications using HTML, CSS and JavaScript.
- Implementing calculator logic and expression parsing.
- Working with PHP for backend functionality.
- Connecting a web application to a MySQL database.
- Implementing user authentication.
- Storing and retrieving user-specific calculation history.
- Testing and deploying a web application.

---

**MyCalc — Calculate Smarter.** 

Built with HTML, CSS, JavaScript, PHP and MySQL.
