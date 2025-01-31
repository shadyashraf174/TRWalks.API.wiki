# Setting Up Authentication in an Application

This section covers the steps for setting up authentication using JWT tokens in an application.

---

### **NuGet Packages Installation**

To begin, you will need to install several NuGet packages. Follow these steps:

1. **Microsoft.AspNetCore.Authentication.JwtBearer**
    - Right-click on *Dependencies* in your project and select *Manage NuGet Packages*.
    - In the *Browse* section, search for **Microsoft.AspNetCore.Authentication.JwtBearer** and install the latest version.
2. **Microsoft.IdentityModel.Tokens**
    - Repeat the steps and search for **Microsoft.IdentityModel.Tokens**, then install it.
3. **System.IdentityModel.Tokens.Jwt**
    - Search for **System.IdentityModel.Tokens.Jwt** and install it.
4. **Microsoft.AspNetCore.Identity.EntityFrameworkCore**
    - Finally, search for **Microsoft.AspNetCore.Identity.EntityFrameworkCore** and install it.

After installation, you will have the necessary packages for working with JWT authentication.

---

### **JWT Settings in `appsettings.json`**

Next, add the JWT configuration in your *appsettings.json* file. Here’s how to set it up:

1. Create an object named `JWT` after the connection strings section.
2. Add the following properties inside the `JWT` object:
    - **Key**: The secret key used to sign the JWT tokens. Create a secure string of random characters (mix of lowercase and uppercase alphabets, numbers).
    - **Issuer**: The application URL. This can be found by right-clicking on your project, selecting *Properties*, and finding the *App URLs* under the *Debug* section.
    - **Audience**: For now, set this to the same value as the issuer.

Example:

```
"JWT": {
  "Key": "your_random_secure_key_here",
  "Issuer": "https://localhost:5001",
  "Audience": "https://localhost:5001"
}

```

---

### **Adding Authentication in `Program.cs`**

Now, configure authentication in the *Program.cs* file:

1. Add the following code to register authentication in the services collection:

```
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["JWT:Issuer"],
            ValidAudience = builder.Configuration["JWT:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(builder.Configuration["JWT:Key"]))
        };
    });

```

1. In the above code:
    - **ValidateIssuer** and **ValidateAudience** ensure that the token is from a valid issuer and audience.
    - **ValidateLifetime** checks if the token is expired.
    - **IssuerSigningKey** is the key used to validate the JWT signature.

---

### **Adding Authentication Middleware**

Finally, add the authentication middleware before the authorization middleware in the pipeline:

```
app.UseAuthentication(); // Add this line before UseAuthorization
app.UseAuthorization();

```

This step ensures that authentication is checked before authorization.

---

### **Conclusion**

By following these steps, authentication is set up in your application.