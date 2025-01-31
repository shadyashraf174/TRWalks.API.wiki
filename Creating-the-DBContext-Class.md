# **Understanding DbContext**

## **Overview of DbContext in [ASP.NET](http://asp.net/) Core**

A `DbContext` is a pivotal class in [ASP.NET](http://asp.net/) Core, part of the **Entity Framework Core** package. It represents a session with the database and provides APIs to perform various database operations, such as querying, inserting, updating, and deleting records. It acts as a bridge between your application's domain models and the underlying database.

---

### **Key Responsibilities of DbContext**

1. **Database Connection:** Maintains a connection to the database.
2. **Data Tracking:** Tracks changes made to data during an application's session.
3. **CRUD Operations:** Facilitates Create, Read, Update, and Delete operations on database tables.
4. **Schema Definition:** Enables defining the database schema using **entity classes** (domain models) which map directly to database tables.

---

### **How DbContext Works**

- **Interaction with Controllers:**
    - A controller interacts with the `DbContext` to retrieve or modify data.
    - The `DbContext` handles communication with the database and returns the data to the controller.

---

## **Steps to Create a DbContext Class in TRWalks**

### 1. **Create a Folder for DbContext**

- In the `TRWalks` project:
    1. Right-click the project.
    2. Select **Add → New Folder**.
    3. Name the folder **Data**.

---

### 2. **Create a DbContext Class**

- Inside the **Data** folder:
    1. Right-click on the folder.
    2. Select **Add → New Class**.
    3. Name the class file as **TRWalksDbContext.cs**.

---

### 3. **Inherit from DbContext**

- Modify the class to inherit from the `DbContext` class:
    
    ```
    using Microsoft.EntityFrameworkCore;
    
    public class TRWalksDbContext : DbContext
    {
        // Constructor and DbSet properties will go here
    }
    
    ```
    

---

### 4. **Add Constructor**

- Add a constructor to accept database options. This allows configuring the database connection later via `Program.cs`:
    
    ```
    public TRWalksDbContext(DbContextOptions<TRWalksDbContext> options)
        : base(options)
    {
    }
    
    ```
    

---

### 5. **Define DbSet Properties**

- A `DbSet` represents a table or collection of entities in the database. Define `DbSet` properties for each domain model:
    
    ```
    public DbSet<Difficulty> Difficulties { get; set; }
    public DbSet<Region> Regions { get; set; }
    public DbSet<Walk> Walks { get; set; }
    
    ```
    
- **Example**:
    - **Difficulty**: Represents the levels of difficulty.
    - **Region**: Represents geographic regions.
    - **Walk**: Represents walk paths.

---

## **What Happens Next?**

- **Migrations:**
    - Entity Framework Core migrations will use the defined `DbSet` properties to generate corresponding tables in the database.
- **Connection String:**
    - The connection string will be configured in `Program.cs`, enabling the `DbContext` to establish a connection to the database.

---

## **Code Summary of TRWalksDbContext**

```
using Microsoft.EntityFrameworkCore;

namespace TRWalks.Data
{
    public class TRWalksDbContext : DbContext
    {
        public TRWalksDbContext(DbContextOptions<TRWalksDbContext> options)
            : base(options)
        {
        }

        public DbSet<Difficulty> Difficulties { get; set; }
        public DbSet<Region> Regions { get; set; }
        public DbSet<Walk> Walks { get; set; }
    }
}

```

---

### **Key Notes**

1. **Domain Models:** Ensure your domain models (`Difficulty`, `Region`, `Walk`) are well-defined before creating `DbSet` properties.
2. **Entity Framework Core Package:** Make sure the `Microsoft.EntityFrameworkCore` package is installed in the project.
3. **Future Steps:**
    - Define a connection string in `Program.cs`.
    - Run migrations to set up the database schema.