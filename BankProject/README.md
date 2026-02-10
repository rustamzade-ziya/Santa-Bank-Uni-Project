# Bank System Project

## Course Information

- **Course:** Object Oriented Programming (OOP)
- **Academic Year:** 2025–2026
- **Semester:** Fall
- **Project Type:** Semester Project
- **Architecture:** Full-Stack Application

---

## Project Description

The Bank System Project is a full-stack banking application developed as part of the **Object Oriented Programming** course.  
The goal of the project is to apply object-oriented principles, layered architecture, and real-world domain modeling in a banking system.

The application simulates core banking operations such as user authentication, card management, transactions, payments, and OTP verification.

---

## System Architecture

The project follows a **client-server architecture** and consists of three main components:

1. **Backend** – Spring Boot REST API
2. **Frontend** – Web-based client application
3. **Database** – SQL-based relational database

All backend services and the database are containerized using **Docker**.

---

## Backend (Spring Boot)

### Key Responsibilities
- Business logic implementation
- RESTful API endpoints
- Authentication and OTP verification
- Transaction and payment processing
- Card and account management

### Technologies
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- Maven
- Docker

---

## Frontend

### Key Responsibilities
- User interaction and interface
- Communication with backend REST APIs
- Display of transactions, cards, and payments

### Technologies
- JavaScript
- Node.js
- npm

---

## Database

- Relational SQL database
- Schema initialization script is included
- Managed via Docker container

---

## Key Features

- User registration and login
- OTP verification
- Debit and credit card management
- Money transfers between users
- Transaction history
- Payments and cashback system
- Currency conversion
- Email notifications
- Password and PIN reset functionality

---

## Project Structure
BankProject/
│
├── Backend/ # Spring Boot backend
├── Frontend/ # Frontend application
├── BankSystemDatabase/ # Database schema and initialization
├── docker-compose.yml # Docker containers configuration
└── README.md

---

## How to Run the Project

### Step 1: Start Backend and Database

- Open **Docker Desktop**
- Run the containers using:

```bash
docker-compose up
```
This will start:

- Backend service

- Database service

### Step 2: Start Frontend

- Open the Frontend folder
- Open terminal inside the folder
- Run the following commands:

    npm install
    npm i
    npm start

- Open the application in the browser after startup

## Object-Oriented Concepts Used

- Encapsulation

- Abstraction

- Inheritance

- Polymorphism

- Layered architecture (Controller, Service, Repository)

- DTO pattern

- Separation of concerns

### Educational Purpose

This project was created to:

- Apply object-oriented programming principles
- Practice full-stack application development
- Model real-world banking processes
- Work with REST APIs and databases
- Gain experience with Docker and modern backend tools

### Author

Ziya Rustamzade
Computer Science Student

GitHub: https://github.com/rustamzade-ziya

LinkedIn: https://www.linkedin.com/in/ziya-rustamzade-b95741352/

### Team Members
- Ziya Rustamzade (Team Leader, Database Management)
- Yuliya Urazovskaya (Team Leader, Backend)
- Ibrahim Elekberov (Frontend)
- Nihad Mesmeliyev (Backend)
- Kamil Zeynalli (Backend)
- Azada Hakimi (Backend)
- Mehman Osmanzade (Backend)