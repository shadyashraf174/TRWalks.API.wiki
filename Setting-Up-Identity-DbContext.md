# Setting Up Identity in an API with Entity Framework Core

In this section, we will configure identity in our API using Entity Framework Core. The main objectives include enabling user registration, login, and role-based authorization. The following steps outline the process:

---

## **1. Setup Database Connection**

- **Create a New Connection String:**
    - Open the `appsettings.json` file and add a new connection string for the authentication database.
    - The new connection string should be similar to the existing one but with a unique name (e.g., `TRWalksAuthConnectionString`).
    - Specify the server information and set the database name to `TRWorksAuthDB`.
- **Example Connection String:**
    
    ```
    "TRWalksAuthConnectionString": {
        "Server": "YourServer",
        "Database": "TRWorksAuthDB",
        "Trusted_Connection": "True",
        "TrustServerCertificate": "True"
    }
    
    ```
    

---

## **2. Create a New DB Context**

- **Add a New DB Context Class:**
    - In the `Data` folder, add a new class called `TRWalksAuthDbContext`.
    - This class will inherit from `IdentityDbContext` provided by the `Microsoft.AspNetCore.Identity.EntityFrameworkCore` package.
- **Constructor Setup:**
    - The constructor will accept `DbContextOptions<TRWalksAuthDbContext>` and pass it to the base class.
- **Example:**
    
    ```
    public class TRWalksAuthDbContext : IdentityDbContext
    {
        public TRWalksAuthDbContext(DbContextOptions<TRWalksAuthDbContext> options)
            : base(options)
        {
        }
    }
    
    ```
    

---

## **3. Register the DB Context in Program.cs**

- Open `Program.cs` and register both the original and the new DB context (`TRWalksAuthDbContext`).
- **Add the DB Contexts to the Service Container:**
    
    ```
    builder.Services.AddDbContext<TRWalksDbContext>(options =>
        options.UseSqlServer(builder.Configuration.GetConnectionString("YourConnectionString")));
    builder.Services.AddDbContext<TRWalksAuthDbContext>(options =>
        options.UseSqlServer(builder.Configuration.GetConnectionString("TRWalksAuthConnectionString")));
    
    ```
    

---

## **4. Handle DB Context Injection**

- Ensure that the correct `DbContext` is passed to the constructor. If multiple `DbContext` types are used, specify the exact type in the constructor options.
- **Example of Fixing Constructor Issue:**
    
    ```
    public TRWalksDbContext(DbContextOptions<TRWalksDbContext> options)
        : base(options)
    {
    }
    
    ```
    

## **5. Migrate and Seed Roles**

- After creating the `TRWalksAuthDbContext`, you'll need to seed some default roles into the authentication database (e.g., `Reader` and `Writer` roles).
- Run Entity Framework Core migrations to create the new database and tables required for identity management.
- **Next Steps:**
    - In the next lecture, we'll explore seeding roles into the database and applying migrations.

---

## **6. Troubleshooting**

- **Error Handling:**
    - If the application fails after injecting the new DB context, check for errors related to the `DbContextOptions` type mismatch.
    - Ensure each context constructor receives the correct `DbContextOptions<T>` with the correct type.
- **Example Error:**
    - An exception may be thrown stating that the DB context options passed must match the expected context type when registering multiple DB contexts.