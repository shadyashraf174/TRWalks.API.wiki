# Seeding Roles in the Database Using Entity Framework Core

We created a `NetworksAuthDbContext` and injected it into the `Program.cs` file. Now, we will focus on seeding roles into the database. This allows us to assign predefined roles to users during registration. We'll use **Entity Framework Core** to seed the roles into the database.

---

## **Steps to Seed Roles**

1. **Create the Roles**
    - First, we define a list of roles using the `IdentityRole` class from `Microsoft.AspNetCore.Identity`. This class represents the roles in the application.
    
    ```
    var roles = new List<IdentityRole>();
    
    ```
    
2. **Generate Unique Identifiers**
    - For each role, we need unique identifiers. We'll generate two GUIDs: one for the "Reader" role and one for the "Writer" role.
    
    ```
    var readerRoleId = Guid.NewGuid().ToString();
    var writerRoleId = Guid.NewGuid().ToString();
    
    ```
    
3. **Create the Reader Role**
    - The "Reader" role is created by defining the following properties:
        - `Id`: The unique identifier (GUID).
        - `ConcurrencyStamp`: Same as the `Id` for consistency.
        - `Name`: The role name (e.g., "Reader").
        - `NormalizedName`: The name in uppercase for comparison in the database.
    
    ```
    roles.Add(new IdentityRole
    {
        Id = readerRoleId,
        Name = "Reader",
        NormalizedName = "READER",
        ConcurrencyStamp = readerRoleId
    });
    
    ```
    
4. **Create the Writer Role**
    - Similarly, the "Writer" role is defined with its own unique identifier and properties:
    
    ```
    roles.Add(new IdentityRole
    {
        Id = writerRoleId,
        Name = "Writer",
        NormalizedName = "WRITER",
        ConcurrencyStamp = writerRoleId
    });
    
    ```
    
5. **Seed the Roles into the Database**
    - After creating the roles, we use `builder.Entity<IdentityRole>().HasData()` to inject these roles into the database during migrations.
    
    ```
    builder.Entity<IdentityRole>().HasData(roles.ToArray());
    
    ```
    

---

## **Running Entity Framework Core Migrations**

Once the roles are seeded, you need to run **Entity Framework Core Migrations**. This will ensure that the roles are added to the database if they don't already exist.

- **Migration Command**: You can run the following command to apply the changes:
    
    ```
    dotnet ef migrations add AddRoles
    dotnet ef database update
    
    ```
    
- This will create the roles in the database and make sure they are available for user assignments during registration.

---

## **Conclusion**

Now, with these roles seeded into the database, users can be registered with these predefined roles (Reader or Writer). This setup helps in maintaining proper user permissions and roles within the application.