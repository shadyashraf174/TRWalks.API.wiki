## **Creating a New Action Method: Add Region**

This guide explains how to create a `POST` action method to add a new region to the database using [ASP.Net](http://asp.net/) Core Web API and Entity Framework Core.

---

### **Overview**

The goal is to:

1. Create an action method to handle `POST` requests.
2. Accept a JSON payload from the client with details about the new region.
3. Map the input data to a domain model.
4. Add the new region to the database.
5. Return a `201 Created` response with the location of the new resource.

---

### **Implementation Steps**

### **1. Define the Action Method**

The action method is responsible for handling `POST` requests.

```
[HttpPost]
public IActionResult Create([FromBody] AddRegionRequestDTO addRegionRequest)
{
    // Step 1: Convert DTO to domain model
    var regionDomainModel = new Region
    {
        Code = addRegionRequest.Code,
        Name = addRegionRequest.Name,
        RegionImageUrl = addRegionRequest.RegionImageUrl
    };

    // Step 2: Add to database
    dbContext.Regions.Add(regionDomainModel);
    dbContext.SaveChanges();

    // Step 3: Convert domain model to DTO
    var regionDTO = new RegionDTO
    {
        Id = regionDomainModel.Id,
        Code = regionDomainModel.Code,
        Name = regionDomainModel.Name,
        RegionImageUrl = regionDomainModel.RegionImageUrl
    };

    // Step 4: Return a 201 response with location
    return CreatedAtAction(nameof(GetById), new { id = regionDTO.Id }, regionDTO);
}

```

---

### **2. Create the DTO**

Define a DTO to accept input from the client.

```
public class AddRegionRequestDTO
{
    public string Code { get; set; }
    public string Name { get; set; }
    public string RegionImageUrl { get; set; }
}

```

---

### **3. Map Data to Domain Model**

Map the DTO to a domain model that represents the database entity.

```
var regionDomainModel = new Region
{
    Code = addRegionRequest.Code,
    Name = addRegionRequest.Name,
    RegionImageUrl = addRegionRequest.RegionImageUrl
};

```

---

### **4. Save to Database**

Use Entity Framework Core to add the new region to the database.

```
dbContext.Regions.Add(regionDomainModel);
dbContext.SaveChanges();

```

---

### **5. Map Domain Model to DTO**

Convert the domain model back to a DTO for the response.

```
var regionDTO = new RegionDTO
{
    Id = regionDomainModel.Id,
    Code = regionDomainModel.Code,
    Name = regionDomainModel.Name,
    RegionImageUrl = regionDomainModel.RegionImageUrl
};

```

---

### **6. Return 201 Created**

Return the `201 Created` status with the location of the new resource.

```
return CreatedAtAction(nameof(GetById), new { id = regionDTO.Id }, regionDTO);

```

---

### **Testing the Method**

1. Start the API.
2. Use Swagger to test the `POST` method.
    - Click **Try It Out**.
    - Provide the JSON payload:
        
        ```
        {
          "code": "SOV",
          "name": "Sovetsky District",
          "regionImageUrl": "https://example.com/sovetsky.jpg"
        }
        
        ```
        
    - Click **Execute**.
3. Verify the response:
    - A `201 Created` status is returned.
    - The response body contains the newly created region.
    - The **Location** header points to the resource's URL.

---

### **Additional Notes**

- **Entity Framework Core:** Automatically tracks and saves changes to the database.
- **Swagger:** Makes it easy to test API methods.
- **Best Practices:** Always use DTOs for API interaction to separate concerns.