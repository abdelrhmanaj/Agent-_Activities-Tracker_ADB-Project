# 🧑‍💻 Agent Activities Tracker - Desktop Application

## 📌 Project Overview
Agent Activities Tracker is a desktop-based case management system designed to manage employees, clients, cases, and action logs in an organized and scalable way.

The system helps organizations monitor workflow, track case assignments, and log actions performed by employees on client cases. The application is built using **Java and JavaFX** for the desktop interface and uses a **MongoDB database** for data storage and analytics operations.

This project was developed as part of the **Advanced Database Systems Design** course.

---

## 🎯 Key Features

### 👥 Employee Management
- Add, update, and manage employee profiles
- Track employee roles and departments
- Search employees by department or role

### 🧾 Case Management
- Create and manage client cases
- Assign cases to employees
- Update case status (Not Taken, In Progress, Resolved)
- Filter cases by priority and status

### 👤 Client Management
- Store client personal and contact information
- View client case history
- Update client records

### 📜 Action Tracking
- Log actions performed on cases
- Track action type, description, and timestamp
- Filter actions for reporting and auditing

---

## 🗄 Database Design

The system uses **MongoDB NoSQL Database** with optimized collections structure.

### Collections
- **employees** → Stores employee profiles and roles  
- **clients** → Stores client information  
- **cases** → Stores main case details and references  
- **actions** → Stores action logs for performance optimization  

According to the system design, separating collections improves scalability, maintainability, and query performance. :contentReference[oaicite:0]{index=0}

---

## 🧱 System Architecture

The system follows modular architecture design to improve maintainability and scalability.

### Desktop Layer
- JavaFX UI (Login, Dashboard, Case Management)

### Backend Layer
- Java Business Logic
- MongoDB Database Operations

---

## 💻 Technologies Used

### Programming
- Java
- JavaFX

### Database
- MongoDB
- Aggregation Pipelines

### Tools
- IntelliJ IDEA / VS Code
- Git & GitHub
- MongoDB Compass

---

## 🧪 Testing Strategy

### ✔ Unit Testing
- Driver and module testing
- Database CRUD validation

### ✔ Integration Testing
- UI ↔ Backend
- Backend ↔ Database

### ✔ System Testing
- Login flows
- Case lifecycle operations
- Filtering and search validation

---

## 📊 Performance & Optimization

- Indexed queries for faster search
- Optimized document referencing strategy
- Designed for high read and write workloads :contentReference[oaicite:1]{index=1}

---

## 🖥 Application Screens

### Login & Dashboard
- Client Dashboard
- Employee Dashboard
- Supervisor Dashboard

The application includes dashboards for different user roles to manage cases and actions efficiently. :contentReference[oaicite:2]{index=2}

---

## 🚀 Future Improvements
- REST API integration
- Cloud database deployment
- Role-based authentication system
- Analytics dashboard

---

## 📚 Learning Outcomes
- NoSQL Database Design
- Desktop Application Development
- Software Architecture Design
- Database Performance Optimization
- JavaFX UI Development

---

## 👨‍💻 Author
**Abdelrhman Mohammed Mahmoud**  
Ain Shams University  
Embedded Systems | Software Development | Data & AI  

---

## ⭐ If You Like This Project
Give it a star ⭐ on GitHub!
