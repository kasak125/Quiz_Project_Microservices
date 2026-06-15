# Quiz Management System – Microservices Architecture

## Overview

Quiz Management System is a Spring Boot Microservices project designed to demonstrate service discovery, API gateway routing, and inter-service communication in a distributed architecture.

The application enables quiz creation and management through independent microservices registered with Eureka Service Registry and accessed through a centralized API Gateway.

---

## Features

* Microservices-based architecture
* Service Discovery using Eureka Server
* Centralized API routing with API Gateway
* RESTful APIs for Quiz and Question management
* Database persistence using Spring Data JPA
* Scalable and loosely coupled services
* Maven-based dependency management

---

## System Architecture

```text
Client
   |
   v
API Gateway
   |
   +------------------+
   |                  |
   v                  v
Question Service   Quiz Service
        \            /
         \          /
          \        /
           Eureka Server
```

---

## Tech Stack

| Technology                  | Purpose                 |
| --------------------------- | ----------------------- |
| Java                        | Backend Development     |
| Spring Boot                 | Microservices Framework |
| Spring Cloud Netflix Eureka | Service Discovery       |
| Spring Cloud Gateway        | API Gateway             |
| Spring Data JPA             | Database Access         |
| MySQL / PostgreSQL          | Database                |
| Maven                       | Build Tool              |
| Git & GitHub                | Version Control         |

---

## Microservices

### Service Registry

Acts as the Eureka Server where all services register themselves.

### API Gateway

Provides a single entry point for all client requests and routes them to appropriate services.

### Question Service

Responsible for:

* Creating questions
* Fetching questions
* Managing question categories

### Quiz Service

Responsible for:

* Creating quizzes
* Retrieving quiz details
* Communicating with Question Service

---

## Getting Started

### Clone Repository

```bash
git clone <repository-url>
cd Quiz_Project_Microservices
```

### Build Project

```bash
mvn clean install
```

### Start Services

1. Service Registry
2. Question Service
3. Quiz Service
4. API Gateway

### Eureka Dashboard

```text
http://localhost:8761
```

---

## Key Learning Outcomes

* Microservices Design Patterns
* Service Discovery and Registration
* API Gateway Routing
* REST API Development
* Database Integration with JPA
* Distributed System Fundamentals

---

## Future Improvements

* JWT Authentication & Authorization
* OpenFeign Client Integration
* Docker Containerization
* Kubernetes Deployment
* Centralized Configuration Server
* Distributed Tracing
* CI/CD Pipeline

---

## Author

Kasak Khandelwal

GitHub: https://github.com/kasak125


