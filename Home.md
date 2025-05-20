
# Welcome to HopeConnect Project Wiki

## Overview
HopeConnect is a RESTful API platform designed to support orphaned children in Gaza. 
The system provides secure and efficient management for donations, volunteers, and orphanage services.


## Project Architecture - Layered Structure
HopeConnect follows a layered architecture for clear separation of concerns:

- Presentation Layer (Controllers):
  - Manages user requests and responses (REST API).
  - Technologies: Spring MVC (REST Controllers).

- Business Logic Layer (Services):
  - Manages the main logic of the system (orphan management, donations, etc.).
  - Technologies: Spring Services, Java Classes.

- Data Access Layer (Repositories):
  - Manages database interactions (CRUD operations).
  - Technologies: Spring Data JPA, MySQL.

- Security Layer (Authentication & Authorization):
  - Manages secure access using JWT (JSON Web Tokens).
  - Technologies: Spring Security, JWT.


## Why Spring Boot?  
Spring Boot was chosen for the HopeConnect project due to its efficiency, security, and flexibility, which are crucial for developing a scalable and 
  maintainable system.

*  Rapid Development  
Spring Boot's Auto-Configuration minimizes setup time, allowing quick development without extensive configuration.

* Security  
Integrated support for JWT (JSON Web Token) and Spring Security ensures secure authentication and role-based access control.

* Scalability  
Supports multiple user roles (Admin, Donor, Volunteer, Orphanage Manager) and can be easily expanded with new features.

* Flexibility  
Seamlessly integrates with Spring libraries: Spring MVC for RESTful controllers, Spring Data JPA for database management, and Spring Security for authentication.

* Embedded Server  
Uses an Embedded Tomcat Server, eliminating the need for an external server setup.

* Dependency Management  
Automatically manages dependencies using Spring Boot Starters, ensuring compatibility and reducing configuration errors.

---


## System Requirements
- Java 17 or higher (OpenJDK 17).
- MySQL 8.0 or higher (Database).
- Postman (Version: 10.13.0) for API testing.
- IntelliJ IDEA (Version: 2022.3.2) for development (recommended).
- Maven (Version: 3.8.6) for project management.

## Technologies and Versions
- Java: 17 (OpenJDK 17)
- Spring Boot: 2.7.3 (Core framework)
- Spring MVC: 5.3.20 (REST Controllers)
- Spring Security: 5.7.3 (Authentication with JWT)
- JWT (JSON Web Token): 0.11.5 (Secure authentication)
- Spring Data JPA: 2.7.3 (Database access)
- MySQL: 8.0.29 (Database)
- Maven: 3.8.6 (Build tool)
- Postman: 10.13.0 (API testing)
- IntelliJ IDEA: 2022.3.2 (IDE)
## UML Diagram
- The UML diagram visually represents the relationships between the different components in the system.
![databasefinel](https://github.com/user-attachments/assets/f9a9d04b-bf6d-482d-ad07-876dd9e04f32)


## API Documentation
The API is fully documented using Postman. You can access the API documentation by navigating to the following link:
- [API Documentation (Postman)](https://documenter.getpostman.com/view/42761338/2sB2qWG4BW#intro)


##  Project Structure
![Screenshot (2132)](https://github.com/user-attachments/assets/1ef10764-ae59-4ec8-b074-1571e8d6630c)


- **Root Directory:**
  - `pom.xml`: Project dependencies and configurations (Maven).
  - `.gitignore`: Specifies ignored files for Git.
  - `README.md`: Project overview and instructions.
  - `.idea`, `.mvn`, `mvnw`, `mvnw.cmd`: IDE (IntelliJ IDEA) - Version: **2022.3.2**, and Maven Wrapper.

- **src/main/java/com/example/HopeConnect:**
  - `Config`: Configuration classes (security, JWT settings).
  - `Controllers`: REST controllers for managing HTTP requests (Spring MVC **5.3.20**).
  - `DTO`: Data Transfer Objects for secure data exchange.
  - `Enums`: Enumeration classes for constants (UserRoles).
  - `Errors`: Custom exception handling classes.
  - `Models`: Entity classes (User, Orphan, Donation).
  - `Repositories`: Data access interfaces (CRUD operations with Spring Data JPA **2.7.3**).
  - `Services`: Business logic classes (UserService, DonationService).
  - `HopeConnectApplication`: Main entry point for the application.

- **src/main/resources:**
  - `application.properties`: Configuration file (database, server, security).

- **target Directory:**
  - Maven build directory (compiled code, build artifacts).

- **Structure Benefits:**
  - Modular, maintainable, and scalable.
  - Clear separation of concerns (Controllers, Services, Repositories).

---
## Demo
You can try the HopeConnect API using Postman with the following collection:
- [Postman Collection Link](https://drive.google.com/file/d/1b9z1SzmApUdtk1tu1aBtmSPo8eNMBAMk/view)
