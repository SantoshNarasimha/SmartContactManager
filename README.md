# Smart Contact Manager
### A Secure & Intelligent Personal Contact Management Platform

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.2.2-brightgreen?logo=springboot" />
  <img src="https://img.shields.io/badge/Spring%20Security-6-brightgreen?logo=springsecurity" />
  <img src="https://img.shields.io/badge/MySQL-Database-blue?logo=mysql" />
  <img src="https://img.shields.io/badge/Thymeleaf-Template%20Engine-green?logo=thymeleaf" />
  <img src="https://img.shields.io/badge/Maven-Build%20Tool-red?logo=apachemaven" />
</p>

---

## Project Introduction

Smart Contact Manager is a Java-based full-stack web application designed to provide a centralized and secure platform for managing personal and professional contacts.

Built on the Spring Boot ecosystem, the application combines backend business logic, authentication and authorization, relational database management, and dynamic server-side rendering to deliver a structured web application experience.

The system leverages Spring Security to manage application access, Spring Data JPA and Hibernate for database persistence, and Thymeleaf for rendering dynamic user interfaces.

The primary focus of this project is to demonstrate practical implementation of enterprise Java development concepts through a maintainable, layered application architecture.

## Core Functional Capabilities

### Secure User Management
Provides an authentication-based application environment.

- User registration and login workflows.
- Authentication using Spring Security.
- Protected application resources.
- User-specific application access, where configured.

### Contact Lifecycle Management
Provides functionality for organizing and maintaining contact records.

- Create contact information.
- Retrieve and view contact records.
- Update existing contact details.
- Delete contact records.
- Maintain persistent contact information.

### Data Persistence & Management
Uses relational database technologies to maintain application data.

- MySQL database integration.
- Spring Data JPA repository abstraction.
- Hibernate-based object-relational mapping.
- Persistent storage of application information.

### Dynamic User Interface
Uses Thymeleaf to connect backend application data with the presentation layer.

- Server-side HTML rendering.
- Dynamic data presentation.
- Form-based user interactions.
- Integration with Spring MVC.

### Data Validation
Uses Spring Boot Validation to support input validation.

- Validation of user-submitted information.
- Structured form validation.
- Improved data consistency.

---

## System Design & Architecture

The application follows a layered MVC architecture, separating user interaction, request processing, business responsibilities, security, and data persistence.

### High-Level Architecture

```mermaid
flowchart TB
    User["End User"]

    subgraph Presentation["Presentation Layer"]
        Browser["Web Browser"]
        Thymeleaf["Thymeleaf Templates"]
    end

    subgraph Application["Application Layer"]
        MVC["Spring MVC Controllers"]
        Security["Spring Security"]
        Business["Business Logic"]
        Validation["Bean Validation"]
    end

    subgraph Persistence["Persistence Layer"]
        Repository["Spring Data JPA"]
        Hibernate["Hibernate ORM"]
        Database[("MySQL Database")]
    end

    User --> Browser
    Browser <--> Thymeleaf
    Thymeleaf <--> MVC
    MVC <--> Security
    MVC --> Validation
    MVC --> Business
    Business --> Repository
    Repository --> Hibernate
    Hibernate <--> Database
```

### Request Lifecycle

1. A user accesses the application through a web browser.
2. Spring Security evaluates authentication and access permissions.
3. Spring MVC receives and routes the HTTP request.
4. Application logic processes the requested operation.
5. Validation mechanisms check submitted data where configured.
6. Spring Data JPA manages persistence operations.
7. Hibernate communicates with the MySQL database.
8. Thymeleaf renders the resulting application data into HTML.
9. The response is returned to the user's browser.

---

## Technology & Engineering Stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Java 17 | Application development |
| Backend | Spring Boot 3.2.2 | Application framework |
| Web | Spring MVC | Request handling |
| Security | Spring Security 6 | Authentication and access control |
| ORM | Hibernate | Object-relational mapping |
| Persistence | Spring Data JPA | Database operations |
| Database | MySQL | Relational data storage |
| Presentation | Thymeleaf | Dynamic HTML rendering |
| Validation | Spring Validation | Input validation |
| Email | Spring Boot Mail | Email integration dependency |
| Testing | Spring Boot Test | Application testing |
| Automation | Selenium | Browser automation dependency |
| Build | Apache Maven | Dependency and build management |
| Utilities | Lombok | Boilerplate reduction |

---

## Application Design Principles

The project demonstrates the following software engineering principles:

**Separation of Concerns**

Application responsibilities are organized into logical components to improve maintainability and code organization.

**Authentication & Access Control**

Spring Security provides the security infrastructure for controlling access to protected application resources.

**Persistence Abstraction**

Spring Data JPA separates database access operations from higher-level application logic.

**Object-Relational Mapping**

Hibernate maps Java application entities to relational database structures.

**Server-Side Rendering**

Thymeleaf integrates application data with HTML templates to generate dynamic web pages.

**Input Validation**

Validation mechanisms help ensure that incoming application data meets defined constraints.

---

## Repository Structure

```text
SmartContactManager/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/api/
│   │   │       └── Application Source Code
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── css/
│   │       │   ├── js/
│   │       │   └── images/
│   │       │
│   │       ├── templates/
│   │       │
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── .gitignore
```

---

## Installation & Execution

### Prerequisites

- Java JDK 17
- MySQL Server
- Maven or Maven Wrapper
- IntelliJ IDEA / Eclipse
- Git
- Web Browser

### Step 1 — Clone the Repository

```bash
git clone https://github.com/SantoshNarasimha/SmartContactManager.git
```

### Step 2 — Navigate to the Project

```bash
cd SmartContactManager
```

### Step 3 — Create the Database

Execute the following SQL statement in MySQL:

```sql
CREATE DATABASE smartcontactmanager;
```

### Step 4 — Configure Application Properties

Update your `application.properties` with the database connection details.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/smartcontactmanager
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Set the corresponding environment variables before launching the application.

### Step 5 — Build the Application

**Windows**

```bash
mvnw.cmd clean package
```

**Linux / macOS**

```bash
./mvnw clean package
```

### Step 6 — Start the Application

**Windows**

```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

### Step 7 — Access the Application

Open your web browser:

```text
http://localhost:8080
```

The default port can be changed through the application configuration.

---

## Quality & Maintainability

The project includes dependencies that support a maintainable development workflow:

- Spring Boot testing infrastructure.
- Spring Security testing support.
- Maven-based dependency management.
- Lombok for reduced boilerplate.
- Selenium for browser automation.

These dependencies provide a foundation for implementing automated tests and improving application quality.

---

## Potential Roadmap

The following enhancements can extend the application's functionality:

| Enhancement | Engineering Value |
|---|---|
| Advanced Contact Search | Faster contact retrieval |
| Pagination & Sorting | Efficient data presentation |
| Profile Image Upload | Richer contact profiles |
| Email Verification | Stronger account verification |
| Password Recovery | Improved account management |
| REST API Layer | External application integration |
| Docker Deployment | Consistent deployment environments |
| CI/CD Pipeline | Automated build and delivery |
| Centralized Logging | Improved troubleshooting |
| Automated Integration Tests | Improved application reliability |

---

## Key Learning Outcomes

Through this implementation, the project demonstrates practical experience with:

- Full-stack Java application development.
- Spring Boot application architecture.
- Spring Security integration.
- Authentication and access management.
- Relational database integration.
- ORM and persistence management.
- MVC-based web development.
- Thymeleaf server-side rendering.
- Maven dependency management.
- Enterprise-oriented application structuring.
