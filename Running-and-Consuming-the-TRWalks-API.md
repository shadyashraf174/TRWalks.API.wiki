# Running and Consuming the API

---

## **Getting Started**

1. **Build the Solution**:
    - Press `Ctrl + Shift + B` or navigate to **Build > Build Solution**.

---

## **Running the API**

1. **Start the API**:
    - Click the green play button (`Run`) in Visual Studio or press `F5`.
    - The browser will open with the API URL, typically something like:
        
        ```
        https://localhost:/swagger/index.html
        
        ```
        
    - Note: Your port number is defined in the `launchSettings.json` file.
2. **Swagger Interface**:
    - Swagger is automatically set up for API documentation and testing.

---

## **Default Endpoints**

The default template includes:

- **Weather Forecast Controller**:
    - **Endpoint**: `GET /weatherforecast`
    - **Response**: Mock weather data for demonstration purposes.

---

## **Creating a New Endpoint**

1. **Add a Controller**:
    - Right-click the **Controllers** folder in Solution Explorer.
    - Select **Add > Controller > API Controller - Empty**.
    - Name the controller (e.g., `StudentsController`).
2. **Define an Action Method**:
    - Example: A `GET` method returning a list of students:
        
        ```
        [HttpGet]
        public IActionResult GetAllStudents()
        {
            var studentNames = new[] { "Alice", "Bob", "Charlie" };
            return Ok(studentNames);
        }
        
        ```
        
    - The URL for this endpoint will be:
        
        ```
        https://localhost:/api/students
        
        ```
        
3. **Run the API**:
    - Restart the API to see the new endpoint appear in Swagger.

---

## **Testing the API**

### Using [[Swagger]]

1. Open the Swagger interface at:
    
    ```
    https://localhost:/swagger/index.html
    
    ```
    
2. Find your endpoint (e.g., `/api/students`).
3. Click **Try it out** and then **Execute** to test.

### **Using [[Postman]]**

1. Download and install [Postman](https://www.postman.com/).
2. Create a new request:
    - **Method**: GET
    - **URL**: [`https://localhost](https://localhost/):/api/students`
3. Click **Send** to test the endpoint.

---

## **Expanding the API**

1. Add additional controllers and methods for new resources (e.g., tours, locations).
2. Define the route, HTTP verb, and return type for each action method.
3. Test using Swagger or Postman.

Example: Adding a `POST` method to add a new student.

```
[HttpPost]
public IActionResult AddStudent([FromBody] string studentName)
{
    // Add logic to save the student name.
    return CreatedAtAction(nameof(GetAllStudents), new { id = studentName });
}

```

---

## **Troubleshooting**

- **Port conflicts**:
    - Check the `launchSettings.json` file and modify the port number.
- **Swagger not loading**:
    - Ensure the API is running and no syntax errors exist.
- **CORS issues**:
    - Configure CORS in `Startup.cs` or `Program.cs`.