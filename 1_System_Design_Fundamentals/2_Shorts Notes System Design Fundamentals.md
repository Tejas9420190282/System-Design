# Day 01 — System Design Fundamentals: Short Notes

> Quick revision notes and interview preparation.

## Table of contents

- [1. What is System Design?](#1-what-is-system-design)
- [2. Why do we need System Design?](#2-why-do-we-need-system-design)
- [3. Main goals of System Design](#3-main-goals-of-system-design)
- [4. High-Level Design (HLD)](#4-high-level-design-hld)
- [5. Low-Level Design (LLD)](#5-low-level-design-lld)
- [6. Difference between HLD and LLD](#6-difference-between-hld-and-lld)
- [7. Functional Requirements (FR)](#7-functional-requirements-fr)
- [8. Non-Functional Requirements (NFR)](#8-non-functional-requirements-nfr)
- [9. Functional vs Non-Functional Requirements](#9-functional-vs-non-functional-requirements)
- [10. System Design process](#10-system-design-process)
- [11. Quick scenario-based interview questions](#11-quick-scenario-based-interview-questions)
- [12. Top 15 interview questions and answers](#12-top-15-interview-questions-and-answers)
- [13. Detailed scenario-based interview questions](#13-detailed-scenario-based-interview-questions)

---

## 1. What is System Design?

System Design is the process of planning the architecture, components, database and communication between different parts of an application to build a scalable, reliable and efficient system.

**Simple meaning:** Application बनाने से पहले उसका architecture और working flow decide करना म्हणजे System Design.

**Example:** Deciding how React, Node.js, MongoDB and Redis will communicate with each other.

![1. What is System Design?](image-6.png)

---

## 2. Why do we need System Design?

- To handle increasing users and traffic.
- To improve application performance.
- To prevent system failures.
- To improve security and reliability.
- To make applications easier to maintain.
- To utilize resources efficiently.

**Interview answer:**

System Design helps us build applications that can handle increasing traffic, provide better performance and remain reliable and maintainable.

---

## 3. Main goals of System Design

| Concept | Simple meaning |
| --- | --- |
| Scalability | Increasing workload handle करणे. |
| Performance | Application ने fast response देणे. |
| Availability | Application users साठी उपलब्ध असणे. |
| Reliability | System ने consistently योग्य काम करणे. |
| Security | User data सुरक्षित ठेवणे. |
| Maintainability | Code मध्ये changes करणे सोपे असणे. |
| Durability | Successfully stored data सुरक्षित राहणे. |
| Fault Tolerance | Component fail झाला तरी system ने काम करत राहणे. |

---

## 4. High-Level Design (HLD)

HLD describes the overall architecture of an application, its major components and how they communicate with each other.

**Simple meaning:** पूरे application का overall structure decide करना.

HLD includes frontend, backend, database selection, caching, load balancing and service communication.

![4. High-Level Design (HLD)](image-7.png)

**Interview answer:**

High-Level Design focuses on the overall architecture of an application. It defines the major components, their responsibilities and how they communicate with each other.

---

## 5. Low-Level Design (LLD)

LLD describes how individual components of an application work internally.

**Simple meaning:** प्रत्येक module internally कसा काम करेल हे decide करणे.

LLD includes functions, classes, database schemas, API contracts, validation, business logic and error handling.

**Example:** Login functionality

![5. Low-Level Design (LLD) ](image-8.png)

**Interview answer:**

Low-Level Design focuses on the internal design of individual components. It defines functions, database schemas, API contracts and detailed business logic.

---

## 6. Difference between HLD and LLD

| HLD | LLD |
| --- | --- |
| High-Level Design | Low-Level Design |
| Overall architecture | Internal component design |
| Big-picture view | Detailed view |
| Component selection | Function and class design |
| Database selection | Database schema design |
| Service communication | Detailed API contracts |
| Choosing Redis | Defining cache keys and TTL |
| Choosing JWT authentication | Designing token generation and validation |

**Remember:** HLD = Overall architecture, LLD = Internal working.

---

## 7. Functional Requirements (FR)

Functional requirements define what the application should do.

**Simple meaning:** Application मध्ये कोणकोणते features असले पाहिजेत.

**Example – E-commerce application:**
- User can register and login.
- User can search products.
- User can add products to the cart.
- User can place orders.
- User can make payments.
**Interview answer:**

Functional requirements describe the features and operations that a system must provide to its users.

---

## 8. Non-Functional Requirements (NFR)

Non-functional requirements define the quality attributes and constraints of a system.

**Simple meaning:** Application किती fast, secure, scalable आणि reliable असले पाहिजे.

| Requirement | Example |
| --- | --- |
| Performance | API p95 response time under 200 ms |
| Scalability | Support 10,000 concurrent users |
| Availability | 99.9% monthly uptime |
| Security | Secure authentication and authorization |
| Reliability | Prevent duplicate payments |
| Maintainability | Modular and testable code |

**Interview answer:**

Non-functional requirements describe how well a system should work in terms of performance, scalability, security, availability and reliability.

---

## 9. Functional vs Non-Functional Requirements

| Functional | Non-Functional |
| --- | --- |
| What the system does | How well the system works |
| Defines features | Defines quality and constraints |
| User can login | Login should be secure |
| User can send messages | Message delivery should be fast |
| User can make payments | Duplicate charges must be prevented |
| User can search products | Search should respond quickly |

**Remember:** FR = Features, NFR = Quality and constraints.

---

## 10. System Design process

1. Understand the problem
2. Identify Functional Requirements
3. Identify Non-Functional Requirements
4. Estimate traffic and storage
5. Create High-Level Design
6. Create Low-Level Design
7. Implementation
8. Testing and deployment
9. Monitoring and optimization

---

## 11. Quick scenario-based interview questions

### Q1. What will you do if your application becomes slow when users increase?

First, I would identify the bottleneck. If database queries are slow, I would optimize queries and use indexing. For frequently accessed data, I would consider Redis caching. If the backend is overloaded, I would consider horizontal scaling and load balancing.

### Q2. What happens if your backend server crashes?

If we have only one backend server, the application may become unavailable. To improve availability, we can use multiple backend instances with a load balancer and health checks.

### Q3. How would you start designing a new application?

First, I would understand the functional and non-functional requirements. Then I would estimate the expected traffic, design the high-level architecture and finally design the database schemas, APIs and business logic.

### Q4. How do you prevent duplicate payments?

I would use idempotency keys, database constraints and appropriate transaction handling to prevent duplicate payment processing.

### Q5. What is the difference between scalability and performance?

Performance means how efficiently the system handles its current workload, while scalability means how effectively the system handles increasing workload.

### Q6. What is the difference between availability and reliability?

Availability means the system is accessible when users need it, while reliability means the system consistently performs its operations correctly.

---

## 12. Top 15 interview questions and answers

The following answers are written in simple, natural English so that you can explain them to an interviewer confidently.

### Q1. What is System Design?

**Interview answer:**

System Design is the process of planning the architecture of an application. It involves deciding how components like the frontend, backend, database and caching system will communicate with each other. The main goal is to build a scalable, reliable, secure and maintainable application.

### Q2. Why is System Design important?

System Design is important because writing code alone is not enough to build a reliable application. We also need to consider performance, security, increasing traffic and system failures. Proper System Design helps us identify these problems and choose suitable solutions.

### Q3. What are the main components of System Design?

The main components depend on the application. Generally, they include the client, backend server, database and communication interfaces. Depending on requirements, we can also introduce caching, load balancers, message queues and monitoring systems.

### Q4. What is High-Level Design?

High-Level Design describes the overall architecture of a system. It explains which components are required, what their responsibilities are and how they communicate with each other.

### Q5. What is Low-Level Design?

Low-Level Design describes the internal implementation of individual components. It includes functions, classes, database schemas, API contracts, validation and business logic.

### Q6. What is the difference between HLD and LLD?

HLD focuses on the overall architecture of the application, while LLD focuses on the internal implementation of each component.
For example, deciding to use MongoDB and Redis is part of HLD, while designing MongoDB schemas and Redis cache keys is part of LLD.

### Q7. Which comes first, HLD or LLD?

Generally, we start with requirements and then create High-Level Design to understand the overall architecture. After that, we create Low-Level Design for individual components. However, both designs can evolve during development.

### Q8. What are Functional Requirements?

Functional requirements describe what the application should do. For example, in an e-commerce application, user login, product search, adding products to a cart and placing orders are functional requirements.

### Q9. What are Non-Functional Requirements?

Non-functional requirements describe how well the application should work. They include performance, scalability, security, reliability and availability.
For example, an API responding within a specified time is a non-functional requirement.

### Q10. What is scalability?

Scalability is the ability of a system to handle increasing users or workload by increasing or improving its resources.
For example, we can add more Node.js servers behind a load balancer to handle additional traffic.

### Q11. What is availability?

Availability means how much of the time a system is accessible and usable by users.
For example, if an application has 99.9% monthly availability, it can have approximately 43 minutes of downtime in a 30-day month.

### Q12. What is reliability?

Reliability means that a system performs its expected operations correctly and consistently.
For example, in a payment application, the system should correctly process payments without creating duplicate transactions.

### Q13. What is maintainability?

Maintainability means how easily developers can understand, modify, debug and improve an application.
For example, separating routes, controllers, services and models in Node.js makes the backend easier to maintain.

### Q14. What is the difference between scalability and performance?

Performance describes how efficiently a system handles its current workload, while scalability describes its ability to handle an increasing workload.
An application may be fast for 100 users but become slow when 10,000 users access it simultaneously.

### Q15. What is the difference between System Design and coding?

System Design focuses on planning the architecture, components and behavior of an application, while coding focuses on implementing that design using programming languages and frameworks.
Both are important for building a successful application.

---

## 13. Detailed scenario-based interview questions

These questions are particularly important for developers with 1–2 years of experience.

### Scenario 1 – Application becomes slow

**Interviewer:** Suppose your MERN application works perfectly for 100 users, but when 10,000 users start using it, the application becomes slow. What will you do?

**Answer:**
First, I would identify the actual bottleneck using server metrics, API response times and database query performance.

If the database queries are slow, I would check indexing and optimize the queries. If frequently accessed data is causing repeated database requests, I would consider Redis caching.
If the backend server is overloaded, I would consider horizontal scaling and introduce a load balancer to distribute requests.
I would also perform load testing to verify whether these changes improve performance.

**Concepts covered:** Performance, scalability, caching, monitoring.

### Scenario 2 – Design a chat application

**Interviewer:** Suppose I ask you to design a real-time chat application. How will you start?
**Answer:**
First, I would understand the requirements, such as whether we need one-to-one messaging, group chats, online status and message history.
Then I would identify non-functional requirements like expected concurrent users, message delivery latency and reliability.
After that, I would create the high-level architecture using React for the frontend, Node.js for the backend, Socket.IO for real-time communication and a suitable database for storing messages.
Finally, I would design the APIs, database schemas and detailed message delivery logic.

**Concepts covered:** FR, NFR, HLD and LLD.

### Scenario 3 – Duplicate payment

**Interviewer:** A user clicks the payment button twice and gets charged twice. Is this a System Design problem?
**Answer:**
Yes. This is a reliability and business logic problem that should be considered during System Design.
I would use an idempotency key to uniquely identify each payment operation. I would also use database constraints and appropriate transaction handling to prevent duplicate processing.
Disabling the payment button on the frontend can improve the user experience, but the backend must independently prevent duplicate payments.

**Concepts covered:** Reliability, LLD, idempotency.

### Scenario 4 – Application crashes

**Interviewer:** What happens if your only Node.js server crashes?

**Answer:**

If there is only one backend server, the application may become unavailable. This is called a single point of failure.
To improve availability, we can deploy multiple backend instances behind a load balancer with health checks. If one instance fails, the load balancer can route requests to healthy instances.
We also need monitoring and recovery mechanisms.

**Concepts covered:** Availability, fault tolerance, HLD.

### Scenario 5 – Choosing MongoDB or MySQL

**Interviewer:** Is choosing between MongoDB and MySQL a part of HLD or LLD?
**Answer:**
Choosing the database technology is generally part of High-Level Design because it affects the overall system architecture.
Once the database is selected, designing tables, collections, fields, relationships, indexes and detailed queries is generally part of Low-Level Design.
