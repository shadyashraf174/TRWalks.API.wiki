# Token Creation Using JWT in [ASP.NET](http://asp.net/) Core

### **Overview**

This guide covers the implementation of JWT token creation in an [ASP.NET](http://asp.net/) Core application. The process involves creating a repository method to handle token generation, ensuring clean and maintainable controller code.

---

### Steps to Create JWT Tokens

### **1. Create the Interface**

1. Open the `Solution Explorer` and expand the `Repositories` folder.
2. Add a new interface named `ITokenRepository.cs`.
3. Define the method:
    
    ```
    public interface ITokenRepository
    {
        string CreateJwtToken(IdentityUser user, List<string> roles);
    }
    ```
    
    - The method takes an `IdentityUser` object and a list of roles.
    - Returns a `string` containing the token.

---

### **2. Create the Implementation**

1. Add a new class `TokenRepository.cs` in the `Repositories` folder.
2. Implement the `ITokenRepository` interface:
    
    ```
    public class TokenRepository : ITokenRepository
    {
        private readonly IConfiguration _configuration;
    
        public TokenRepository(IConfiguration configuration)
        {
            _configuration = configuration;
        }
    
        public string CreateJwtToken(IdentityUser user, List<string> roles)
        {
            // Create claims
            var claims = new List<Claim>
            {
                new Claim(ClaimTypes.Email, user.Email)
            };
    
            foreach (var role in roles)
            {
                claims.Add(new Claim(ClaimTypes.Role, role));
            }
    
            // Create key
            var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(
                _configuration["JWT:Key"]));
    
            // Create credentials
            var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
    
            // Create token
            var token = new JwtSecurityToken(
                issuer: _configuration["JWT:Issuer"],
                audience: _configuration["JWT:Audience"],
                claims: claims,
                expires: DateTime.Now.AddMinutes(15),
                signingCredentials: credentials
            );
    
            return new JwtSecurityTokenHandler().WriteToken(token);
        }
    }
    ```
    
    - **Claims**: Include user email and roles.
    - **Key**: Generated using the JWT `Key` in `appsettings.json`.
    - **Token**: Contains claims, issuer, audience, expiry time, and signing credentials.

---

### **3. Update `appsettings.json`**

Ensure the `appsettings.json` file contains the JWT configuration:

```
"JWT": {
    "Key": "YourSecretKeyHere",
    "Issuer": "YourIssuer",
    "Audience": "YourAudience"
}
```

---

### **4. Inject and Use the Repository**

1. Register the `TokenRepository` in the `Startup.cs` or `Program.cs`:
    
    ```
    services.AddScoped<ITokenRepository, TokenRepository>();
    ```
    
2. Inject and use the repository in the `AuthController`:
    
    ```
    private readonly ITokenRepository _tokenRepository;
    
    public AuthController(ITokenRepository tokenRepository)
    {
        _tokenRepository = tokenRepository;
    }
    
    [HttpPost("login")]
    public IActionResult Login(LoginRequest request)
    {
        // Validate user
        // Generate token
        var token = _tokenRepository.CreateJwtToken(user, roles);
        return Ok(new { Token = token });
    }
    ```
    

---

### Summary

This implementation modularizes the JWT token creation process, adhering to best practices by separating concerns between the controller and repository. It utilizes `IConfiguration` for retrieving JWT settings and ensures the tokens include necessary claims and security credentials.