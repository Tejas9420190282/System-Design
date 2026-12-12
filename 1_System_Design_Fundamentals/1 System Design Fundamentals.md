# Day 1 — System Design Fundamentals

> Learning notes and interview preparation | MERN Stack

## Table of Contents

- [1. What is System Design?](#1-what-is-system-design)
- [2. Why do we need System Design?](#2-why-do-we-need-system-design)
- [3. System Design Requirements](#3-system-design-requirements)
- [4. Functional Requirements (FR)](#4-functional-requirements-fr)
- [5. Non-Functional Requirements (NFR)](#5-non-functional-requirements-nfr)
- [6. Difference between Functional and Non-Functional Requirements](#6-difference-between-functional-and-non-functional-requirements)
- [7. Practical example – Your Forex Trading Platform](#7-practical-example--your-forex-trading-platform)
- [8. Top 15 Day 1 interview questions and answers](#8-top-15-day-1-interview-questions-and-answers)
- [9. Scenario-based interview questions](#9-scenario-based-interview-questions)

---

## 1. What is System Design?

**Definition**

System Design is the process of defining the architecture, components, database, interfaces and communication between different parts of a software system to meet specific requirements.

**In simple English:**

System Design means planning how an application will be built, how its different components will communicate, and how it will handle users, data, traffic and failures.

**In Hindi:**

System Design का मतलब है application बनाने से पहले उसका पूरा structure और working plan तैयार करना। Application के frontend, backend, database और दूसरे components कैसे काम करेंगे, यह decide करना।

### 1.1 Real-life example – Building a house

Suppose तुम्हाला एक घर बांधायचे आहे.

तुम्ही directly घर बांधायला सुरुवात करणार नाही. त्याआधी तुम्ही planning कराल.

Before construction, you decide how many rooms are required, where the kitchen should be, how electricity and water supply will work, and whether another floor can be added in the future.

Similarly, before developing software, we decide:

| House construction | Software development |
| --- | --- |
| House blueprint | System architecture |
| Rooms | Application modules |
| Water pipelines  | Data flow |
| Doors and locks | Authentication and security |
| Foundation | Core infrastructure |
| Adding another floor | Scaling |
| Construction | Coding |

> **System Design = Planning the software system before and during its implementation.**

---

## 2. Why do we need System Design?

Suppose you develop an e-commerce application using the MERN stack.

Initially, your architecture looks like this:

![2. Why do we need System Design?](image.png)

This architecture might work perfectly for 100 users.

But suppose your application becomes popular and starts receiving a large amount of traffic.

| Stage | Number of users | Possible situation |
| --- | --- | --- |
| Stage 1 | 100 | Application works smoothly |
| Stage 2 | 1,000 | Server workload increases |
| Stage 3 | 10,000 | Response time may increase |
| Stage 4 | 1,00,000 | Server may become overloaded |
| Stage 5 | 10,00,000 | System may require major scaling |

These are illustrative numbers. Actual performance depends on concurrent users, hardware, queries and workload.

**What problems can occur?**

- Server overload
- Slow API responses
- Database overload
- Application crashes
- Data inconsistency
- Security problems
- Poor user experience

**Solution using System Design**

![Solution using System Design](image-1.png)

Now we have introduced additional components.

| Component | Responsibility |
| --- | --- |
| React | User interface |
| Load Balancer | Distributes incoming requests |
| Multiple Node.js servers | Handle more requests concurrently |
| Redis | Stores frequently accessed data |
| MongoDB | Persistent data storage |

**Easy trick to remember**

> **HLD = WHAT + overall architecture**

> **LLD = HOW + internal implementation**

**Hindi:** HLD में पूरा application कैसे organize होगा, यह decide करते हैं। LLD में प्रत्येक component internally कैसे काम करेगा, यह decide करते हैं।

---

## 3. System Design Requirements

Before designing any application, the most important step is understanding its requirements.

Suppose an interviewer says:

"Design an application like WhatsApp."

You should not immediately start drawing React, Node.js, MongoDB and Redis.

First, understand what the application needs to do and how well it needs to perform.

There are two major types of requirements.

![Functional & Non-Functional Requirement](image-2.png)

---

## 4. Functional Requirements (FR)

### 4.1 What are Functional Requirements?

Functional requirements describe the features, operations and functionality that a system must provide.

**Simple English:** What should the application do?

**Hindi:** Application में कौन-कौन से features होने चाहिए और user क्या-क्या कर सकता है।

**Marathi:** Application मध्ये कोणकोणत्या सुविधा असाव्यात आणि user कोणकोणती कामे करू शकतो.

### 4.2 Real-world example – WhatsApp

**Functional requirements:**

- User can register and login.
- User can send messages.
- User can receive messages.
- User can create groups.
- User can share images and videos.
- User can make video calls.
- User can delete messages.

All these are features of the application.

Therefore, they are functional requirements.

### 4.3 Example – E-commerce application

| Module | Functional requirement |
| --- | --- |
| Authentication | User can register and login |
| Products | User can search products |
| Cart | User can add or remove products |
| Orders | User can place an order |
| Payment | User can make an online payment |
| Tracking | User can track their order |
| Admin | Admin can manage products |

### 4.4 MERN example – Functional requirements to API

Once we understand the features, we can design APIs for them.

| Functional requirement | HTTP method | API |
| --- | --- | --- |
| Register user | `POST` | `/api/auth/register` |
| Login user | `POST` | `/api/auth/login` |
| View products | `GET` | `/api/products` |
| Add product | `POST` | `/api/products` |
| Add to cart | `POST` | `/api/cart` |
| Place order | `POST` | `/api/orders` |
| View orders | `GET` | `/api/orders` |
| Delete product | `DELETE` | `/api/products/:id` |

Functional requirements help us decide which modules, APIs and business logic are needed.

---

## 5. Non-Functional Requirements (NFR)

### 5.1 What are Non-Functional Requirements?

Non-functional requirements describe the quality attributes and constraints of a system.

They define how well the application should perform its functionality.

**Hindi:** Application क्या करता है यह नहीं, बल्कि application कितनी अच्छी तरह काम करता है, कितना fast, secure और reliable है।

### 5.2 Important Non-Functional Requirements

| Requirement | Meaning | Example target |
| --- | --- | --- |
| Performance | Response speed | API p95 latency under 200 ms |
| Scalability | Handle increasing workload | Support 10,000 concurrent users |
| Availability | System accessibility | 99.9% monthly uptime |
| Reliability | Correct and consistent operation | Avoid duplicate order creation |
| Security | Protect data and resources | HTTPS, access control, password hashing |
| Maintainability | Ease of making changes | Modular and testable code |
| Durability | Prevent loss of committed data | Preserve confirmed payment records |
| Recoverability | Recover after failures | Restore service within 30 minutes |

These numbers are example design targets. Actual targets depend on business requirements.

### 5.3 Performance example

Suppose you have an API:

`GET /api/products`

The API successfully returns all products.

This satisfies a functional requirement.

But suppose the API takes five seconds to respond.

Users may become frustrated.

To improve performance, we can use database indexing, caching and query optimization.

![API performance comparison](image-3.png)

**Hindi:** Products दिखाना functional requirement है, लेकिन products जल्दी दिखाना non-functional requirement है।

### 5.4 Availability example

Suppose you develop an online banking application.

Users should be able to access their bank accounts at any time.

Availability is commonly expressed as a percentage.

Higher availability generally requires better infrastructure, redundancy, monitoring and failure-handling mechanisms.

### 5.5 Scalability example

Suppose your Node.js backend currently handles 100 requests per second under a particular workload.

If traffic increases to 1,000 requests per second, how will your system handle it?

![alt text](image-4.png)

We can use horizontal scaling and load balancing to distribute requests.

However, if each server can handle only 100 requests per second, three such servers will not be sufficient for 1,000 requests per second. We need more capacity, optimization or both.

We will study this concept in depth on Day 5.

---

## 6. Difference between Functional and Non-Functional Requirements

| Functional Requirements | Non-Functional Requirements |
| --- | --- |
| What the system does | How well the system works |
| Defines features | Defines quality attributes |
| User can login | Login should be secure and fast |
| User can send messages | Messages should arrive with low latency |
| User can upload files | System should support required file sizes |
| User can make payments | Payments should not be processed twice |
| User can search products | Search should respond within a defined time |
| User can watch videos | Video should play with minimal buffering |

**Easy trick to remember**

> **Functional = Features**

> **Non-Functional = Quality and constraints**

Both are equally important. An application that provides all features but frequently crashes is not a well-designed application.

---

## 7. Practical example – Your Forex Trading Platform

Let's connect today's concepts to the Forex Trading Platform you have worked on using React, Node.js, MongoDB, Redis and Socket.IO.

This will help you explain System Design using your actual project experience.

### 7.1 Functional requirements

| Module | Functional requirement |
| --- | --- |
| Authentication | User can register and login |
| Trading | User can open and close trades |
| Market data | User can view live market prices |
| Wallet | User can deposit and withdraw funds |
| Accounts | User can manage real and demo accounts |
| Notifications | User can receive real-time notifications |
| KYC | User can submit verification documents |
| Admin | Admin can manage users and requests |

### 7.2 Non-functional requirements

| Requirement | Trading platform example |
| --- | --- |
| Performance | Live prices should update with low latency |
| Scalability | Support thousands of active users |
| Security | Prevent unauthorized wallet access |
| Reliability | Prevent duplicate trade execution |
| Consistency | Maintain correct wallet balances |
| Availability | Platform should remain accessible |
| Durability | Preserve completed trade records |
| Maintainability | Developers can add new trading features |

### 7.3 High-Level Design

![12.3 High-Level Design](image-5.png)

### 7.4 Low-Level Design – Opening a trade

When a user clicks the Buy or Sell button, the internal design may include the following operations:

1. **Receive trade request**
   Instrument, lot size, account ID and order type.

2. **Authenticate user**
   Verify JWT and account ownership.

3. **Validate trade details**
   Check instrument, lot size and trading permissions.

4. **Get current market price**
   Retrieve a sufficiently fresh price from the market data system.

5. **Calculate required margin**
   Use instrument specifications, leverage and lot size.

6. **Check available margin**
   Reject the request if the available margin is insufficient.

7. **Execute trade**
   Create trade and update relevant account state atomically, with concurrency protection.

8. **Send real-time update**
   Notify the client through Socket.IO after successful persistence.

9. **Update React dashboard**
   Display the new position and account information.

---

## 8. Top 15 Day 1 interview questions and answers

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

## 9. Scenario-based interview questions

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
