# Implementing JWT Token Creation and Authentication in [ASP.NET](http://asp.net/) Core

This outlines the steps involved in creating, configuring, and testing JWT token-based authentication in an [ASP.NET](http://asp.net/) Core application. Additionally, it demonstrates how to integrate these tokens into your application's controllers and test them using tools like Postman.

---

## Step 1: Creating and Injecting the Token Repository

1. **Interface and Implementation**:
    - An interface for the token repository and its implementation are created to generate JWT tokens.
    - The `CreateJWTToken` method returns a string representation of the JWT token.
2. **Injecting the Token Repository**:
    - Open `Program.cs` in the Solution Explorer.
    - Register the token repository by adding the following line:
        
        ```
        builder.Services.AddScoped<ITokenRepository, TokenRepository>();
        ```
        
    - This ensures that the `ITokenRepository` interface is injected wherever needed with its implementation.
3. **Using the Token Repository in Controllers**:
    - Inject `ITokenRepository` into the desired controller through the constructor.
    - Create a private readonly field for the repository to access its methods.

---

## Step 2: Generating the JWT Token

1. **Dependencies for Token Creation**:
    - Use the `UserManager` class to fetch the user object and their roles.
    - Example code for fetching roles:
        
        ```
        var roles = await userManager.GetRolesAsync(user);
        ```
        
2. **Creating the JWT Token**:
    - Pass the user object and roles list to the `CreateJWTToken` method.
    - Ensure roles are not null before proceeding:
        
        ```
        if (roles != null)
        {
            var jwtToken = tokenRepository.CreateJWTToken(user, roles.ToList());
        }
        ```
        
3. **Returning the Token**:
    - Create a `LoginResponseDTO` class in the `Models` folder to encapsulate the token and other information.
        
        ```
        public class LoginResponseDTO
        {
            public string JwtToken { get; set; }
        }
        ```
        
    - Populate the DTO with the generated token and return it as the response:
        
        ```
        var response = new LoginResponseDTO { JwtToken = jwtToken };
        return Ok(response);
        ```
        

---

## Step 3: Testing the JWT Token

1. **Run the Application**:
    - Test the login method by providing a registered user’s credentials (e.g., email and password).
    - Upon success, a 200 OK response is returned with the JWT token.
2. **Using Postman for API Testing**:
    - Copy the generated token and use it for authentication when accessing secured endpoints.
    - Example steps:
        - Create a new request in Postman.
        - Add the `Authorization` header with the value:
            
            ```
            Bearer <JWT_TOKEN>
            ```
            
        - Send the request to a protected endpoint.
3. **Invalid Token Scenarios**:
    - Sending a malformed or expired token results in a `401 Unauthorized` response.

---

## Step 4: Securing the Controller

1. **Applying the `[Authorize]` Attribute**:
    - Decorate the controller or specific actions with the `[Authorize]` attribute to enforce authentication.
    - Example:
        
        ```
        [Authorize]
        public class RegionsController : ControllerBase
        {
            // Action methods
        }
        ```
        
2. **Testing Access Control**:
    - Verify that unauthenticated requests or requests with invalid tokens are denied access with a `401 Unauthorized` response.