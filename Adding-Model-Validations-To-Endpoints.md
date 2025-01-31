<html>
<body>
<!--StartFragment--><h1><strong>Model Validations in <a href="http://ASP.NET">ASP.NET</a> Core</strong></h1>
<h3><strong>Steps to Add Model Validations</strong></h3>
<h3><strong>1. Using Data Annotations</strong></h3>
<p>Data annotations are attributes applied to properties in <strong>DTO (Data Transfer Object)</strong> classes to specify validation rules.</p>
<h3>Example: <code>AddRegionRequestDTO</code></h3>
<pre><code>public class AddRegionRequestDTO
{
    [Required]
    [MinLength(3, ErrorMessage = &quot;Code must be at least 3 characters.&quot;)]
    [MaxLength(3, ErrorMessage = &quot;Code must not exceed 3 characters.&quot;)]
    public string Code { get; set; }

    [Required]
    [MaxLength(100, ErrorMessage = &quot;Name must not exceed 100 characters.&quot;)]
    public string Name { get; set; }

    public string? RegionImageURL { get; set; }
}

</code></pre>
<ul>
<li><strong>Required</strong>: Ensures the property is not null.</li>
<li><strong>MinLength/MaxLength</strong>: Enforces string length constraints.</li>
<li><strong>ErrorMessage</strong>: Customizes the validation error message.</li>
</ul>
<hr>
<h3><strong>2. Validating Models in Controllers</strong></h3>
<p>Use the <code>ModelState.IsValid</code> property to check if the incoming data satisfies validation rules.</p>
<h3>Example: Validating in <code>RegionsController</code></h3>
<pre><code>[HttpPost]
public IActionResult CreateRegion([FromBody] AddRegionRequestDTO request)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    // Proceed with creating the region
    return Ok();
}

</code></pre>
<ul>
<li><code>ModelState.IsValid</code> returns <code>false</code> if any validation fails.</li>
<li>A <strong>400 Bad Request</strong> is returned with validation errors.</li>
</ul>
<hr>
<h3><strong>3. Testing Validations</strong></h3>
<p>You can test the validations by sending incorrect data to your API and observing the responses.</p>
<ul>
<li><strong>Example Scenarios:</strong>
<ul>
<li>Sending a <code>Code</code> shorter or longer than 3 characters.</li>
<li>Omitting the <code>Name</code> field.</li>
</ul>
</li>
<li><strong>Response for Invalid Input:</strong></li>
</ul>
<pre><code>{
  &quot;errors&quot;: {
    &quot;Code&quot;: [
      &quot;Code must not exceed 3 characters.&quot;
    ]
  }
}

</code></pre>
<hr>
<h3><strong>4. Extending Validations</strong></h3>
<p><a href="http://ASP.NET">ASP.NET</a> Core supports additional validation attributes like:</p>
<ul>
<li><strong>Range</strong>: Validates numerical ranges.</li>
<li><strong>RegularExpression</strong>: Matches input against a regex pattern.</li>
<li><strong>Custom Validation</strong>: Implement custom validation logic.</li>
</ul>
<h3>Example: Adding <code>Range</code> Validation</h3>
<pre><code>[Range(0, 50000, ErrorMessage = &quot;Length must be between 0 and 50,000 meters.&quot;)]
public int Length { get; set; }

</code></pre>
<hr>
<h3><strong>5. Validating Update Operations</strong></h3>
<p>Apply similar validations to update requests by reusing the DTO validations.</p>
<h3>Example: <code>UpdateRegionRequestDTO</code></h3>
<pre><code>public class UpdateRegionRequestDTO : AddRegionRequestDTO
{
    // Additional properties specific to updates, if any
}

</code></pre>
<hr>
<h3><strong>Common Validation Attributes</strong></h3>

Attribute | Description | Example
-- | -- | --
Required | Field cannot be null or empty. | [Required]
MinLength | Minimum length for strings. | [MinLength(3)]
MaxLength | Maximum length for strings. | [MaxLength(100)]
Range | Validates a range of values for numbers or dates. | [Range(1, 100)]
RegularExpression | Matches a regex pattern. | [RegularExpression(@"^\\d+$")]
Custom Validation | Allows custom validation logic. | [CustomValidation(typeof(MyValidator), "Method")]


<hr>
<h3><strong>Conclusion</strong></h3>
<p>Model validations provide a powerful way to ensure data integrity in your <a href="http://ASP.NET">ASP.NET</a> Core applications. By combining <strong>data annotations</strong> and <code>ModelState</code>, you can enforce constraints and handle invalid data gracefully.</p>
<!-- notionvc: 122fd8ec-4f2c-438e-bc72-76cbd46442a9 --><!--EndFragment-->
</body>
</html># **Model Validations in [ASP.NET](http://asp.net/) Core**

### **Steps to Add Model Validations**

### **1. Using Data Annotations**

Data annotations are attributes applied to properties in **DTO (Data Transfer Object)** classes to specify validation rules.

### Example: `AddRegionRequestDTO`

```
public class AddRegionRequestDTO
{
    [Required]
    [MinLength(3, ErrorMessage = "Code must be at least 3 characters.")]
    [MaxLength(3, ErrorMessage = "Code must not exceed 3 characters.")]
    public string Code { get; set; }

    [Required]
    [MaxLength(100, ErrorMessage = "Name must not exceed 100 characters.")]
    public string Name { get; set; }

    public string? RegionImageURL { get; set; }
}

```

- **Required**: Ensures the property is not null.
- **MinLength/MaxLength**: Enforces string length constraints.
- **ErrorMessage**: Customizes the validation error message.

---

### **2. Validating Models in Controllers**

Use the `ModelState.IsValid` property to check if the incoming data satisfies validation rules.

### Example: Validating in `RegionsController`

```
[HttpPost]
public IActionResult CreateRegion([FromBody] AddRegionRequestDTO request)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    // Proceed with creating the region
    return Ok();
}

```

- `ModelState.IsValid` returns `false` if any validation fails.
- A **400 Bad Request** is returned with validation errors.

---

### **3. Testing Validations**

You can test the validations by sending incorrect data to your API and observing the responses.

- **Example Scenarios:**
    - Sending a `Code` shorter or longer than 3 characters.
    - Omitting the `Name` field.
- **Response for Invalid Input:**

```
{
  "errors": {
    "Code": [
      "Code must not exceed 3 characters."
    ]
  }
}

```

---

### **4. Extending Validations**

[ASP.NET](http://asp.net/) Core supports additional validation attributes like:

- **Range**: Validates numerical ranges.
- **RegularExpression**: Matches input against a regex pattern.
- **Custom Validation**: Implement custom validation logic.

### Example: Adding `Range` Validation

```
[Range(0, 50000, ErrorMessage = "Length must be between 0 and 50,000 meters.")]
public int Length { get; set; }

```

---

### **5. Validating Update Operations**

Apply similar validations to update requests by reusing the DTO validations.

### Example: `UpdateRegionRequestDTO`

```
public class UpdateRegionRequestDTO : AddRegionRequestDTO
{
    // Additional properties specific to updates, if any
}

```

---

### **Common Validation Attributes**

| Attribute | Description | Example |
| --- | --- | --- |
| `Required` | Field cannot be null or empty. | `[Required]` |
| `MinLength` | Minimum length for strings. | `[MinLength(3)]` |
| `MaxLength` | Maximum length for strings. | `[MaxLength(100)]` |
| `Range` | Validates a range of values for numbers or dates. | `[Range(1, 100)]` |
| `RegularExpression` | Matches a regex pattern. | `[RegularExpression(@"^\d+$")]` |
| `Custom Validation` | Allows custom validation logic. | `[CustomValidation(typeof(MyValidator), "Method")]` |

---

### **Conclusion**

Model validations provide a powerful way to ensure data integrity in your [ASP.NET](http://asp.net/) Core applications. By combining **data annotations** and `ModelState`, you can enforce constraints and handle invalid data gracefully.