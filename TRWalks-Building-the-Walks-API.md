[[Configuring Seed Data for TRWalks]]

Learn how to prepopulate the database with initial data using Entity Framework Core's seeding feature. This section explains the process of configuring seed data to ensure essential entities are available upon database creation.

[[Creating Walks Controller and Create New Walk Action Method]]

This section guides you through creating the WalksController and implementing the "Create New Walk" action. It includes detailed steps for setting up an HTTP POST method to add new walk entries to the database.

[[Fetching Walk Data]]

Understand how to fetch all walk records from the database using an HTTP GET method. This section describes setting up the endpoint, mapping domain models to DTOs, and returning a list of walks to the client.

[[Navigation Properties In Entity Framework]]

Explore how to utilize navigation properties in Entity Framework Core to fetch related data from linked tables. This section demonstrates setting up relationships between entities and including related data in API responses.

[[Get Walk By Id Action Method]]

Learn how to retrieve a specific walk record by its unique ID. This section explains how to set up the HTTP GET endpoint, handle cases where the walk ID doesn’t exist, and return appropriate responses.

[[Update Walk Action Method]]

This section details the implementation of the "Update Walk" action using an HTTP PUT method. It covers how to modify existing walk entries, validate inputs, and return updated walk details or errors.

[[Delete Walk Action Method]]

Understand how to implement the "Delete Walk" functionality. This section covers setting up the HTTP DELETE method, removing walk entries by ID, handling non-existent records, and returning appropriate success or error responses.

---

### **Outcome:**

By following these sections, you will have a comprehensive understanding of building and managing CRUD operations for the Walks API using [ASP.NET](http://asp.net/) Core and Entity Framework. Each action method is described with practical examples and best practices, ensuring a robust implementation of the API.