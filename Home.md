
# Welcome to HopeConnect Project Wiki!
##  Overview
HopeConnect is a RESTful API platform designed to support orphaned children in Gaza. 
The system uses Spring Boot to provide secure and efficient management for donations, volunteers, and orphanage services.

---
##  System Requirements
- **Java 17 or higher (OpenJDK 17)**.
- **MySQL 8.0 or higher (Database)**.
- **Postman (Version: 10.13.0)** for API testing.
- **IntelliJ IDEA (Version: 2022.3.2)** for development (recommended).
- **Maven (Version: 3.8.6)** for project management.

##  Technologies and Versions
- **Java**: 17 (OpenJDK 17)
- **Spring Boot**: 2.7.3 (Core framework)
- **Spring MVC**: 5.3.20 (REST Controllers)
- **Spring Security**: 5.7.3 (Authentication with JWT)
- **JWT (JSON Web Token)**: 0.11.5 (Secure authentication)
- **Spring Data JPA**: 2.7.3 (Database access)
- **MySQL**: 8.0.29 (Database)
- **Maven**: 3.8.6 (Build tool)
- **Postman**: 10.13.0 (API testing)
- **IntelliJ IDEA**: 2022.3.2 (IDE)

##  Project Architecture - Layered Architecture
HopeConnect follows a **Layered Architecture** for clear separation of concerns:

###  Layered Structure:
- **Presentation Layer (Controllers)**:
  - Manages user requests and responses (REST API).
  - Technologies: Spring MVC (REST Controllers).

- **Business Logic Layer (Services)**:
  - Manages the main logic of the system (orphan management, donations, etc.).
  - Technologies: Spring Services, Java Classes.

- **Data Access Layer (Repositories)**:
  - Manages database interactions (CRUD operations).
  - Technologies: Spring Data JPA, MySQL.

- **Security Layer (Authentication & Authorization)**:
  - Manages secure access using JWT (JSON Web Tokens).
  - Technologies: Spring Security, JWT.

---

## Why Spring Boot?
- **Rapid Development**: Minimized setup time with auto-configuration.
- **Security**: Built-in support for JWT and role-based access control.
- **Scalability**: Easily scalable for large applications.
- **Flexibility**: Supports a wide range of Spring libraries.
- **Community Support**: Extensive documentation and active community.

---
##  UML Diagram
     
 -  [database1.pdf](https://github.com/user-attachments/files/20240962/database1.pdf)

- The UML diagram visually represents the relationships between the different components in the system.

---

##  API Documentation
The API is fully documented using Postman. You can access the API documentation by navigating to [API documentation](https://documenter.getpostman.com/view/42761338/2sB2qWG4BW#intro) once the backend is running. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.


---
## Project Structure
![HopeConnect_Project_Structure](https://github.com/user-attachments/assets/90ff20da-42af-4045-8a9c-cfd0fc127798)

> ## Root Directory:
> - `pom.xml`: Project dependencies and configurations (Maven).
> - `.gitignore`: Specifies ignored files for Git.
> - `README.md`: Project overview and instructions.
> - `.idea`, `.mvn`, `mvnw`, `mvnw.cmd`: IDE and Maven wrapper configurations.
> ## src/main/java/com/example/HopeConnect:
> - `Config`: Configuration classes (security, JWT, settings).
> - `Controllers`: REST controllers handling HTTP requests (User, Orphanage, Donation).
> - `DTO`: Data Transfer Objects for secure data exchange.
> - `Enums`: Enumeration classes for constants (UserRoles).
> - `Errors`: Custom exception handling classes.
> - `Models`: Entity classes representing database tables (User, Orphan, Donation).
> - `Repositories`: Data access interfaces (CRUD operations with Spring Data JPA).
> - `Services`: Business logic classes (UserService, DonationService).
> - `HopeConnectApplication`: Main entry point for the application.
> ##  src/main/resources:
> - `application.properties`: Configuration file (database, server, security).
> ##  target Directory:
> - Maven build directory (compiled code, build artifacts).
> ##  Structure Benefits:
> - Modular, maintainable, and scalable.
> - Clear separation of concerns (Controllers, Services, Repositories).

---
##  Demo
You can try the HopeConnect API using Postman with the following collection:
- [Postman Collection Link](https://your-postman-collection-link.com)
---
