# **Get All Walks Implementation**

This guide explains how to implement a method in your [ASP.NET](http://asp.net/) Core Web API project to retrieve all records from the `Works` table using HTTP GET.

---

### **1. Create the Controller Method**

1. Add a new action method in the `WorksController`:
    - Name: `GetAll`
    - Return Type: `Task<IActionResult>`
    - Decorate it with the `[HttpGet]` attribute.
    - Endpoint: `GET /api/works`
    
    ```
    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var walksDomainModel = await _walkRepository.GetAllAsync();
        return Ok(_mapper.Map<List<WalkDTO>>(walksDomainModel));
    }
    
    ```
    

---

### **2. Define the Repository Method**

1. Open `IWalkRepository`.
2. Add a method to retrieve all `Walk` records:
    - Name: `GetAllAsync`
    - Return Type: `Task<List<Walk>>`
    
    ```
    Task<List<Walk>> GetAllAsync();
    
    ```
    

---

### **3. Implement the Repository Method**

1. Open the `WalkRepository` class.
2. Implement the `GetAllAsync` method:
    - Use Entity Framework's `DbContext` to fetch data.
    - Utilize `ToListAsync()` for asynchronous operations.
    
    ```
    public async Task<List<Walk>> GetAllAsync()
    {
        return await _dbContext.Walks.ToListAsync();
    }
    
    ```
    

---

### **4. Map Domain Models to DTOs**

1. Use AutoMapper to map domain models (`Walk`) to data transfer objects (DTOs).
    - Ensure `Walk` to `WalkDTO` mapping is defined in the AutoMapper profile.
    
    ```
    return Ok(_mapper.Map<List<WalkDTO>>(walksDomainModel));
    
    ```
    

---

### **5. Testing the Endpoint**

1. Run the application and navigate to the Swagger UI.
2. Expand the `GET /api/works` endpoint.
3. Click **Try it out** and then **Execute**.
4. Verify the response:
    - Status Code: `200 OK`
    - Payload: List of `WalkDTO` objects with corresponding data.