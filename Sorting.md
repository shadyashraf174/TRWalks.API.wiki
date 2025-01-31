# Sorting in [ASP.NET](http://asp.net/) Core Web API

Sorting is a common requirement in [ASP.NET](http://asp.net/) Core Web APIs when clients need to retrieve data in a specific order. In this section, we'll walk through how to implement sorting in your Web API.

### Sorting Example

Consider a list of countries returned in a random order. Clients may need to request the list in a sorted order based on a particular column, such as the country's name. Additionally, they may want to specify the order of sorting: ascending or descending.

For example:

- **Ascending Order**: India comes before the United States.
- **Descending Order**: United States comes before India.

### Implementation

### **1. Modify the Controller**

In the controller, the `GetAll` method needs to accept additional query parameters to enable sorting:

- **`sortBy`**: Specifies the column to sort by (e.g., `name`).
- **`isAscending`**: Specifies whether the sorting is in ascending or descending order (default is `true` for ascending).

```
public async Task<ActionResult<List<Work>>> GetAllWorks([FromQuery] string sortBy, [FromQuery] bool? isAscending = true)
{
    // Sort the result based on the query parameters
}

```

### **2. Modify the Repository Method**

In the repository, update the method to accept the `sortBy` and `isAscending` parameters. These parameters will dictate how the results are sorted after any filtering is applied.

```
public async Task<List<Work>> GetAllWorks(string sortBy = null, bool? isAscending = true)
{
    // Sorting logic here
    if (!string.IsNullOrWhiteSpace(sortBy))
    {
        if (sortBy.Equals("name", StringComparison.OrdinalIgnoreCase))
        {
            return isAscending == true ? works.OrderBy(x => x.Name).ToList() : works.OrderByDescending(x => x.Name).ToList();
        }
        else if (sortBy.Equals("length", StringComparison.OrdinalIgnoreCase))
        {
            return isAscending == true ? works.OrderBy(x => x.Length).ToList() : works.OrderByDescending(x => x.Length).ToList();
        }
    }
    return works;
}

```

### **3. Handling Query Parameters in Swagger**

To allow users to specify sorting directly from the Swagger UI:

- Use `sortBy` to specify the sorting column (e.g., `name`, `length`).
- Use `isAscending` to specify whether the result should be sorted in ascending or descending order.

For example:

```
GET /api/works?sortBy=name&isAscending=true

```

### Testing the Sorting Functionality

### **1. Default Unsorted Result**

Execute the `GET all works` query without any filters or sorting. You will receive an unsorted list.

### **2. Sorted by Name in Ascending Order**

If you specify `sortBy=name&isAscending=true`, the results will be sorted alphabetically by the name in ascending order.

### **3. Sorted by Name in Descending Order**

If you specify `sortBy=name&isAscending=false`, the results will be sorted alphabetically by the name in descending order.

### Conclusion

This sorting implementation allows you to sort API results by different columns and in either ascending or descending order based on client input. This method can be extended to support additional columns as needed.