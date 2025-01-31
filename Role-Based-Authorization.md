# Role-Based Authorization in Web API

Role-based authorization allows developers to manage user access to specific resources based on their roles. In this guide, we will cover how to implement role-based authorization in a Web API using JWT tokens and the `Authorize` attribute.

## Overview of Role-Based Authorization

Authorization ensures that authenticated users have the necessary permissions to access specific resources. For example, in our implementation:

1. **Reader Role**: Can access resources for reading purposes (e.g., `GET` requests).
2. **Writer Role**: Can create, update, and delete resources (e.g., `POST`, `PUT`, `DELETE` requests).

By defining roles for specific methods, we can restrict access based on the user's permissions.

---

## Implementation Steps

### 1. Applying the `Authorize` Attribute

The `Authorize` attribute can be applied at both the controller and method levels. For role-based authorization, apply the attribute to individual action methods and specify the roles allowed to access them.

Example:

```
[Authorize(Roles = "Reader")]
public IActionResult GetAll() { ... }

[Authorize(Roles = "Writer")]
public IActionResult Create() { ... }
```

### 2. Testing Authorization with JWT Tokens

### **Generating JWT Tokens for Different Roles**

Use the login endpoint to generate a JWT token for a user. For example, logging in as a "Reader":

- **Email**: `reader@nzworks.com`
- **Password**: `Reader@123`

Save the generated token for subsequent API requests.

### **Using Postman for Testing**

1. **GET Request with Reader Token**:
    - Add `Authorization` header: `Bearer <Reader_Token>`
    - Access methods restricted to the "Reader" role, such as `GET` endpoints.
2. **DELETE Request with Reader Token**:
    - Attempt to access methods restricted to the "Writer" role using a "Reader" token.
    - Expect a `403 Forbidden` response, indicating the user is authenticated but not authorized.
3. **DELETE Request with Writer Token**:
    - Use a "Writer" token and access methods restricted to the "Writer" role, such as `DELETE` endpoints.
    - Expect a `200 OK` response if successful.

---

### 3. Combining Roles for Access

To allow multiple roles access to a method, specify roles as a comma-separated list:

```
[Authorize(Roles = "Reader,Writer")]
public IActionResult Delete() { ... }
```

Now, both "Reader" and "Writer" roles can access the `DELETE` method.

---

## Example Scenarios

### Testing Role-Specific Access

### **Scenario 1: Reader Access**

- Token: Reader token
- Attempt: Access `DELETE` method
- Result: `403 Forbidden`

### **Scenario 2: Writer Access**

- Token: Writer token
- Attempt: Access `DELETE` method
- Result: `200 OK`

### **Scenario 3: Combined Role Access**

- Method modified to allow both "Reader" and "Writer" roles.
- Token: Reader token
- Attempt: Access `DELETE` method
- Result: `200 OK`

---

## Key Learnings

1. **Authentication vs. Authorization**:
    - Authentication ensures the user is who they claim to be.
    - Authorization ensures the user has permission to access a resource.
2. **Role-Based Attribute Usage**:
    - Applying roles directly to methods provides granular control over resource access.
3. **Testing Authorization**:
    - Use tools like Postman to validate role-based access using JWT tokens.

---

## Conclusion

Role-based authorization is a critical feature for securing APIs. By defining roles and applying them to specific methods, you can ensure only authorized users access your resources. This guide demonstrated how to implement and test role-based authorization using JWT tokens and the `Authorize` attribute.