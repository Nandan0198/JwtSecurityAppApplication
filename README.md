# 🔐 JWT Security Application (Spring Boot)

## 📌 Project Overview

This project demonstrates the implementation of **JWT (JSON Web Token) based authentication and authorization** using Spring Boot and Spring Security. It provides secure REST APIs with role-based access control and stateless authentication.

---

## 🚀 Features

* User authentication using username and password
* JWT token generation upon successful login
* Stateless authentication using Bearer token
* Secure REST APIs with Spring Security
* Role-based access control (User/Admin)
* API testing using Postman

---

## 🛠️ Tech Stack

* Java 17+
* Spring Boot 3.x
* Spring Security
* JWT (io.jsonwebtoken)
* Maven
* Postman

---

## 📂 Project Structure

```
src/main/java/org/example/
│
├── JwtSecurityAppApplication.java   # Main class
├── AuthController.java             # Login API
├── TestController.java             # Protected endpoints
├── SecurityConfig.java             # Security configuration
├── JwtFilter.java                  # JWT validation filter
├── JwtUtil.java                    # Token generation & validation
├── LoginRequest.java               # Request model
```

---

## 🔑 API Endpoints

### 🔐 1. Login API

```
POST /auth/login
```

**Request Body:**

```json
{
  "username": "Nandan",
  "password": "23bet10075"
}
```

**Response:**

```
JWT Token
```

---

### 🔒 2. Test API (Protected)

```
GET /test
```

**Header:**

```
Authorization: Bearer <token>
```

**Response:**

```
JWT Working!
```

---

### 👑 3. Admin API

```
GET /admin
```

**Header:**

```
Authorization: Bearer <token>
```

**Response:**

```
Admin Access Granted
```

---

## ⚙️ Setup & Run

1. Clone the repository:

```
git clone <your-repo-link>
```

2. Navigate to project:

```
cd jwt-security-app
```

3. Build the project:

```
mvn clean install
```

4. Run the application:

```
mvn spring-boot:run
```

5. Open Postman and test APIs:

```
http://localhost:8080
```

---

## 🧪 Testing Flow

1. Login → Get JWT Token
2. Copy Token
3. Add Header:

```
Authorization: Bearer <token>
```

4. Access protected endpoints

---

## 🎯 Learning Outcomes

* Implemented JWT-based authentication
* Understood stateless security mechanism
* Applied role-based authorization
* Secured REST APIs using Spring Security
* Tested APIs using Postman

---

## 📌 Conclusion

This project successfully demonstrates how to secure REST APIs using JWT authentication in Spring Boot. It provides a strong foundation for building secure, scalable, and production-ready backend systems.

---

## 👨‍💻 Author

**Nandan Kumar**
