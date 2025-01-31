# Login Functionality

In this Section, we built the login functionality for our application. This functionality enables users to log in using their username and password, validates their credentials, and lays the groundwork for generating a token for authenticated users.

---

## Overview

The login process involves the following steps:

1. Accepting user credentials (username and password).
2. Validating the user’s credentials against the database.
3. Returning a response based on the validation outcome.

---

## Endpoint Definition

The login functionality is implemented as an HTTP POST method with the following details:

- **Endpoint**: `/api/auth/login`
- **Attributes**:
    - `[HttpPost]`
    - `[Route("login")]`

---

### Method Signature

```
public async Task<IActionResult> Login([FromBody] LoginRequestDTO loginRequest)
```

### LoginRequestDTO

A `LoginRequestDTO` class is created to encapsulate the username and password inputs from the user. This class is added to the `DTO` folder.

### **LoginRequestDTO Definition**

```
public class LoginRequestDTO
{
    [Required]
    [DataType(DataType.EmailAddress)]
    public string Username { get; set; }

    [Required]
    [DataType(DataType.Password)]
    public string Password { get; set; }
}
```

---

## Implementation Steps

1. **Retrieve the User by Email**
    
    ```
    var user = await _userManager.FindByEmailAsync(loginRequest.Username);
    ```
    
    - The `FindByEmailAsync` method checks if a user with the specified email exists in the database.
    - If the user does not exist, the method returns a bad request response.
2. **Validate the Password**
    
    ```
    var isPasswordValid = await _userManager.CheckPasswordAsync(user, loginRequest.Password);
    ```
    
    - This method verifies the provided password against the stored hash in the database.
    - If the password is invalid, the method returns a bad request response.
3. **Successful Validation**
    - On successful validation of both email and password, the application prepares to generate a token. Token generation is implemented in a subsequent lecture.
4. **Error Handling**
    - If the user is not found or the password is incorrect, a `400 Bad Request` response is returned with a message such as:
        - “Username or password is incorrect.”

---

## Testing the Login Endpoint

### Validating with Incorrect Credentials

1. Provide a valid username but an incorrect password.
2. Execute the endpoint and verify that:
    - Response Code: `400 Bad Request`
    - Response Message: "Username or password is incorrect."

### Validating with Correct Credentials

1. Provide both a valid username and password.
2. Execute the endpoint and verify that:
    - Response Code: `200 OK`

At this stage, no token is returned since token generation will be implemented later.

---

This functionality will complete the authentication process, allowing users to securely access protected resources in the application.