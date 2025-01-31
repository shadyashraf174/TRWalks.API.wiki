# Working with Data Transfer Objects (DTOs) in TRWalks

This guide explains how to implement **Data Transfer Objects (DTOs)** in the TRWalks project. DTOs are essential for ensuring a clean separation between the application's domain models and the API view layer. This practice improves maintainability and ensures best practices.

---

## Implementation Steps

### Step 1: Modify `GetAllRegions` Method

1. **Retrieve Data from the Database:**
    
    Fetch the domain model data (e.g., `Region`) from the database.
    
2. **Convert Domain Models to DTOs:**
    
    Map the retrieved domain model data to DTO objects.
    
3. **Return DTOs to the Client:**
    
    Send the mapped DTOs back to the API client (e.g., Swagger).
    

### **Example Code**

Here’s the updated code snippet for the `GetAllRegions` method:

```
// Get data from database (domain models)
var regions = await _regionRepository.GetAllAsync();

// Convert domain models to DTOs
var regionsDTO = new List<RegionDTO>();
foreach (var region in regions)
{
    regionsDTO.Add(new RegionDTO
    {
        Id = region.Id,
        Code = region.Code,
        Name = region.Name,
        RegionImageUrl = region.RegionImageUrl
    });
}

// Return DTOs to the client
return Ok(regionsDTO);

```

---

### Step 2: Create the DTO Class

1. **Add a `DTOs` Folder:**
    
    In the `Models` directory, create a new folder named `DTOs`.
    
2. **Create the DTO Class:**
    
    Inside the `DTOs` folder, create a class named `RegionDTO`.
    

### **Example `RegionDTO` Class**

```
public class RegionDTO
{
    public Guid Id { get; set; }
    public string Code { get; set; }
    public string Name { get; set; }
    public string RegionImageUrl { get; set; }
}

```

---

### Step 3: Modify `GetRegionById` Method

1. **Fetch Domain Model by ID:**
    
    Retrieve the specific domain model instance by ID from the database.
    
2. **Check for Null:**
    
    If no matching record exists, return a `404 Not Found` response.
    
3. **Convert Domain Model to DTO:**
    
    Map the domain model properties to a DTO object.
    
4. **Return DTO to the Client:**
    
    Return the DTO object to the API client.
    

### **Example Code**

```
var region = await _regionRepository.GetByIdAsync(id);

if (region == null)
{
    return NotFound();
}

var regionDTO = new RegionDTO
{
    Id = region.Id,
    Code = region.Code,
    Name = region.Name,
    RegionImageUrl = region.RegionImageUrl
};

return Ok(regionDTO);

```

---

## Testing the Changes

1. **Run the Application:**
    
    Start the TRWalks API and navigate to the `Regions` endpoint in Swagger.
    
2. **Test `GetAllRegions`:**
    
    Use the "Try it out" feature to verify that all regions are returned as DTOs.
    
3. **Test `GetRegionById`:**
    
    Input a valid region ID and ensure the correct DTO is returned. Test with an invalid ID to verify the `404 Not Found` response.