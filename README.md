# First Flask Application

This is a simple Flask application built using pipenv for environment and dependency management.

## 📌 Project Objective

The goal of this project is to:

- Set up a Flask project using pipenv
- Install dependencies inside a virtual environment
- Create a basic Flask application
- Define simple routes
- Run a Flask server locally

---

## 🚀 Features

The application includes the following routes:

| Route      | Description |
|------------|------------|
| `/`        | Returns **Welcome to Flask** |
| `/about`   | Returns **This is my first Flask app** |
| `/contact` | Returns **Contact page** |

All responses return plain text in the browser.

---

## 🛠️ Technologies Used

- Python 3
- Flask
- pipenv (virtual environment & dependency management)

---

## 📂 Project Structure


flaskassignment/
│
├── app.py
├── Pipfile
├── Pipfile.lock
└── README.md


---

## ⚙️ Installation & Setup

### 1️⃣ Clone or navigate to the project folder


cd flaskassignment


### 2️⃣ Install dependencies using pipenv


pipenv install flask


### 3️⃣ Activate the virtual environment


pipenv shell


### 4️⃣ Run the application


python app.py


---

## 🌐 Running the App

After starting the server, open your browser and visit:

- http://127.0.0.1:5000/
- http://127.0.0.1:5000/about
- http://127.0.0.1:5000/contact

---

## ✅ Expected Output

- `/` → Welcome to Flask  
- `/about` → This is my first Flask app  
- `/contact` → Contact page  

---

## 🎉 Author

Joseph Ndemo  
Flask Assignment Project