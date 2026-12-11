<div align="center">

# 🎟️ EventSphere

**Discover events. Book tickets. Experience more.**

A full-stack event &amp; ticket management platform built with React, Spring Boot, and MySQL — with an AI-powered event assistant.

<br/>

![Status](https://img.shields.io/badge/status-in%20development-f59e0b?style=flat-square)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

<br/>

[Overview](#-project-overview) · [Features](#-planned-features) · [Tech Stack](#-technology-stack) · [Architecture](#️-system-architecture) · [Roadmap](#-development-roadmap) · [Getting Started](#️-getting-started)

</div>

---

## 📌 Project Overview

EventSphere is a full-stack event and ticket management platform that simplifies the way customers discover events and manage ticket bookings.

Customers get an intuitive interface to explore events, check ticket availability, make bookings, and manage reservations. Administrators get tools to manage events, monitor bookings, and maintain event information.

The system is designed around **scalability, security, maintainability, data consistency, and real-world software engineering practices**.

An AI-powered assistant using **Retrieval-Augmented Generation (RAG)** is also planned to help users find relevant events and understand event-related information through natural language queries.

## 🎯 Project Objectives

| | |
| --- | --- |
| 🧱 **Build** | A complete full-stack event management application |
| 🔐 **Secure** | Authentication, authorization, and role-based access control |
| 🔎 **Discover** | Event search, filtering, and ticket booking |
| 🎯 **Protect** | Accurate ticket availability with no overbooking |
| 🗄️ **Model** | A normalized relational database |
| 🔌 **Expose** | RESTful APIs built with Spring Boot |
| 🤖 **Augment** | An AI event assistant powered by RAG |
| 🧹 **Practice** | Clean code, modular architecture, and professional workflow |
| 🧪 **Verify** | Test, document, and deploy the application |

## ✨ Planned Features

### 👤 Customer

- User registration and secure login
- Browse upcoming and available events
- Search and filter by category, date, location, and price
- View detailed event information
- Check real-time ticket availability
- Book event tickets
- View booking history and booking details
- Manage and cancel eligible bookings

### 🛠️ Admin

- Secure administrator access
- Create, update, and manage events
- Manage event categories and ticket information
- Monitor customer bookings
- Track ticket availability
- Manage event status and booking records

### 🤖 AI Event Assistant *(planned)*

- Natural language event discovery
- Event recommendations based on user queries
- Answers about event details and policies
- Matching by budget, interests, and preferences
- Retrieval over a RAG pipeline

> [!IMPORTANT]
> The AI assistant only provides information and recommendations. Critical operations — booking confirmation, ticket availability, and payment validation — always remain controlled by the backend.

## 🧰 Technology Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React.js, JavaScript, HTML5, CSS3 |
| **Backend** | Java 17, Spring Boot |
| **Backend Architecture** | Spring MVC, REST APIs |
| **ORM** | Hibernate, Spring Data JPA |
| **Database** | MySQL |
| **Security** | Spring Security, JWT |
| **AI Service** | Python, RAG |
| **API Testing** | Postman |
| **Build Tool** | Maven |
| **Version Control** | Git, GitHub |
| **Containerization** | Docker *(planned)* |
| **Deployment** | Cloud deployment *(planned)* |

## 🏗️ System Architecture

EventSphere is planned around a modular architecture with separate frontend, backend, database, and AI service components.

```text
                      CUSTOMER / ADMIN
                             │
                             ▼
                     ┌───────────────┐
                     │    REACT      │
                     │   FRONTEND    │
                     └───────┬───────┘
                             │  REST APIs
                             ▼
                ┌────────────────────────┐
                │   SPRING BOOT BACKEND  │
                └────────────┬───────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
  ┌───────────┐        ┌───────────┐        ┌───────────┐
  │ Security  │        │ Services  │        │Repositories│
  │  (JWT)    │        │ (Business │        │  (JPA)     │
  │           │        │   Logic)  │        │            │
  └───────────┘        └───────────┘        └─────┬──────┘
                                                  │
                                                  ▼
                                            ┌───────────┐
                                            │   MYSQL   │
                                            └───────────┘

                             ▲
                             │  Query
                             │
                    ┌────────┴────────┐
                    │  PYTHON RAG     │
                    │    SERVICE      │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                ▼                         ▼
        ┌───────────────┐         ┌───────────────┐
        │  Retrieval /  │         │      LLM      │
        │  Vector Store │         │               │
        └───────────────┘         └───────────────┘
```

*Architecture is preliminary and will be refined during implementation.*

## 🗄️ Database Design

The initial design includes these core entities:

| Entity | Responsibility |
| --- | --- |
| **Users** | Customer and administrator information |
| **Events** | Event details and ticket information |
| **Bookings** | Customer booking records |
| **Tickets** | Individual ticket information |

Relationships, constraints, indexes, and transaction handling will be finalized during database design.

### Preventing Overbooking

A key engineering challenge is preventing ticket overbooking when multiple customers book simultaneously. EventSphere applies database transaction management and concurrency control so bookings can never exceed available capacity.

## 🔐 Security &amp; Reliability

- Password hashing and secure authentication
- JWT-based authorization
- Role-based access control
- Input validation and centralized exception handling
- Secure API design
- Database transaction management
- Protection against ticket overbooking
- Environment-based configuration for sensitive credentials

## 🚀 Development Roadmap

| Phase | Milestone |
| :---: | --- |
| ⬜ | Requirement analysis and system planning |
| ⬜ | Database schema and ER diagram |
| ⬜ | Spring Boot project setup |
| ⬜ | User registration and authentication |
| ⬜ | Role-based authorization |
| ⬜ | Event management APIs |
| ⬜ | React frontend development |
| ⬜ | Event discovery and filtering |
| ⬜ | Ticket booking and cancellation |
| ⬜ | Booking history and ticket management |
| ⬜ | Concurrency control and transaction handling |
| ⬜ | Python-based RAG assistant integration |
| ⬜ | Unit and integration testing |
| ⬜ | Docker configuration |
| ⬜ | Cloud deployment |
| ⬜ | Technical documentation and project evaluation |

## ⚙️ Getting Started

The project is currently in its planning and development stage. Installation and execution instructions will be added as the frontend and backend modules become available.

### Prerequisites

| Requirement | Version |
| --- | --- |
| Java | 17+ |
| Node.js &amp; npm | LTS |
| MySQL | 8+ |
| Maven | 3.8+ |
| Python | 3.10+ |
| Git | Any recent version |

### Planned Setup Steps

1. Clone the repository
2. Configure the MySQL database
3. Set up the Spring Boot backend
4. Install frontend dependencies
5. Configure the Python AI service
6. Run the complete application

## 🧪 Testing Strategy

| Level | Approach |
| --- | --- |
| **Unit** | Business logic |
| **Integration** | Backend components |
| **API** | REST endpoints via Postman |
| **Database** | Validation and transaction testing |
| **Security** | Authentication and authorization |
| **Frontend** | Functionality testing |
| **Concurrency** | Concurrent booking / overbooking scenarios |

## 📚 Documentation

Project documentation will cover:

- Software Requirements Specification (SRS)
- System architecture and design
- Entity Relationship Diagram (ERD)
- Database schema
- REST API documentation
- Implementation details
- Testing methodology and results
- Technical challenges and future enhancements

## 🔮 Future Enhancements

- 💳 Online payment gateway integration
- 📱 QR-code-based ticket verification
- 📧 Email notifications and booking confirmations
- 📊 Event analytics and reporting dashboard
- 🎯 Personalized event recommendations
- 🤖 Advanced AI-powered event discovery
- ☁️ Cloud-based scalable deployment

## 👨‍💻 Development Approach

EventSphere is built incrementally, following professional software development practices:

- Modular and maintainable code
- Meaningful Git commits and version control
- Separation of concerns
- Reusable components and services
- Secure coding practices
- Testing and debugging
- Technical documentation
- A justified design decision behind every major feature

## 👤 Author

**Animesh Kumar Singh**

B.Tech — Computer Science and Engineering (Artificial Intelligence and Machine Learning)

[![GitHub](https://img.shields.io/badge/GitHub-singhani09-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/singhani09)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Animesh%20Singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/animesh-singh-473959258/)

---

<div align="center">

**EventSphere** — Discover Events. Book Tickets. Experience More.

</div>
