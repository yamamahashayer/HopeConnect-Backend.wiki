
# Getting Started with HopeConnect

## Prerequisites
Before you begin, ensure you have the following installed on your system:
- Java 17 (OpenJDK 17 or higher).
- MySQL 8.0 or higher.
- Maven (Version: 3.8.6).
- IntelliJ IDEA (Version: 2022.3.2) or any other IDE.
- Postman (Version: 10.13.0) for API testing.

---

## Installation and Setup

### 1. Clone the Repository
- Use Git to clone the project repository:
  ```bash
  git clone https://github.com/your-username/HopeConnect-Backend.git
  cd HopeConnect-Backend
  ```

### 2. Configure MySQL Database
- Create a new database in MySQL named `advancesoft1`:
  ```sql
  CREATE DATABASE advancesoft1;
  ```

- Open `src/main/resources/application.properties` and configure database credentials using environment variables:
  ```properties
  spring.datasource.url=jdbc:mysql://localhost:3306/advancesoft1
  spring.datasource.username=${DB_USERNAME}
  spring.datasource.password=${DB_PASSWORD}
  spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
  ```

### 3. JWT Configuration (Security Settings)
- Ensure JWT is configured securely using environment variables:
  ```properties
  jwt.secret=${JWT_SECRET}
  jwt.expiration=${JWT_EXPIRATION}
  ```

### 4. Email Configuration (Gmail SMTP)
- Secure email credentials using environment variables:
  ```properties
  spring.mail.host=smtp.gmail.com
  spring.mail.port=587
  spring.mail.username=${EMAIL_USERNAME}
  spring.mail.password=${EMAIL_PASSWORD}
  spring.mail.protocol=smtp
  spring.mail.smtp.auth=true
  spring.mail.smtp.starttls.enable=true
  ```

### 5. Stripe and SendGrid Configuration
- Secure API keys using environment variables:
  ```properties
  stripe.secret.key=${STRIPE_SECRET_KEY}
  stripe.publishable.key=${STRIPE_PUBLISHABLE_KEY}
  sendgrid.api.key=${SENDGRID_API_KEY}
  ```

### 6. Set Server Port
- The application is configured to run on port `8090`:
  ```properties
  server.port=8090
  ```

### 7. Setting Up Environment Variables (Windows/Linux)
- Create a `.env` file in your project root (not committed to Git):
  ```env
  DB_USERNAME=root
  DB_PASSWORD=your_password_here
  JWT_SECRET=your_jwt_secret_here
  JWT_EXPIRATION=3600000
  EMAIL_USERNAME=your_email@gmail.com
  EMAIL_PASSWORD=your_email_password
  STRIPE_SECRET_KEY=sk_test_your_stripe_secret
  STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable
  SENDGRID_API_KEY=your_sendgrid_api_key
  ```

- Make sure to load these variables in your IDE (IntelliJ IDEA) or your server environment.

### 8. Build and Run the Application
- Use Maven to build and run the application:
  ```bash
  mvn clean install
  mvn spring-boot:run
  ```

- The application should now be running on `http://localhost:8090`.

---

## Accessing the API
- Base URL: `http://localhost:8090/api/v1`

### Sample API Endpoints
- **User Registration:** `POST /api/v1/auth/register`
- **User Login:** `POST /api/v1/auth/login`
- **View Orphanages:** `GET /api/v1/orphanages`
- **Make a Donation:** `POST /api/v1/donations`

---

## Testing with Postman
- We have a ready-to-use Postman collection for API testing.
- [Postman Collection Link](https://your-postman-collection-link.com)
- Follow these steps to test:
  1. Register a new user.
  2. Login and obtain the JWT token.
  3. Use the token to access protected endpoints.

---

## Common Issues and Troubleshooting

### Database Connection Error
- Make sure MySQL is running and the credentials match the settings above.
- Ensure the database `advancesoft1` exists in MySQL.

### JWT Authentication Error
- Make sure the JWT secret is correctly set in the environment variables.
- Ensure the token has not expired.

### API Not Responding
- Make sure the application is running using `mvn spring-boot:run`.
- Check if the server is running on `http://localhost:8090`.

### Error Logs
- All errors are logged in the console for easy debugging.

---

## Need Help?
- Refer to the [API Documentation (Postman)](https://documenter.getpostman.com/view/42761338/2sB2qWG4BW#intro).
- Contact the project maintainers for support.
