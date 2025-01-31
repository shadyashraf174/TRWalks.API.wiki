This section covers the essential steps for securing an [ASP.NET](http://asp.net/) Core Web API using JWT (JSON Web Tokens) for authentication and authorization. We will walk through the integration of the `TokenRepository`, setting up role-based authorization, and adding token authorization to Swagger for API testing.

### **Key Sections**

1. [[Inject TokenRepository and Create Token]]

This section explains how to inject the `TokenRepository` service into your API. The `TokenRepository` will handle token creation and management, allowing the system to generate secure JWT tokens for authenticated users. This token will be used for verifying the user’s identity on subsequent API requests. You will learn how to set up the token creation process and inject the repository into the necessary services.

2. [[Role Based Authorization]]

Here, we cover the implementation of role-based authorization within the [ASP.NET](http://asp.net/) Core API. Role-based authorization allows you to assign roles (such as Admin, User, etc.) to users and control access to specific API endpoints based on their assigned roles. We will demonstrate how to set up policies for user roles and secure API routes accordingly, ensuring that only users with the correct permissions can access certain resources or perform specific actions.

3. [[Add Authorization To Swagger]]

In this section, we will add JWT token-based authentication to Swagger, enabling secure API testing directly from the Swagger UI. By configuring Swagger to accept JWT tokens, users can authenticate their requests and interact with protected API routes. This allows developers and testers to simulate real-world usage of the API while ensuring proper authorization for secured endpoints.

### **Outcome**

By following this guide, you will:

- Inject the `TokenRepository` and generate secure JWT tokens for TRWalks.
- Implement role-based authorization to control access to API resources.
- Configure Swagger to support JWT token-based authentication, enabling secure API testing and validation.