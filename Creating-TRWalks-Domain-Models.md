# **Domain Models Setup**

This document explains how to define domain models for the TRWalks project. The domain models represent core entities such as **Difficulty**, **Region**, and **Walks**. These models are integral to creating relationships.

---

### **Step 1: Create the Models Folder**

1. **Create the Models Directory:**
    - Right-click on the project in Visual Studio.
    - Select **Add > New Folder**.
    - Rename the folder to `Models`.
2. **Add a Subfolder for Domain Models:**
    - Right-click on the `Models` folder.
    - Select **Add > New Folder**.
    - Rename the folder to `Domain`.

---

### **Step 2: Define Domain Models**

### **Difficulty Model**

Represents the difficulty level of a walk.

- **File Name:** `Difficulty.cs`
- **Properties:**
    - `Guid ID`: Unique identifier.
    - `string Name`: Difficulty name (e.g., Easy, Medium, Hard).
- **Notes:**
    - Both properties are non-nullable.

```
public class Difficulty
{
    public Guid ID { get; set; }
    public string Name { get; set; }
}

```

---

### **Region Model**

Represents a geographic region.

- **File Name:** `Region.cs`
- **Properties:**
    - `Guid ID`: Unique identifier.
    - `string Code`: Short code for the region (e.g., "MSK" for Moscow).
    - `string Name`: Full name of the region.
    - `string? RegionImageURL`: Nullable property for an image URL.
- **Notes:**
    - `RegionImageURL` is nullable, others are non-nullable.

```
public class Region
{
    public Guid ID { get; set; }
    public string Code { get; set; }
    public string Name { get; set; }
    public string? RegionImageURL { get; set; }
}

```

---

### **Walk Model**

Represents a walking trail.

- **File Name:** `Walk.cs`
- **Properties:**
    - `Guid ID`: Unique identifier.
    - `string Name`: Name of the walk.
    - `string Description`: Description of the walk.
    - `double LengthInKm`: Length of the walk in kilometers.
    - `string? WalkImageURL`: Nullable property for an image URL.
    - **Relationships:**
        - `Guid DifficultyID`: Foreign key to `Difficulty`.
        - `Difficulty Difficulty`: Navigation property.
        - `Guid RegionID`: Foreign key to `Region`.
        - `Region Region`: Navigation property.

```
public class Walk
{
    public Guid ID { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public double LengthInKm { get; set; }
    public string? WalkImageURL { get; set; }
    public Guid DifficultyID { get; set; }
    public Difficulty Difficulty { get; set; }
    public Guid RegionID { get; set; }
    public Region Region { get; set; }
}

```

---

### **Step 3: Establish Relationships**

- **Walk-Difficulty Relationship:**
    - Each walk has a difficulty level (e.g., Easy, Medium, Hard).
    - Defined using `DifficultyID` and `Difficulty` navigation properties.
- **Walk-Region Relationship:**
    - Each walk is associated with a region.
    - Defined using `RegionID` and `Region` navigation properties.