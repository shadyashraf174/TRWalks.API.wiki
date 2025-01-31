# Steps to Create the AuthController

1. **Create a New Controller:**
    - Open **Solution Explorer**, expand the **Controllers** folder.
    - Right-click to add a new API controller, using the **Empty API Controller** template.
    - Name the controller `AuthController.cs`.
2. **Define the Register Method:**
    - The `Register` method is annotated with `[HttpPost]` and routed to `api/auth/register`.
    - Accepts input as a **RegisterRequestDTO** object from the request body.
3. **Create the RegisterRequestDTO Class:**
    - Add a new class in the **Models** folder named `RegisterRequestDTO.cs`.
    - Include:
        - `Username` (used as an email, with attributes like `[Required]` and `DataType.EmailAddress`).
        - `Password` (with `[Required]` and `DataType.Password`).
        - `Roles` (an optional array of strings to assign roles like Reader or Writer).
4. **Inject UserManager:**
    - Inject the `UserManager<IdentityUser>` class in the controller constructor to interact with the identity system.
    - Use the `UserManager` class to create a new user.
5. **Create User Logic:**
    - Generate an `IdentityUser` using data from the `RegisterRequestDTO`.
    - Use `UserManager.CreateAsync` to register the user.
    - Capture the result in an `IdentityResult` object and check success using `result.Succeeded`.
6. **Assign Roles:**
    - If roles are specified in the request, use `UserManager.AddToRolesAsync` to assign roles to the newly created user.
    - Validate success for the roles assignment.
7. **Response Handling:**
    - Return an **OK** response with a success message if the user registration and role assignment succeed.
    - Return a **Bad Request** response with an error message if registration fails.
8. **Testing the Endpoint:**
    - Run the application.
    - Navigate to the **Auth** endpoint.
    - Test the `POST /register` method using the required properties (`Username`, `Password`, and optional `Roles`).

---

### **Sample Implementation Highlights**

- **Controller Setup:**
    
    ```
    [Route("api/[controller]")]
    [ApiController]
    public class AuthController : ControllerBase
    {
        private readonly UserManager<IdentityUser> _userManager;
    
        public AuthController(UserManager<IdentityUser> userManager)
        {
            _userManager = userManager;
        }
    
        [HttpPost("register")]
        public async Task<IActionResult> Register([FromBody] RegisterRequestDTO registerRequest)
        {
            // User creation logic here
        }
    }
    
    ```
    
- **RegisterRequestDTO Example:**
    
    ```
    public class RegisterRequestDTO
    {
        [Required, DataType(DataType.EmailAddress)]
        public string Username { get; set; }
    
        [Required, DataType(DataType.Password)]
        public string Password { get; set; }
    
        public string[] Roles { get; set; }
    }
    
    ```
    
- **User Creation:**
    
    ```
    var identityUser = new IdentityUser
    {
        UserName = registerRequest.Username,
        Email = registerRequest.Username
    };
    
    var result = await _userManager.CreateAsync(identityUser, registerRequest.Password);
    
    ```
    
- **Role Assignment:**
    
    ```
    if (registerRequest.Roles?.Any() == true)
    {
        var roleResult = await _userManager.AddToRolesAsync(identityUser, registerRequest.Roles);
        if (!roleResult.Succeeded) return BadRequest("Role assignment failed");
    }
    
    ```
    

---

### **Outcome**

- A functional **Register** endpoint that allows creating a user and assigning roles.
- Ready for testing and integration into the authentication workflow.