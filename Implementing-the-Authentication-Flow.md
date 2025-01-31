# JWT Authentication Flow in [ASP.NET](http://asp.net/) Core Web API

## Introduction

In this section, we will discuss the **JWT (JSON Web Token)** authentication method, a popular and secure way to handle user authentication in a web API. We will explore how the JWT authentication flow works and how it ensures secure communication between clients and the API.

---

## What is JWT?

**JWT (JSON Web Token)** is an open standard (RFC 7519) that defines a compact, self-contained method for securely transmitting information between parties as a JSON object. It allows the verification of the sender's authenticity and ensures that the data has not been tampered with during transmission.

- **Structure of JWT**: A JWT typically consists of three parts:
    1. **Header**: Contains information about how the token is signed (e.g., using HMAC SHA256 or RSA).
    2. **Payload**: Contains the claims or data, such as the user’s identity or permissions.
    3. **Signature**: Used to verify that the sender of the JWT is who it says it is and to ensure that the message wasn’t changed along the way.

---

## Authentication Flow

1. **User Login**:
    - The user accesses a website that wants to interact with an API.
    - The user enters their **username** and **password** into a login form on the website.
2. **Sending Credentials to the API**:
    - The website sends the login information (username and password) to the API for verification.
3. **Generating JWT Token**:
    - The API checks the provided credentials (username and password).
    - If the credentials are valid, the API generates a **JWT token** for the user.
4. **Using JWT Token for API Requests**:
    - The website then uses the JWT token as a form of authentication in subsequent **HTTP requests** to the API.
    - The token is included in the **Authorization header** of each API request, typically prefixed with "Bearer".
5. **Token Validation**:
    - When the API receives a request, it verifies the JWT token.
    - If the token is valid, the API grants access to the requested resources and sends the data back to the website.
6. **Invalid or Missing JWT**:
    - If the website does not send a JWT token or if the token is invalid, the API denies the request and does not return any data.

---

## Key Points of JWT Authentication Flow:

- **Secure Communication**: JWT tokens provide a secure way to authenticate users without having to constantly transmit sensitive information like passwords.
- **Self-contained**: The JWT token contains all the necessary information to authenticate the user, reducing the need for the server to store session data.
- **Stateless Authentication**: Since the JWT token holds the user’s information, there is no need for the server to maintain a session, making the application stateless.

---

## Conclusion

The JWT authentication flow provides a secure and scalable solution for authenticating users and managing access to API resources. The process involves verifying user credentials, generating a JWT token, and using that token for secure communication between the website and the API.