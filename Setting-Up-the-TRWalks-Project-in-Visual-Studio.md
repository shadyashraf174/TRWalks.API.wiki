# Creating an ASP.Net Core Web API for TRWalks Project

---

### **Overview**

This guide outlines the steps to create an ASP.Net Core Web API for the *TRWalks* project, which will provide data about the walks and trails in Tomsk, Russia. It includes setting up the project, choosing a framework, and scaffolding the initial files.

---

### **Steps**

### 1. **Set Up the Project Folder**

- Create a folder for the project named **TRWalks**.
- This folder will serve as the location for the API and related files.

### 2. **Open Visual Studio**

- Launch Visual Studio.
- From the start page, click **"Create a New Project"**.

### 3. **Choose the Web API Template**

- Use filters to select:
    - Language: **C#**
    - Platform: **All Platforms**
    - Project Type: **Web**
- From the list, select the **ASP.Net Core Web API** template and click **Next**.

### 4. **Configure the Project**

- **Project Name**: `TRWalks.API`
- **Location**: Set to the folder created in step 1.
- **Solution Name**: `TRWalks`
    - The solution name allows you to manage multiple projects (e.g., TRWalks.API, TRWalks.Web.
- Click **Next**.

### 5. **Set Framework and Authentication**

- **Framework**: Select the latest version available (e.g., .NET 8 if available).
    - If the desired framework isn’t available, install it or update Visual Studio.
- **Authentication Type**: Select **None** (to implement authentication later).
- Keep other settings as defaults and click **Create**.

### 6. **Scaffolding Process**

- Visual Studio generates boilerplate files and folders:
    - `Controllers/`: For API endpoints.
    - `Program.cs`: Configures and runs the application.
    - `appsettings.json`: For application configuration.
    - Other default files supporting the project structure.

### **Additional Notes**

- Ensure your system has the **.NET SDK and runtime** matching the selected framework.
- For updates on project progress, visit my [GitHub](https://github.com/shadyashraf174).