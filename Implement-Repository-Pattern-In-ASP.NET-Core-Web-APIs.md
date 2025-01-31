# Step-by-Step Implementation

### **1. Create the Repository Interface**

- Add a `Repositories` folder in your project.
    - Right-click on the project in the Solution Explorer → Add → New Folder → Name it `Repositories`.
- Inside the `Repositories` folder:
    - Add an interface file named `IRegionRepository`.
    - Define the required methods in the interface. Example:
        
        ```
        using System.Collections.Generic;
        using System.Threading.Tasks;
        using TRWalks.Domain.Models; // Adjust namespace as necessary.
        
        public interface IRegionRepository
        {
            Task<List<Region>> GetAllAsync();
        }
        
        ```
        

### **2. Create the Repository Implementation**

- Add a new class named `SQLRegionRepository` to the `Repositories` folder.
    - Implement the `IRegionRepository` interface.
    - Inject the `DbContext` using constructor injection. Example:
        
        ```
        using System.Collections.Generic;
        using System.Threading.Tasks;
        using Microsoft.EntityFrameworkCore;
        using TRWalks.Data; // Adjust namespace as necessary.
        using TRWalks.Domain.Models; // Adjust namespace as necessary.
        
        public class SQLRegionRepository : IRegionRepository
        {
            private readonly TRWalksDbContext _dbContext;
        
            public SQLRegionRepository(TRWalksDbContext dbContext)
            {
                _dbContext = dbContext;
            }
        
            public async Task<List<Region>> GetAllAsync()
            {
                return await _dbContext.Regions.ToListAsync();
            }
        }
        
        ```
        

### **3. Register the Repository in Dependency Injection**

- Open the `Program.cs` file.
- Add the repository to the DI container:
    
    ```
    builder.Services.AddScoped<IRegionRepository, SQLRegionRepository>();
    
    ```
    

### **4. Modify the Controller to Use the Repository**

- Inject the `IRegionRepository` into the controller. Example for `RegionController`:
    
    ```
    using Microsoft.AspNetCore.Mvc;
    using TRWalks.Repositories; // Adjust namespace as necessary.
    using System.Threading.Tasks;
    
    [ApiController]
    [Route("[controller]")]
    public class RegionController : ControllerBase
    {
        private readonly IRegionRepository _regionRepository;
    
        public RegionController(IRegionRepository regionRepository)
        {
            _regionRepository = regionRepository;
        }
    
        [HttpGet]
        public async Task<IActionResult> GetAllRegions()
        {
            var regions = await _regionRepository.GetAllAsync();
            return Ok(regions);
        }
    }
    
    ```