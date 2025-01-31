# Using Navigation Properties in TRWalks

In this guide, we discuss **navigation properties** in Entity Framework Core and how they can be leveraged to fetch related data from the database. Navigation properties enable smooth navigation between related entities in a relational database and help streamline data fetching.

---

### What are Navigation Properties?

Navigation properties in Entity Framework Core are defined within C# classes to represent relationships between entities in a database. These properties can either be:

- **Objects**: To represent single related entities.
- **Collections**: To represent multiple related entities.

For instance, in the **TRWalks** project, the `Walk` class has navigation properties for:

- **Region**: Represents the region where the walk is located.
- **Difficulty**: Represents the difficulty level of the walk.

---

### Implementing Navigation Properties

### **1. Defining Navigation Properties**

In the `Walk` class, navigation properties are defined like this:

```
public Region Region { get; set; }
public Difficulty Difficulty { get; set; }

```

### **2. Using the Include Method**

The `Include` method in Entity Framework Core enables fetching related data by specifying the navigation properties:

```
var walks = _dbContext.Walks
    .Include("Region")
    .Include("Difficulty")
    .ToList();

```

This ensures that when querying for walks, data about their associated regions and difficulties is also retrieved.

Alternatively, a type-safe way of using `Include` is:

```
var walks = _dbContext.Walks
    .Include(x => x.Region)
    .Include(x => x.Difficulty)
    .ToList();

```

### **3. Extending the DTO**

To pass this data to the client, the `WalkDTO` class was extended to include the following:

```
public RegionDTO Region { get; set; }
public DifficultyDTO Difficulty { get; set; }

```

`RegionDTO` and `DifficultyDTO` were created as new classes containing properties like ID and Name.

### **4. Mapping with AutoMapper**

The mappings between domain models and DTOs were added to the AutoMapper configuration:

```
CreateMap<Region, RegionDTO>();
CreateMap<Difficulty, DifficultyDTO>();
CreateMap<Walk, WalkDTO>();

```

---

### Testing the Implementation

### **Fetching Walks with Related Data**

Using Swagger, the `GetAllWalks` endpoint was tested. It returned:

- Walk details: ID, Name, Description, Length, etc.
- Region details: ID, Code, Name, Image.
- Difficulty details: ID, Name.

Example response:

```
[
  {
    "name": "Tomsk Central",
    "description": "Tomsk Central Tomsk Central Tomsk Central",
    "lengthInKm": 5,
    "walkImageUrl": "https://example.com/images/tomsk-central.jpg",
    "region": {
      "id": "d7c8a1c8-c349-4f27-9f17-a555e3c8c789",
      "code": "TSC",
      "name": "Tomsk Central",
      "regionImageUrl": "https://example.com/images/tomsk-central.jpg"
    },
    "difficulty": {
      "id": "a1c8db32-d39d-41af-bb82-89c622c8c555",
      "name": "Easy"
    }
  }
]
```

---

### Notes

- Including navigation properties in your API is optional and based on client requirements.
- If not needed, you can remove related properties from the DTO.
- Navigation properties are a powerful way to simplify and organize data retrieval.