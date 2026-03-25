# 🏦 Online Banking System (Spring Boot REST API)

## 📌 Project Overview

This project is a simple **Online Banking System** built using **Spring Boot**.
It provides REST APIs to perform basic banking operations like creating an account, viewing accounts, depositing money, and withdrawing money.

---

## 🚀 Features

* Create a new bank account
* View all accounts
* Deposit money
* Withdraw money
* RESTful API design

---

## 🛠️ Tech Stack

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL / H2 Database
* Postman (for API testing)

---

## 📂 Project Structure

```
BankApp
 ┣ src/main/java/com/bank
 ┃ ┣ controller
 ┃ ┣ entity
 ┃ ┣ repository
 ┃ ┗ service
 ┣ src/main/resources
 ┃ ┗ application.properties
 ┗ pom.xml
```

---

## ⚙️ API Endpoints

### 🔹 Create Account

```
POST /bank/create
```

Request Body:

```json
{
  "name": "Riya",
  "balance": 1000
}
```

---

### 🔹 Get All Accounts

```
GET /bank/all
```

---

### 🔹 Deposit Money

```
PUT /bank/deposit/{id}?amount=500
```

---

### 🔹 Withdraw Money

```
PUT /bank/withdraw/{id}?amount=200
```

---

## ▶️ How to Run

1. Clone the repository

```
git clone https://github.com/priyanka-mohanty86/Online-Banking-System.git
```

2. Open in Eclipse / IntelliJ

3. Run the application

```
Run as → Spring Boot App
```

4. Open Postman and test APIs

---

## 🧪 Testing (Postman)

* Use `POST` to create account
* Use `GET` to fetch accounts
* Use `PUT` for deposit/withdraw

---

## 📸 Sample Output

```json
{
  "id": 1,
  "name": "Riya",
  "balance": 1800.0
}
```

---

## 💡 Future Improvements

* Add authentication (login/signup)
* Transaction history
* Transfer between accounts
* Frontend UI

---

## 👩‍💻 Author

**Priyanka Mohanty**
CSE Student | Java | Python | Learning DSA

---

⭐ If you like this project, give it a star!
