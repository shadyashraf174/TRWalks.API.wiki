# Injecting Identity into the Solution for Authentication

In this section, we will set up **Identity** in our solution to handle user authentication. We will configure **[ASP.NET](http://asp.net/) Core Identity** to manage users and roles, and then configure **JWT** (JSON Web Token) authentication. The setup includes configuring password policies and injecting necessary services into the application.

---

## **Steps to Inject Identity**

1. **Open `Program.cs` File**
    - Navigate to the `Program.cs` file where we will configure the services for Identity.
2. **Add Identity Core Service**
    - In the `Program.cs` file, inside the `builder.Services` method, we add **Identity Core** by calling the `AddIdentityCore` method. This method takes the `IdentityUser` type (the default user type for Identity).
        
        ```
        builder.Services.AddIdentityCore<IdentityUser>()
        
        ```
        
3. **Add Roles**
    - We also need to add roles by calling the `AddRoles` method, which takes the `IdentityRole` type.
        
        ```
        builder.Services.AddRoles<IdentityRole>()
        
        ```
        
4. **Add Token Provider**
    - Next, we set up a **token provider** using the `AddTokenProvider` method, specifying the type `DataProtectorTokenProvider<IdentityUser>`. This helps in managing token generation for operations like password reset.
        
        ```
        builder.Services.AddTokenProvider<DataProtectorTokenProvider<IdentityUser>>("Default");
        
        ```
        
5. **Add Entity Framework Store**
    - After setting up the identity services, configure the **Entity Framework store** to use the TRWalk`AuthDbContext` for identity. This ensures that identity-related data is stored in the database we set up earlier.
        
        ```
        builder.Services.AddEntityFrameworkStores<TRWalkAuthDbContext>();
        
        ```
        
6. **Add Default Token Providers**
    - The next step is to add default token providers used for token-based operations like password resets or email changes.
        
        ```
        builder.Services.AddDefaultTokenProviders();
        
        ```
        
7. **Configure Identity Options**
    - We also configure **identity options** for password management, such as password strength and other requirements.
    - The following settings control password policy options:
        - **Require Digit**: We disable the requirement for a digit.
        - **Require Lowercase**: We disable the requirement for a lowercase character.
        - **Require Non-alphanumeric**: We disable the requirement for non-alphanumeric characters.
        - **Require Uppercase**: We disable the requirement for uppercase characters.
        - **Required Length**: We set a minimum length of 6 characters for passwords.
        - **Require Unique Character**: We require at least one unique character.
        
        Example configuration for password options:
        
        ```
        builder.Services.Configure<IdentityOptions>(options =>
        {
            options.Password.RequireDigit = false;
            options.Password.RequireLowercase = false;
            options.Password.RequireNonAlphanumeric = false;
            options.Password.RequireUppercase = false;
            options.Password.RequiredLength = 6;
            options.Password.RequireUniqueChars = 1;
        });
        
        ```
        

---

## **Conclusion**

We have successfully set up **[ASP.NET](http://asp.net/) Core Identity** in our solution, configuring necessary services like roles, token providers, and identity options. This setup allows us to handle user authentication and authorization in our application.