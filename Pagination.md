# Pagination in [ASP.NET](http://asp.net/) Core Web API

We will explore how to implement pagination in an [ASP.NET](http://asp.net/) Core Web API, an important feature for limiting the amount of data returned to the client. Pagination helps divide large datasets into smaller, more manageable chunks, improving the performance and usability of the API.

### **What is Pagination?**

Pagination is a method used in APIs to limit the number of results returned in one request. By dividing the data into smaller pages, clients can request specific pages of data, making it easier to consume and navigate. Here's how it works:

- **Page Number**: The page of data that the client wants to retrieve.
- **Page Size**: The number of items to be returned per page.

### **Example of Pagination**

Consider an array of alphabets from **A to Z** (26 items). We want to paginate this dataset. For example:

- **Page 1, Page Size 5**: The first five results: A, B, C, D, E.
- **Page 2, Page Size 5**: The next five results: F, G, H, I, J.
- **Page 2, Page Size 3**: The next three results after skipping the first three (A, B, C): D, E, F.

### **Implementing Pagination in [ASP.NET](http://asp.net/) Core**

To implement pagination in your [ASP.NET](http://asp.net/) Core Web API, follow these steps:

1. **Accept Query Parameters for Pagination**
    
    Modify the API method to accept `pageNumber` and `pageSize` as query parameters.
    
    ```
    public async Task<IActionResult> GetAllWorks([FromQuery] int pageNumber = 1, [FromQuery] int pageSize = 1000)
    
    ```
    
2. **Pass Pagination Parameters to Repository**
    
    After filtering and sorting, pass the `pageNumber` and `pageSize` parameters to the repository for querying the data.
    
3. **Skip and Take Logic for Pagination**
    
    Pagination is based on the formula:
    
    `Skip X results and take Y results`.
    
    - **Skip**: The number of items to skip is calculated as `(pageNumber - 1) * pageSize`.
    - **Take**: This is simply the page size.
    
    Example:
    
    ```
    var skipResults = (pageNumber - 1) * pageSize;
    var pagedResults = repository.Skip(skipResults).Take(pageSize);
    
    ```
    
4. **Update the Controller Method**
    
    Pass the `pageNumber` and `pageSize` to the repository after filtering and sorting:
    
    ```
    var results = await _repository.GetAllAsync(pageNumber, pageSize);
    
    ```
    

### **Testing Pagination**

Once the pagination implementation is complete, test it using the API's endpoint:

- **Try it Out**: Use the page number and page size parameters to request data.
- **Example Test**:
    - Page Number: 1, Page Size: 5 — Execute the query to get the first 5 results.
    - Page Number: 2, Page Size: 5 — Execute the query to get the next 5 results.

### **Edge Cases**

- **No Data on Next Page**: If there are fewer results than the requested page size, the API should return only the available results.
- **Empty Page**: Requesting a page that exceeds the available number of records should return an empty result set.

### **Benefits of Pagination**

- **Performance**: Reduces the load on both the server and the client by sending smaller, paginated responses.
- **Scalability**: Allows APIs to efficiently handle large datasets, ensuring that the application remains responsive even with a growing database.