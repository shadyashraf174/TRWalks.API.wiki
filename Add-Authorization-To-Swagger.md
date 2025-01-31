# Adding Authorization to Swagger in [ASP.NET](http://asp.net/) Core

This explains how to configure Swagger to include authorization headers for authenticated and authorized API calls, removing the need to use tools like Postman.

---

## Step 1: Update `Program.cs`

1. Open the `Program.cs` file in your [ASP.NET](http://asp.net/) Core project.
2. Locate the `AddSwaggerGen` method.
3. Modify it to include options for authorization headers by using the following code:

```
services.AddSwaggerGen(options =>
{
    // Add Swagger Documentation Info
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "TR Walks API",
        Version = "v1"
    });

    // Add Security Definition
    options.AddSecurityDefinition(JwtBearerDefaults.AuthenticationScheme, new OpenApiSecurityScheme
    {
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = JwtBearerDefaults.AuthenticationScheme
    });

    // Add Security Requirement
    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = JwtBearerDefaults.AuthenticationScheme
                },
                Scheme = "OAuth2",
                Name = JwtBearerDefaults.AuthenticationScheme,
                In = ParameterLocation.Header
            },
            new List<string>()
        }
    });
});
```

---

## Step 2: Run the Application

1. Start your [ASP.NET](http://asp.net/) Core application.
2. Open the Swagger UI (usually located at [`https://localhost](https://localhost/):/swagger`).

---

## Step 3: Use Authorization in Swagger

1. Authenticate and obtain a token (JWT) using your API's authentication endpoint.
2. In the Swagger UI:
    - Click the **Authorize** button.
    - Enter the token in the following format:
        
        ```
        Bearer <your-token>
        ```
        
3. Execute requests:
    - Select an endpoint (e.g., `Get All Regions`).
    - Click **Try it out**.
    - Make the request.
4. Swagger will send the authorization header automatically, including the bearer token, in the request.

---

## Example Request in Swagger

When you use Swagger for an authorized endpoint, the request will include the following:

- **Authorization Header:**
    
    ```
    Authorization: Bearer <your-token>
    ```
    
- **Response:**
    - If the token is valid, you'll receive a `200 OK` response with the requested data.
    - If the token is missing or invalid, you'll receive a `401 Unauthorized` response.

---

## Notes

- The authorization setup in Swagger is a one-time configuration.
- To test with different tokens, use the **Logout** button in Swagger to clear the current authorization header, and then re-authorize with a new token.
- This setup mirrors how Postman handles authorization headers but integrates it directly within Swagger for convenience.