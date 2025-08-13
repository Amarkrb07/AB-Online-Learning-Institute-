# AB-Online-Learning-Institute-
A microservices-based Online Learning Management System (LMS) built with Spring Boot, Spring Cloud, and MySQL. Features include course management, test &amp; feedback module, secure authentication, and scalable architecture with service discovery, API gateway, and AWS integration.


README.md Introduction (Long - Detailed)
Online Learning Management System (Microservices Architecture)
An Online Learning Management System (LMS) designed with Spring Boot Microservices architecture, supporting role-based access for students, instructors, and admins.

This platform allows:

🎓 Students to enroll in courses, attempt tests, and receive detailed feedback.

👩‍🏫 Instructors to create courses, conduct tests, and give personalized feedback.

🛠 Admins to manage users, courses, and platform settings.

Key Features
Microservices Architecture using Spring Cloud

Secure JWT Authentication with role-based access

Course & Lesson Management with AWS S3 file storage

Test Module with MCQ, subjective questions, and auto-grading

Teacher Feedback Module for personalized learning

Result & Analytics Service for performance tracking

Service Discovery with Eureka

API Gateway for centralized routing & security

Centralized Configuration with Spring Cloud Config

Scalable Deployment using Docker & AWS

Microservices in this Project
Auth Service – Authentication & Authorization (JWT, OAuth)

User Service – Student & Instructor profile management

Course Service – Course & lesson CRUD, file uploads

Test Service – Test & question management

Result Service – Store and retrieve test results

Feedback Service – Teacher comments & improvement suggestions

Gateway Service – API Gateway (Spring Cloud Gateway)

Config Service – Centralized configurations

Discovery Service – Service registry (Eureka)

Tech Stack
Backend: Java, Spring Boot, Spring Cloud, Spring Security

Database: MySQL, MongoDB (optional for content metadata)

Messaging: Apache Kafka / RabbitMQ (future enhancement)

Cloud Storage: AWS S3

DevOps: Docker, AWS EC2/ECS

API Docs: Swagger / OpenAPI

Architecture Diagram
(Add your architecture image here once created)

How to Run Locally
Clone this repository

bash
Copy
Edit
git clone https://github.com/Amarkrb07/AB-Online-Learning-Institute.git
Start Config Service and Discovery Service

Start each microservice (mvn spring-boot:run)

Access APIs via Gateway Service at

arduino
Copy
Edit
http://localhost:8080
