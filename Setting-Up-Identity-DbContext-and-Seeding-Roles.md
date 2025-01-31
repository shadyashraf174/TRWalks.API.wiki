The "Setting Up Identity DbContext" section focuses on configuring the database context and seeding roles to establish a foundation for Identity and authentication in an [ASP.NET](http://asp.net/) Core API. Using Entity Framework Core, this guide enables developers to create and manage an identity database, ensuring that roles and user authentication are seamlessly integrated into the application.

### Key Sections

1. [[Setting Up Identity DbContext]]
    - Provides step-by-step instructions for configuring the **IdentityDbContext** class.
    - Explains how to integrate [ASP.NET](http://asp.net/) Core Identity with Entity Framework Core to manage users, roles, and authentication data.
2. [[Seeding Roles]]
    - Details how to define and populate initial roles, such as "Admin" or "User," directly in the database.
    - Explains the importance of roles in **role-based authorization** and provides code examples for adding them during application initialization.
3. [[Run EF Core Migrations To Create Identity Database]]
    - Guides developers in generating and applying Entity Framework Core migrations to set up the identity schema in the database.
    - Demonstrates how to update the database structure to accommodate user authentication and role management.

### Outcome

By following this section, developers will:

- Understand how to configure the **IdentityDbContext** for their application.
- Learn how to seed roles into the database, setting the groundwork for role-based authorization.
- Gain experience in running **Entity Framework Core migrations** to create and update the identity database schema.