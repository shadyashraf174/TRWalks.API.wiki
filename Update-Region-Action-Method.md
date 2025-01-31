# Update Region Functionality (PUT Method)

### Overview

The **Update Region** functionality enables clients to modify an existing region in the database. This feature uses the HTTP PUT method and requires both the **region ID** in the URL and updated region data in the request body.

---

### Endpoint

**URL:**

`/api/regions/{id}`

**HTTP Verb:**

`PUT`

**Required Parameters:**

1. **ID (GUID)** - The unique identifier for the region to update (retrieved from the URL).
2. **Request Body** - JSON object containing the updated region details.

---

### Implementation Details

### **Method Definition**

```
[HttpPut("{id:guid}")]
public IActionResult UpdateRegion([FromRoute] Guid id, [FromBody] UpdateRegionRequest request)

```

### **Steps in Method**

1. **Retrieve Region by ID**
    - The method checks if the region exists in the database using `dbContext.Regions.FirstOrDefault()`.
    - If not found, it returns a `404 Not Found` response.
2. **Update Region Properties**
    - Updates properties like `Code`, `Name`, and `RegionImageUrl` from the request object.
3. **Save Changes**
    - Saves the updated data to the database using `dbContext.SaveChanges()`.
4. **Return Updated Region**
    - Converts the domain model back into a DTO and returns it with a `200 OK` response.

---

### Data Transfer Objects (DTOs)

### **`UpdateRegionRequest` (Request)**

Defines the properties the client can update:

```
public class UpdateRegionRequest
{
    public string Code { get; set; }
    public string Name { get; set; }
    public string RegionImageUrl { get; set; }
}

```

### **`RegionDTO` (Response)**

Used to send updated region details back to the client:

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

### Example Request

**Request URL:**

`PUT /api/regions/1a2b3c4d-5678-9101-1121-314151617181`

**Request Body:**

```
{
    "Code": "SOV",
    "Name": "Sovetsky District",
    "RegionImageUrl": "https://example.com/sovetsky.jpg"
}

```

**Response:**

```
{
    "id": "1a2b3c4d-5678-9101-1121-314151617181",
    "code": "SOV",
    "name": "Sovetsky District",
    "regionImageUrl": "https://example.com/sovetsky.jpg"
}

```

---

### Testing with Swagger

1. Use the **GET All Regions** endpoint to retrieve existing region IDs.
2. Select the **PUT Update Region** endpoint.
3. Provide the region ID in the URL and the updated details in the request body.
4. Execute the request and verify the changes by calling the **GET All Regions** endpoint again.

---

### Notes

- **Validation:** Ensure proper validation of input to prevent invalid updates.
- **Tracking Changes:** The `DbContext` automatically tracks changes to entities loaded from the database, making explicit updates unnecessary before calling `SaveChanges()`.