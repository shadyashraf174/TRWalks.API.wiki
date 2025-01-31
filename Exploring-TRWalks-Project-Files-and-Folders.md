# **ASP.NET Core Project Overview**

---

### **1. Visual Studio Interface**

- **Left-hand Side:** Main area for coding the API.
- **Right-hand Side:** Solution Explorer.
    - If closed accidentally, reopen via `View > Solution Explorer`.

### **2. Solution and Project Files**

- **Solution File:**
    - Represents the architecture for organizing projects in Visual Studio.
    - Example: A solution named `TRWalks` may contain:
        - `TRWalks.API` project.
        - `TRWalks.Web` project.
- **Project File:**
    - Contains files and folders specific to a single project.
    - File format: `<ProjectName>.csproj` (e.g., `TRWalks.API.csproj`).
    - Includes properties like:
        - Target framework (e.g., `.NET 8.0`).
        - Nullable reference types.
        - Implicit Usings.
    - NuGet package references are added here.

### **3. Key Files and Folders**

1. **`launchSettings.json`**
    - Located in the **Properties** folder.
    - Contains launch-related information such as:
        - **Profiles**: HTTP, HTTPS, IIS Express.
        - **Application URLs**:
            - Example: [`https://localhost:7275/`](https://localhost:7275/) (HTTPS), [`http://localhost:5125/`](http://localhost:5125/) (HTTP).
        - Selected browser (e.g., Firefox) is customizable in the dropdown menu.
2. **`Controllers` Folder**
    - Stores endpoint/controller files for the application.
    - Detailed usage covered in later videos.
3. **`appsettings.json`**
    - Used for application configuration:
        - Log levels (default: Information).
        - Connection strings to databases.
        - Environment-specific variables.
4. **`Program.cs`**
    - **Entry Point** of the application.
    - Functions:
        - Add dependencies via **Dependency Injection**.
            - Dependencies are registered in the builder object.
        - Configure the **HTTP request pipeline**:
            - Middleware configuration (e.g., HTTPS redirection, authorization, controller mapping).
        - Run the application.

### **4. Program.cs File Workflow**

1. **Builder Creation:**
    - Adds services (dependencies) to the builder object.
    - Services are injected for later use in the application.
2. **Request Pipeline Configuration:**
    - Middleware setup:
        - HTTPS redirection.
        - Authorization.
        - Controller mapping.
3. **Application Execution:**
    - Middleware processes requests/responses.
    - Controllers respond to triggered actions.

### **5. Middleware**

- Middleware is software that handles requests/responses in the HTTP pipeline.
- Default middleware includes:
    - HTTPS redirection.
    - Authorization.
    - Mapping controllers.