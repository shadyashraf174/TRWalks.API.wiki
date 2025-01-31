## **Create New [ASP.NET](http://asp.net/) Core Web API & Domain Models**

This page provides step-by-step guidance for setting up the **TRWalks** project with [ASP.NET](http://asp.net/) Core and Entity Framework Core. The instructions cover the essential tasks needed to create a functional Web API and integrate database management using Entity Framework Core.

---

### **Sections Covered**

1. [[Installing Entity Framework Core and Necessary Packages]]
    
    Learn how to install EF Core and its required packages to enable database operations in your project.
    
2. [[Creating the DBContext Class]]
    
    Understand how to set up the `DBContext` class, which acts as a bridge between your domain models and the database.
    
3. [[Creating a Connection String for TRWalks]]
    
    Configure the connection string in `appsettings.json` to connect your application to a SQL Server database.
    
4. [[Dependency Injection]]
    
    Set up dependency injection to ensure the `DBContext` is available throughout the application.
    
5. [[Entity Framework Core Migrations for TRWalks]]
    
    Apply migrations to generate the database schema, tables, and relationships based on your domain models.
    

---

**Outcome:**

By following this, you will have a fully functional [ASP.NET](http://asp.net/) Core Web API with database integration, ready to perform CRUD operations for the TRWalks project.