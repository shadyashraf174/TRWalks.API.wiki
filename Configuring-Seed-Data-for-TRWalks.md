# **Seeding Data**

### **Overview**

Seeding data is the process of populating a database with initial data. In the TRWalks project, we seed data for:

1. **Difficulties** of the walks (e.g., Easy, Medium, Hard)
2. **Regions** where the walks take place (e.g., Auckland, etc.)

This guide details how to implement data seeding using Entity Framework Core.

---

### **Pre-requisites**

1. Ensure the `Difficulties` and `Regions` tables in your database are empty.
    - Run the following SQL commands if needed:
        
        ```
        DELETE FROM Regions;
        DELETE FROM Difficulties;
        
        ```
        
    - Verify the tables are empty by executing a SELECT query:
        
        ```
        SELECT * FROM Regions;
        SELECT * FROM Difficulties;
        
        ```
        

---

### **Step 1: Modify the DB Context**

1. Navigate to the `DBContext` file located in the `Data` folder.
2. Override the `OnModelCreating` method:
    
    ```
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
    
        // Seeding Difficulties Data
        var difficulties = new List<Difficulty>
        {
            new Difficulty { Id = Guid.Parse("GUID1"), Name = "Easy" },
            new Difficulty { Id = Guid.Parse("GUID2"), Name = "Medium" },
            new Difficulty { Id = Guid.Parse("GUID3"), Name = "Hard" }
        };
    
        modelBuilder.Entity<Difficulty>().HasData(difficulties);
    
        // Seeding Regions Data
        var regions = new List<Region>
        {
            new Region { Id = Guid.Parse("GUID4"), Name = "Tomsk Central", Code = "TSC", RegionImageUrl = "URL1" },
            new Region { Id = Guid.Parse("GUID5"), Name = "Siberian Forest", Code = "SFR", RegionImageUrl = "URL2" }
        };
    
        modelBuilder.Entity<Region>().HasData(regions);
    }
    
    ```
    
    > Replace GUID1, GUID2, etc., with actual GUIDs generated using the C# Interactive window:
    > 
    
    ```
    Guid.NewGuid()
    
    ```
    

---

### **Step 2: Generate Migrations**

1. Open **Package Manager Console** from `Tools` > `NuGet Package Manager` > `Package Manager Console`.
2. Run the following command to create a migration:
    
    ```
    Add-Migration "SeedingDataForDifficultiesAndRegions"
    
    ```
    
    > Ensure the migration name reflects the purpose clearly.
    > 

---

### **Step 3: Update the Database**

1. Run the following command to apply the migration and insert the seed data into the database:
    
    ```
    Update-Database
    
    ```
    
2. Verify that the data is populated:
    - Query the `Difficulties` table:
        
        ```
        SELECT * FROM Difficulties;
        
        ```
        
    - Query the `Regions` table:
        
        ```
        SELECT * FROM Regions;
        
        ```
        

---

### **Expected Result**

After running the migration:

1. The `Difficulties` table should contain:
    - Easy
    - Medium
    - Hard
2. The `Regions` table should contain seeded regions with their respective IDs, names, codes, and image URLs.

---

### **Troubleshooting**

- If migrations fail, ensure:
    - The `DBContext` file is correctly configured.
    - GUIDs used in seeding are unique and correctly formatted.
    - The database connection is properly set up.
- If data is not visible, re-run `Update-Database` and confirm the migration is applied.