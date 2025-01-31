[[Introduction To Model Validations]]

This section provides an overview of model validation in [ASP.NET](http://asp.net/) Core. It explains how validation rules ensure that the data sent by the client meets the expected criteria before it reaches the application logic. The section covers the importance of validations, common attributes like `[Required]`, `[MaxLength]`, and `[Range]`, and their role in maintaining robust APIs.

[[Adding Model Validations To Endpoints]]

Here, you'll learn how to incorporate model validations directly into your API endpoints. This section covers using `ModelState.IsValid` to check if the incoming data adheres to the validation rules and demonstrates how to handle validation errors gracefully by returning appropriate HTTP responses.

[[Custom Validate Model Attribute]]

This section dives into advanced techniques for improving code maintainability by creating a reusable **Custom Action Filter** for model validation. It provides a step-by-step guide to implementing and applying a `ValidateModelAttribute` class, which centralizes validation logic, reducing redundancy and keeping controller methods clean.

---

### Outcome

The implementing model validations and custom action filters. It highlights how these practices result in cleaner, more maintainable code, consistent validation logic across endpoints, and improved error handling for client requests.