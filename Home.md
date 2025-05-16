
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

## 📊 Why Spring Boot?
- **Rapid Development**: Minimized setup time with auto-configuration.
- **Security**: Built-in support for JWT and role-based access control.
- **Scalability**: Easily scalable for large applications.
- **Flexibility**: Supports a wide range of Spring libraries.
- **Community Support**: Extensive documentation and active community.

---
##  UML Diagram
![UML Diagram]
[database1.pdf](https://github.com/user-attachments/files/20240962/database1.pdf)

- The UML diagram visually represents the relationships between the different components in the system.

---

##  API Documentation
### [Base URL]: (https://documenter.getpostman.com/view/42761338/2sB2qWG4BW#intro)

## 📁 Project Structure
The following image represents the file structure of the HopeConnect project:


##  Demo
You can try the HopeConnect API using Postman with the following collection:
- [Postman Collection Link](https://your-postman-collection-link.com)

### How to Test:
1. **Register a New User**:
   - Access the registration endpoint and create a new user (Donor, Sponsor, Volunteer, or Admin).

2. **Login to Obtain JWT Token**:
   - Use the login endpoint to authenticate and receive a JWT token.

3. **Access Protected Endpoints**:
   - Use the JWT token to access secure endpoints (orphan management, donations, volunteer activities).

