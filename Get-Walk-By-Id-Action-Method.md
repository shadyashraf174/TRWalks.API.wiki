# **Get Walk By ID Endpoint**

### **Purpose**

The `GetWalkById` action method retrieves a specific walk from the database based on its unique identifier (ID). This method is essential for fetching detailed information about a walk, including its associated region and difficulty level.

---

### **Endpoint Details**

- **HTTP Method**: `GET`
- **Endpoint URL**: `/api/walks/{id}`
- **Parameters**:
    - `id` (GUID): The unique identifier of the walk to retrieve.

---

### **Implementation**

1. **Action Method in Controller**
    - Created an `async` method in the `WalksController` named `GetWalkById`.
    - Annotated the method with `[HttpGet("{id}")]`.
    - The `id` parameter is mapped from the route using `[FromRoute]`.
    
    ```
    [HttpGet("{id}")]
    public async Task<IActionResult> GetWalkById([FromRoute] Guid id)
    {
        var walkDomainModel = await _walkRepository.GetWalkByIdAsync(id);
        if (walkDomainModel == null)
        {
            return NotFound();
        }
        return Ok(_mapper.Map<WalkDto>(walkDomainModel));
    }
    
    ```
    
2. **Repository Interface**
    - Defined a `GetWalkByIdAsync` method in the `IWalkRepository` interface.
    - The method returns a nullable `Task<Walk>` to account for the possibility of no matching walk.
    
    ```
    Task<Walk?> GetWalkByIdAsync(Guid id);
    
    ```
    
3. **Repository Implementation**
    - Implemented the method in `SqlWalkRepository` to retrieve the walk from the database, including its associated `Region` and `Difficulty`.
    
    ```
    public async Task<Walk?> GetWalkByIdAsync(Guid id)
    {
        return await _dbContext.Walks
            .Include(w => w.Difficulty)
            .Include(w => w.Region)
            .FirstOrDefaultAsync(w => w.Id == id);
    }
    
    ```
    

---

### **Testing**

1. **Run the Application**
    
    Start the application and navigate to the Swagger UI or use Postman to test the endpoint.
    
2. **Test Steps**
    - Use the `GET /api/walks/{id}` endpoint.
    - Provide an existing walk ID from the database.
3. **Error Response**
    
    If no walk matches the provided ID:
    
    - **Response Code**: `404 Not Found`
