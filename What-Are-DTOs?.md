# **DTOs (Data Transfer Objects)**

are simple objects designed to transfer data between different layers of an application. They typically contain a subset of the properties from a domain object or entity, used to send data over the network or between application layers.

---

### Key Differences Between DTOs and Domain Models

- **Domain Models** are tightly coupled with the database schema, used to map tables in the database to application models (Entity Framework Core in this case).
- **DTOs** are designed to match specific business requirements and are not tightly coupled with the database schema, ensuring separation of concerns.

---

### How DTOs Are Used in TRWalks

- The API interacts with a database through domain models.
- **Data sent to the client**: The data returned to the client is mapped from domain models to DTOs.
- **Data received from the client**: The API receives a DTO, converts it into a domain model, and then updates the database via Entity Framework Core.

---

### Benefits of Using DTOs

1. **Separation of Concerns**:
    - Keeps the domain models separate from the API and client layers.
    - Helps prevent tight coupling between the database schema and the client.
2. **Improved Performance**:
    - DTOs allow for transferring only the necessary data, reducing the load on both the client and server.
    - For example, only the region name might be sent instead of the entire region object.
3. **Security**:
    - DTOs limit the data exposed to the client, reducing the risk of sensitive information leaks.
4. **Versioning**:
    - DTOs can be versioned independently of domain models, enabling updates to the API without breaking the client application.
5. **Flexibility**:
    - Allows changes to the domain model without affecting the API contract, ensuring that the client’s expectations are maintained even with backend updates.