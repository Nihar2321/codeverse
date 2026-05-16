# CodeVerse

## Overview

CodeVerse is a web-based hackathon management platform built with Spring Boot and Spring MVC. It supports four distinct user roles — Admin, Organizer, Participant, and Judge — each with their own set of workflows and views. Organizers can create and manage hackathons; participants can register, form teams, submit projects, and complete entry-fee payments; judges can review submissions and assign scores. The platform handles the full lifecycle of a hackathon, from creation and registration through submission deadlines and final scoring.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.0, Spring MVC (JSP views) |
| Persistence | Spring Data JPA, MySQL |
| View Layer | JSP, JSTL |
| Payment | Razorpay (checkout + webhook), Authorize.Net (legacy) |
| File Storage | Cloudinary |
| Email | Spring Mail (JavaMail) |
| Password Hashing | Spring Security Crypto |
| Build | Maven |

## Project Structure

```
src/main/java/com/grownited/
├── CodeVerseApplication.java         Entry point
├── ServletInitializer.java           WAR deployment initializer
├── common/                           Shared constants
├── config/                           Spring config, schedulers, property bindings
├── controller/                       MVC controllers grouped by role
│   ├── AdminController.java
│   ├── HackathonController.java
│   ├── PaymentController.java
│   ├── ScoreboardController.java
│   ├── SessionController.java
│   ├── UserController.java
│   ├── judge/
│   ├── organizer/
│   └── participant/
├── dto/                              View-layer data transfer objects
├── entity/                           JPA entities (database model)
├── exception/                        Global exception handler
├── repository/                       Spring Data JPA repositories
├── service/                          Business logic layer
└── util/                             Stateless utility classes

src/main/resources/
├── application.properties
├── static/                           CSS, JS, images
└── templates/ (webapp/)             JSP templates
```

## How to Build and Run

**Prerequisites:** Java 17, Maven 3.8+, MySQL 8.

1. Configure `src/main/resources/application.properties` with your database URL, credentials, mail settings, and payment gateway keys.

2. Create the database schema:
   ```sql
   CREATE DATABASE codeverse;
   ```

3. Build the project:
   ```bash
   mvn clean package -DskipTests
   ```

4. Run the application:
   ```bash
   mvn spring-boot:run
   ```
   Or deploy the generated `.war` file to an external Tomcat instance.

5. Access the application at `http://localhost:8080`.

## Key Concepts Demonstrated

- **Encapsulation** — All JPA entities expose state only through getters and setters; internal fields are `private`. Service classes encapsulate business logic and prevent controllers from touching repositories directly.

- **Polymorphism** — The `GlobalExceptionHandler` uses `@ExceptionHandler` methods overloaded by exception type, letting Spring dispatch to the correct handler at runtime. Payment handling supports two gateway implementations (`PaymentService` for Authorize.Net and `RazorpayPaymentService` for Razorpay) behind a shared controller entry point.

- **Abstraction** — The service layer (`HackathonValidationService`, `HackathonAccessVerificationService`, `AuditLogService`, etc.) abstracts domain operations away from HTTP concerns in the controller layer, keeping each layer focused on a single responsibility.

- **Separation of Concerns** — Controllers handle HTTP routing and session state; services handle business rules and transaction boundaries; repositories handle data access. DTOs (`OrganizerApplicationManageView`, `RazorpayCheckoutView`, etc.) isolate view data from the persistence model.
