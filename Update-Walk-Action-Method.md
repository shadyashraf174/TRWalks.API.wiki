## Update Walk by ID

This page provides detailed steps for implementing the **Update Walk by ID** feature in the TRWalks API.

---

## **Feature Description**

The **Update Walk by ID** feature allows users to update the details of an existing walk in the database using its unique ID. This involves sending a PUT request with the updated data.

---

## **Implementation Steps**

### 1. **Define the API Endpoint**

- HTTP Verb: `PUT`
- URL Pattern: `/api/walks/{id}`

---

### 2. **Create the Request DTO**

In the `Models` folder, create a class for the **Update Walk Request DTO**:

```
public class UpdateWalkRequestDto
{
    public string Name { get; set; }
    public string Description { get; set; }
    public double LengthInKm { get; set; }
    public string? WalkImageUrl { get; set; }
    public Guid DifficultyId { get; set; }
    public Guid RegionId { get; set; }
}

```

- This class excludes the `ID` as it cannot be updated.

---

### 3. **Add the Method in the Controller**

In the `WalksController`, add the `UpdateWalkById` method:

```
[HttpPut]
[Route("{id:guid}")]
public async Task<IActionResult> UpdateWalkById(
    [FromRoute] Guid id,
    [FromBody] UpdateWalkRequestDto requestDto)
{
    var domainModel = _mapper.Map<Walk>(requestDto);
    var updatedWalk = await _walkRepository.UpdateAsync(id, domainModel);

    if (updatedWalk == null)
    {
        return NotFound();
    }

    var updatedWalkDto = _mapper.Map<WalkDto>(updatedWalk);
    return Ok(updatedWalkDto);
}

```

---

### 4. **Add Mapping in AutoMapper Profiles**

In the `AutoMapperProfiles` class, add mappings:

```
CreateMap<UpdateWalkRequestDto, Walk>().ReverseMap();

```

---

### 5. **Define Repository Interface Method**

In the `IWalkRepository` interface, add the method definition:

```
Task<Walk?> UpdateAsync(Guid id, Walk walk);

```

---

### 6. **Implement Repository Method**

In the `SqlWalkRepository`, implement the method:

```
public async Task<Walk?> UpdateAsync(Guid id, Walk walk)
{
    var existingWalk = await _dbContext.Walks.FirstOrDefaultAsync(x => x.Id == id);
    if (existingWalk == null)
    {
        return null;
    }

    existingWalk.Name = walk.Name;
    existingWalk.Description = walk.Description;
    existingWalk.LengthInKm = walk.LengthInKm;
    existingWalk.WalkImageUrl = walk.WalkImageUrl;
    existingWalk.DifficultyId = walk.DifficultyId;
    existingWalk.RegionId = walk.RegionId;

    await _dbContext.SaveChangesAsync();
    return existingWalk;
}

```

---

### 7. **Test the API**

1. **Run the API** and open the Swagger UI.
2. Go to the **PUT /api/walks/{id}** endpoint.
3. Provide:
    - A valid `id` of an existing walk.
    - A request body with the updated data in JSON format:
        
        ```
        {
          "name": "Updated Walk Name",
          "description": "Updated Description",
          "lengthInKm": 6.0,
          "walkImageUrl": null,
          "difficultyId": "difficulty-guid",
          "regionId": "region-guid"
        }
        
        ```
        
4. Execute the request and confirm the response.

---

## **Validation Checks**

1. Ensure the walk ID exists in the database.
2. Validate required fields in the `UpdateWalkRequestDto`.
3. Handle null values gracefully.

---

## **Example**

### Request

```
PUT /api/walks/123e4567-e89b-12d3-a456-426614174000
Content-Type: application/json

{
  "name": "New Walk Name",
  "description": "New Description",
  "lengthInKm": 5.5,
  "walkImageUrl": "http://example.com/image.jpg",
  "difficultyId": "234e4567-e89b-12d3-a456-426614174001",
  "regionId": "345e4567-e89b-12d3-a456-426614174002"
}

```

### Response

```
200 OK
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "New Walk Name",
  "description": "New Description",
  "lengthInKm": 5.5,
  "walkImageUrl": "http://example.com/image.jpg",
  "difficultyId": "234e4567-e89b-12d3-a456-426614174001",
  "regionId": "345e4567-e89b-12d3-a456-426614174002"
}

```

---

## **Conclusion**

The **Update Walk by ID** feature is now fully implemented and tested, enabling dynamic updates to walks' data.