# **Configuring Routing for TRWalks API**

Routing is a critical feature in [ASP.NET](http://asp.net/) Core Web APIs, enabling the framework to match incoming HTTP requests to the appropriate controller actions. This ensures the correct handling of user requests based on the URL pattern and HTTP method.

---

### **Overview of Routing**

Routing in [ASP.NET](http://asp.net/) Core Web APIs involves:

1. **Mapping URLs to Controllers:** The URL's resource part matches the corresponding controller.
2. **Selecting the Action Method:** The HTTP verb (e.g., GET, POST, DELETE) and any additional parameters guide the framework to the appropriate action method within the controller.

---

### **Example: Deleting a Resource**

Consider a scenario where a user deletes a product.

**URL:**

[`http://localhost:1234/api/products/2`](http://localhost:1234/api/products/2)

Here’s how routing works step-by-step:

1. **Matching the Controller:**
    - The URL segment `/products` corresponds to a controller named `ProductsController`.
    - This controller is responsible for handling all product-related actions.
2. **HTTP Verb:**
    - The HTTP DELETE verb in the request matches the `[HttpDelete]` attribute in the controller's delete action method.
3. **Extracting Parameters:**
    - The number `2` in the URL is the ID of the product to be deleted.
    - This value is passed as an argument to the `Delete(int id)` method in the controller.
4. **Executing the Action:**
    - The delete method processes the request, uses the provided ID, and removes the product from the database.

---

### **Code Example**

**Controller Code:**

```
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        // Example: Deleting product logic
        var product = _productService.GetProductById(id);
        if (product == null)
        {
            return NotFound(); // Return 404 if product is not found
        }

        _productService.DeleteProduct(id); // Call service to delete the product
        return NoContent(); // Return 204 No Content on successful deletion
    }
}

```

---

### **Key Components of Routing**

1. **Route Attribute:** `[Route("api/[controller]")]`
    - Defines the base route for the controller, e.g., `/api/products`.
2. **HTTP Verb Attribute:** `[HttpDelete("{id}")]`
    - Specifies the HTTP method (DELETE) and the route parameter (`{id}`).
3. **Dynamic Parameter Matching:**
    - `{id}` in the route dynamically matches the value in the URL and passes it to the method as an argument.

---

### **Routing in TRWalks**

For my **TRWalks** project:

- **Example Use Case:** Deleting a walking tour record.
- **URL Format:**[`http://localhost:1234/api/walks/{id](http://localhost:1234/api/walks/%7Bid)}`

**Example Controller Code:**

```
[ApiController]
[Route("api/[controller]")]
public class WalksController : ControllerBase
{
    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var walk = _walkService.GetWalkById(id);
        if (walk == null)
        {
            return NotFound();
        }

        _walkService.DeleteWalk(id);
        return NoContent();
    }
}

```

---

By understanding and implementing routing, the TRWalks API can effectively handle user requests, ensuring actions like retrieving, updating, and deleting walking tours are seamless and intuitive.