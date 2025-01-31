# Creating the Walks Endpoint

This guide explains how to create the **Walks endpoint** for your [ASP.NET](http://asp.net/) Core Web API. It includes steps to add a controller, create request DTOs, implement the repository, and enable CRUD operations.

---

## 1. **Create the Walks Controller**

1. Navigate to the `Controllers` folder.
2. Right-click and select **Add** → **New Controller**.
3. Choose **API Controller - Empty**, and click **Add**.
4. Rename the controller to `WalksController`.

### Default Attributes

- `[ApiController]`: Identifies it as an API controller.
- `[Route("api/[controller]")]`: Routes HTTP requests to the controller.

---

## 2. **Define the POST Endpoint**

The `POST` method is used to create a new walk.

### Add an Asynchronous Method

Add the following method in the `WalksController`:

```
[HttpPost]
public async Task<IActionResult> CreateWalk([FromBody] AddWalkRequestDTO request)
{
    // Mapping the request DTO to the domain model
    var walkDomainModel = _mapper.Map<Walk>(request);

    // Saving the walk in the database
    var createdWalk = await _walkRepository.CreateAsync(walkDomainModel);

    // Returning a response
    return Ok(createdWalk);
}

```

---

## 3. **Create the Request DTO**

Add a DTO class for handling input parameters:

1. Navigate to the `DTOs` folder.
2. Right-click and select **Add** → **Class**.
3. Name the file `AddWalkRequestDTO.cs`.
4. Define properties:

```
public class AddWalkRequestDTO
{
    public string Name { get; set; }
    public string Description { get; set; }
    public double LengthInKm { get; set; }
    public string? WalkImageUrl { get; set; }
    public Guid DifficultyId { get; set; }
    public Guid RegionId { get; set; }
}

```

---

## 4. **Configure AutoMapper**

Update the AutoMapper profile to map the DTO to the domain model.

1. Open `Mappings/AutoMapperProfiles.cs`.
2. Add the following mapping:

```
CreateMap<AddWalkRequestDTO, Walk>().ReverseMap();

```

---

## 5. **Create the Repository**

Repositories handle database operations.

### 5.1 Define the Interface

1. Navigate to the `Repositories` folder.
2. Add a new file named `IWalkRepository.cs`.
3. Define the interface:

```
public interface IWalkRepository
{
    Task<Walk> CreateAsync(Walk walk);
}

```

### 5.2 Implement the Interface

1. Add a new file named `SQLWalkRepository.cs`.
2. Implement the methods:

```
public class SQLWalkRepository : IWalkRepository
{
    private readonly TRWalksDbContext _dbContext;

    public SQLWalkRepository(TRWalksDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task<Walk> CreateAsync(Walk walk)
    {
        await _dbContext.Walks.AddAsync(walk);
        await _dbContext.SaveChangesAsync();
        return walk;
    }
}

```

---

## 6. **Register the Repository**

1. Open `Program.cs`.
2. Add the repository to the DI container:

```
builder.Services.AddScoped<IWalkRepository, SQLWalkRepository>();

```

---

## 7. **Test the Endpoint**

Use tools like **Postman** or **Swagger** to test the `POST /api/walks` endpoint:

- Provide the necessary data in the request body:
    
    ```
    {
        "name": "River Walk",
        "description": "A scenic river-side walk.",
        "lengthInKm": 5.5,
        "difficultyId": "GUID",
        "regionId": "GUID"
    }
    
    ```
    
- Verify that the response contains the created walk.