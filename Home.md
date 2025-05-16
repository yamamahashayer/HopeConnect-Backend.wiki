
# Welcome to HopeConnect Project Wiki!
## Overview
HopeConnect is a RESTful API platform designed to support orphaned children in Gaza. 
The system provides a secure and transparent way for donors, sponsors, and volunteers 
to support children and orphanages in need.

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
