# JobHub – Full Stack Job Portal

A full-stack web application that connects job seekers with recruiters. Candidates can explore job opportunities, manage applications, and receive skill-based job recommendations, while recruiters can post jobs and manage applicants.

## 🚀 Project Overview

JobHub is a web-based job portal developed using Java, Spring Boot, React, and MySQL. The application provides separate functionalities for candidates and recruiters, with authentication, job management, application tracking, and a skill-based recommendation system.

## 🛠️ Tech Stack

**Backend**
- Java 21
- Spring Boot 3
- Spring Security
- JWT Authentication
- Spring Data JPA
- Hibernate
- REST APIs

**Frontend**
- React.js
- JavaScript
- Vite
- Axios
- HTML5
- CSS3

**Database**
- MySQL 8

**Tools**
- Git & GitHub
- Maven
- VS Code
- Postman

## ✨ Features

### Candidate Module
- User registration and login
- Browse and search job opportunities
- Filter jobs based on skills, location, and experience
- View job details
- Apply for jobs
- Track application status
- Save jobs for future reference
- Candidate profile management

### Recruiter Module
- Recruiter registration and login
- Company profile management
- Create and manage job postings
- View applicants
- Review candidate profiles and resumes
- Update application statuses
- Recruitment dashboard

### Job Recommendation System
- Match candidate skills with job requirements
- Calculate skill similarity
- Display matching skills and missing skills
- Recommend suitable job opportunities

## 🏗️ Architecture

The application follows a client-server architecture.

- React frontend handles the user interface.
- Spring Boot backend handles business logic and REST API requests.
- MySQL stores user, job, company, and application information.
- JWT handles authentication between frontend and backend.

## 📂 Project Structure

```text
JobHub/
├── backend/
│   ├── src/main/java/
│   │   └── com/jobhub/jobhub/
│   │       ├── controller/
│   │       ├── service/
│   │       ├── repository/
│   │       ├── entity/
│   │       ├── dto/
│   │       ├── security/
│   │       └── config/
│   ├── src/main/resources/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
└── README.md
```

## 💻 Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd JobHub
```

### 2. Configure MySQL

Create a database:

```sql
CREATE DATABASE jobhub_db;
```

Configure your database credentials in:

```text
backend/src/main/resources/application.properties
```

### 3. Run Backend

```bash
cd backend
mvn spring-boot:run
```

Backend server:

```text
http://localhost:8080
```

### 4. Run Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

## 📚 Learning Outcomes

Through this project, I am learning and practicing:

- Java programming and Spring Boot
- REST API development
- Database connectivity using MySQL
- CRUD operations
- Authentication and authorization
- React component development
- Frontend and backend integration
- Git and GitHub version control
- Full-stack application development

## 👩‍💻 Developer

**Sneha Belure**  
B.Tech Computer Science & Engineering | 2026

GitHub: https://github.com/Snehabelure419

---

This project is part of my learning journey in Java Full Stack Development. I am continuously improving the application, exploring its functionality, and adding my own customizations.
