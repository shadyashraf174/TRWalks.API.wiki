# Running Entity Framework Core Migrations

# to Seed Roles and Set Up Identity

In the previous section, we created roles to be seeded into the new authentication database. In this one, we will run **Entity Framework Core Migrations** to create the necessary tables and columns for identity in the database. After running the migrations, the roles will be seeded, and we can proceed to register users with these roles.

---

## **Steps to Run Migrations and Update the Database**

1. **Open NuGet Package Manager Console**
    - To run migrations, navigate to **Tools > NuGet Package Manager** and open the **Package Manager Console**.
2. **Add Migration**
    - The first step is to add a migration to create the database and tables. Use the following command to add a migration:
        
        ```
        Add-Migration "CreatingAuthDatabase"
        
        ```
        
    - If you have more than one `DbContext` in the project, such as `TRWalkDbContext` and `TRWalkAuthDbContext`, you need to specify the context to add the migration. In this case, use the `Context` parameter to specify the `TRWalkAuthDbContext`:
        
        ```
        Add-Migration "CreatingAuthDatabase" -ContextTRWalkAuthDbContext
        
        ```
        
3. **Update the Database**
    - After the migration is created, the next step is to apply it and update the database. Use the following command:
        
        ```
        Update-Database -ContextTRWalkAuthDbContext
        
        ```
        
    - This will update the database with the necessary tables and columns for identity and the roles we seeded.
4. **Verify the Database Setup**
    - Once the migration is complete, you can verify the database setup using **SQL Server Management Studio** (SSMS).
    - In SSMS, you should now see the **TRWalkAuthDbContext** in the **Databases** section. Expand it, and you should see the identity tables, such as `AspNetRoles` and `AspNetUsers`.
5. **Check Seeded Roles**
    - To verify if the roles were seeded, go to the `AspNetRoles` table in the **TRWalkAuthDbContext**. You should see the roles you created (e.g., "Reader" and "Writer").
    - These roles will later be assigned to users during the registration process.
6. **User Table**
    - The `AspNetUsers` table will be empty initially, but as users are registered, they will appear in this table.

---

## **Conclusion**

By running the migrations and updating the database, we've successfully set up the identity tables and seeded the roles in the authentication database.

This enables user registration with predefined roles and lays the foundation for authentication and authorization in the application.