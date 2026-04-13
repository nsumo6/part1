# 🔐 Java Login & Registration System

A simple console-based Java application that allows users to **register** and **log in** with validation for username, password, and South African cellphone number format.

---

## 📌 Features

- ✅ User registration with validation:
  - Username must contain `_` and be **≤ 5 characters**
  - Password must:
    - Be at least 8 characters long
    - Include a capital letter
    - Include a number
    - Include a special character
  - Cellphone number must follow South African format: `+27XXXXXXXXX`

- ✅ Login system:
  - Verifies username and password
  - Displays personalized welcome message

---

## 🛠️ Technologies Used

- Java  
- Console (CLI)  
- Regex (for input validation)

---

## 📂 Project Structure
com.mycompany.part1
│
├── Login.java # Handles validation and login logic
└── Part1.java # Main class (user interaction)

---

## 🚀 How to Run the Project

### 1. Compile the program
```bash
## Run the project
- java com.mycompany.part1.Part1

