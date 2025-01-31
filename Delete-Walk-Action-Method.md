# Delete Walk by ID

This page explains the implementation of the **Delete Walk by ID** feature in the TRWalks API.

---

## **Feature Description**

The **Delete Walk by ID** feature enables the removal of a walk record from the database using its unique identifier.

---

## **Implementation Steps**

### 1. **Define the API Endpoint**

- HTTP Verb: `DELETE`
- URL Pattern: `/api/walks/{id}`

---

### 2. **Add Method in the Controller**

In the `WalksController`, define the `DeleteWalkById` method:

```
[HttpDelete]
[Route("{id:guid}")]
public async Task<IActionResult> DeleteWalkById([FromRoute] Guid id)
{
    var deletedWalkDomainModel = await _walkRepository.DeleteAsync(id);

    if (deletedWalkDomainModel == null)
    {
        return NotFound();
    }

    var deletedWalkDto = _mapper.Map<WalkDto>(deletedWalkDomainModel);
    return Ok(deletedWalkDto);
}

```

- Annotate with `[HttpDelete]` to indicate a DELETE operation.
- Use the route parameter `{id}` to specify the walk ID.

---

### 3. **Define Repository Interface Method**

In the `IWalkRepository`, define the method signature:

```
Task<Walk?> DeleteAsync(Guid id);

```

- The method returns a nullable `Walk` object to handle cases where the walk doesn't exist.

---

### 4. **Implement Repository Method**

In the `SqlWalkRepository`, implement the `DeleteAsync` method:

```
public async Task<Walk?> DeleteAsync(Guid id)
{
    var existingWalk = await _dbContext.Walks.FirstOrDefaultAsync(x => x.Id == id);

    if (existingWalk == null)
    {
        return null;
    }

    _dbContext.Walks.Remove(existingWalk);
    await _dbContext.SaveChangesAsync();
    return existingWalk;
}

```

- Query the database to check if the walk exists.
- If it doesn't exist, return `null`.
- Use `_dbContext.Walks.Remove` to delete the record.
- Save the changes with `_dbContext.SaveChangesAsync`.

---

### 5. **Test the API**

1. **Run the API** and open the Swagger UI.
2. Navigate to the **DELETE /api/walks/{id}** endpoint.
3. Click **Try it Out** and input an existing walk's ID.
4. Execute the request:
    - If successful, you should receive a `200 OK` response with the deleted walk details.
    - If the walk doesn't exist, you should receive a `404 Not Found` response.

---

## **Validation Checks**

1. Ensure the walk ID exists in the database before attempting deletion.
2. If the walk ID doesn't exist, return a `404 Not Found` response.

---

## **Example**

### Request

```
DELETE /api/walks/123e4567-e89b-12d3-a456-426614174000

```

### Response (Success)

```
200 OK
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "Nature Trail",
  "description": "A scenic walk through the forest.",
  "lengthInKm": 5.0,
  "walkImageUrl": "http://example.com/image.jpg",
  "difficultyId": "234e4567-e89b-12d3-a456-426614174001",
  "regionId": "345e4567-e89b-12d3-a456-426614174002"
}

```

### Response (Not Found)

```
404 Not Found

```

---

## **Conclusion**

The **Delete Walk by ID** feature is now fully implemented and tested, completing the CRUD operations for the WalksController. This method ensures a clean deletion process with proper validations and responses.