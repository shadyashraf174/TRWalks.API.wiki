

























































# Get Region by ID - TRWalks API

This page documents how to implement the **Get Region by ID** functionality in the TRWalks API. This endpoint retrieves a single region resource by its unique identifier (ID). If the region is not found, the API will return a `404 Not Found` response.

---

## **1. Overview**

The Get Region by ID method:

- Accepts an **ID** as a parameter in the route.
- Searches for the region in the database using **Entity Framework**.
- Returns:
    - **200 OK** with region details if found.
    - **404 Not Found** if no matching region exists.

---

## **2. Implementation Steps**

### **a. Define the Action Method**

Add a new action method in your controller. Here's the structure:

```
[HttpGet("{id:guid}")]
public IActionResult GetById([FromRoute] Guid id)
{
    var region = _dbContext.Regions.Find(id);

    if (region == null)
    {
        return NotFound();
    }

    return Ok(region);
}

```

---

### **b. Attributes and Parameters**

1. **Route Attribute**:
    - Specify `{id:guid}` in the route to ensure that the parameter matches the GUID format.
    - Example route: [`https://localhost:5001/api/regions/{id](https://localhost:5001/api/regions/%7Bid)}`.
2. **Parameter Binding**:
    - Use `[FromRoute]` to bind the `id` from the URL to the method parameter.

---

### **c. Database Query Options**

You can use either:

1. **`Find` Method** (simple primary key search):
    
    ```
    var region = _dbContext.Regions.Find(id);
    
    ```
    
    - Efficient for primary key lookups.
2. **`FirstOrDefault` with LINQ** (flexible search):
    
    ```
    var region = _dbContext.Regions
        .FirstOrDefault(x => x.Id == id);
    
    ```
    
    - Useful for searching by other properties, such as `Name` or `Code`.

---

### **d. Return Values**

- **If Found**:Return a `200 OK` response with the region details.
    
    ```
    return Ok(region);
    
    ```
    
- **If Not Found**:Return a `404 Not Found` response.
    
    ```
    return NotFound();
    
    ```
    

---

## **3. Testing the Endpoint**

### **a. Using Swagger UI**

1. Expand the **Get Region by ID** endpoint in Swagger.
2. Enter a valid or invalid GUID as the `ID` parameter.
3. Click `Execute`:
    - **Valid ID**: Returns the region details.
    - **Invalid ID**: Returns a `404 Not Found`.

---

## **4. Example Responses**

### **Success (200 OK)**

```
{
  "id": "7f5a1bcd-2c1d-4f00-9100-5e59f6d019a5",
  "name": "Tomsk Region",
  "code": "TR01",
  "area": 3141592,
  "population": 1040000
}

```

### **Not Found (404 Not Found)**

```
{
  "statusCode": 404,
  "message": "Region not found."
}

```

---

## **5. Notes**

- Use **`Find`** for primary key searches.
- Use **`FirstOrDefault`** if additional filtering criteria are required.
- The endpoint assumes IDs are stored as GUIDs in the database.
















