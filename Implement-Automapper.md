### **Key Concepts of AutoMapper**

1. **Purpose**:
    - Reduce repetitive code when mapping between domain models and DTOs.
    - Perform single-line mappings that are efficient and clean.
2. **Mapping Rules**:
    - **Automatic Mapping**: Maps properties if their names match exactly.
    - **Explicit Mapping**: Define mappings for properties with different names.
3. **Reverse Mapping**:
    - A convenient way to create bi-directional mappings between models.

---

### **Steps to Implement AutoMapper**

1. **Install the NuGet Package**:
    - Open **Manage NuGet Packages**.
    - Search for and install the `AutoMapper` package.
2. **Create a Mappings Folder**:
    - Add a folder named `Mappings` in the project.
3. **Create Mapping Profiles**:
    - Add a class (e.g., `AutomapperProfiles`) in the `Mappings` folder.
    - Inherit from the `Profile` class provided by AutoMapper.
    - Define mappings in the constructor using `CreateMap`:
        
        ```
        CreateMap<SourceType, DestinationType>().ReverseMap();
        
        ```
        
4. **Handle Non-Matching Properties**:
    - Use `ForMember` to explicitly define mappings for properties with different names:
        
        ```
        ForMember(dest => dest.Property, opt => opt.MapFrom(src => src.OtherProperty));
        
        ```
        
5. **Register AutoMapper in `Program.cs`**:
    - Add the profiles to the service container:
        
        ```
        builder.Services.AddAutoMapper(typeof(AutomapperProfiles));
        
        ```
        
6. **Inject and Use AutoMapper in Controllers**:
    - Inject `IMapper` in the controller's constructor:
        
        ```
        private readonly IMapper _mapper;
        
        public RegionsController(IMapper mapper)
        {
            _mapper = mapper;
        }
        
        ```
        
    - Replace manual mappings with:
        
        ```
        var dtos = _mapper.Map<List<DestinationType>>(sourceList);
        
        ```
        

---

### **Example Scenarios**

1. **Simple Matching Properties**:
    - If property names match, no additional configuration is required.
2. **Custom Property Mapping**:
    - Explicitly map properties when names differ:
        
        ```
        CreateMap<UserDTO, UserDomainModel>()
            .ForMember(dest => dest.Name, opt => opt.MapFrom(src => src.FullName));
        
        ```
        
3. **Using `ReverseMap`**:
    - Easily enable reverse conversions:
        
        ```
        CreateMap<UserDTO, UserDomainModel>().ReverseMap();
        
        ```
        
4. **Inject and Simplify in Controller**:
    - Old way:
        
        ```
        var dtos = sourceList.Select(source => new DTO { Property = source.Property }).ToList();
        
        ```
        
    - With AutoMapper:
        
        ```
        var dtos = _mapper.Map<List<DTO>>(sourceList);
        
        ```