# **Creating a Connection String for TRWalks**

This guide explains how to create and configure a connection string in the TRWalks application to enable communication with an SQL Server database using Entity Framework Core.

---

### **Steps to Create a Connection String**

1. **Locate `appsettings.json`**
    - Open the `appsettings.json` file in your project.
2. **Define Connection Strings Section**
    - Add a new section called `ConnectionStrings` as an object in the JSON file.
    
    ```
    {
      "ConnectionStrings": {
        "TRWalksConnectionString": "Server=<YourServerName>;Database=TRWalksDB;Trusted_Connection=True;TrustServerCertificate=True;"
      }
    }
    
    ```
    
    - Replace `<YourServerName>` with your SQL Server instance name.
3. **Specify Connection Details**
    - **Server:** The name of the local SQL Server instance. You can find this by opening SQL Server Management Studio (SSMS) and copying the connected server name.
    - **Database:** Specify the name of the database to be created (e.g., `TRWalksDB`).
    - **Trusted Connection:** Set to `True` for integrated Windows authentication.
    - **TrustServerCertificate:** Set to `True` for trusting the server's SSL certificate.

---

### **Example Connection String**

```
"ConnectionStrings": {
  "TRWalksConnectionString": "Server=MY-PC\SQLEXPRESS;Database=TRWalksDB;Trusted_Connection=True;TrustServerCertificate=True;"
}

```

---

This connection string configuration ensures that your application can interact with the SQL Server database efficiently and securely.