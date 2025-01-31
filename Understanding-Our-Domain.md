
# Domain-Driven Development (DDD)

 **In Domain-Driven Development (DDD)**, the **Domain** represents the core area of expertise or problem your software aims to solve. It includes the business rules, concepts, and logic that define how your application works. By focusing on the domain, developers and stakeholders collaborate effectively, ensuring the software aligns with real-world needs. For example, in a walking trails API, the domain would include **Walks**, **Regions**, and **Difficulty Levels**, representing and managing real-world trails and their attributes.

API allows clients to **Create, Read, Update, and Delete (CRUD)** data about:

1. Walks

2. Regions

3. Difficulty levels

---

## Project Features

- Manage a list of scenic walks.
- Associate walks with specific regions.
- Define difficulty levels for each walk.
- Provide optional media links (e.g., walk images, region images).

---

### **Walks**

The **Walks** model represents individual walking trails.

| **Property** | **Type** | **Description** | **Nullable** |
| --- | --- | --- | --- |
| `Id` | Unique Identifier (GUID) | Unique ID for each walk. | No |
| `Name` | string | Name of the walk. | No |
| `Description` | string | Brief description of the walk. | No |
| `LengthInKm` | double | Length of the walk in kilometers. | No |
| `WalkImageUrl` | string | URL of the walk image. | Yes |
| `RegionId` | Unique Identifier (GUID) | ID of the associated region. | No |
| `DifficultyId` | Unique Identifier (GUID) | ID of the associated difficulty level. | No |

---

### **Regions**

The **Regions** model represents different geographical regions where walks are located.

| **Property** | **Type** | **Description** | **Nullable** |
| --- | --- | --- | --- |
| `Id` | Unique Identifier (GUID) | Unique ID for each region. | No |
| `Code` | string | Short code for the region (e.g., `TOM`). | No |
| `Name` | string | Full name of the region. | No |
| `RegionImageUrl` | string | URL of the region image. | Yes |

---

### **Difficulty**

The **Difficulty** model represents the difficulty level of a walk.

| **Property** | **Type** | **Description** | **Nullable** |
| --- | --- | --- | --- |
| `Id` | Unique Identifier (GUID) | Unique ID for each difficulty level. | No |
| `Name` | string | Name of the difficulty level (e.g., Easy, Medium, Hard). | No |

---

### **Relationships**

1. **Walks and Regions**:
    - Each walk is associated with a specific region through the `RegionId`.
    - A region can have multiple walks, but a walk is linked to only one region.
2. **Walks and Difficulty**:
    - Each walk has an associated difficulty level through the `DifficultyId`.
    - Difficulty levels include predefined options such as Easy, Medium, and Hard.

---

### **API Endpoints**

The API will expose the following endpoints:

**1. Walks**

- `GET /walks`Retrieve a list of all walks.
- `GET /walks/{id}`Retrieve details for a specific walk.
- `POST /walks`Add a new walk.
- `PUT /walks/{id}`Update an existing walk.
- `DELETE /walks/{id}`Delete a walk.

---

**2. Regions**

- `GET /regions`Retrieve a list of all regions.
- `GET /regions/{id}`Retrieve details for a specific region.
- `POST /regions`Add a new region.
- `PUT /regions/{id}`Update an existing region.
- `DELETE /regions/{id}`Delete a region.

---

**3. Difficulty**

- `GET /difficulties`Retrieve a list of all difficulty levels.
- `GET /difficulties/{id}`Retrieve details for a specific difficulty level.
- `POST /difficulties`Add a new difficulty level.
- `PUT /difficulties/{id}`Update an existing difficulty level.
- `DELETE /difficulties/{id}`Delete a difficulty level.

---

### **Database Schema**

### **Walks Table**

| **Column Name** | **Type** | **Nullable** |
| --- | --- | --- |
| Id | Unique Identifier (GUID) | No |
| Name | string | No |
| Description | string | No |
| LengthInKm | double | No |
| WalkImageUrl | string | Yes |
| RegionId | Unique Identifier (GUID) | No |
| DifficultyId | Unique Identifier (GUID) | No |

### **Regions Table**

| **Column Name** | **Type** | **Nullable** |
| --- | --- | --- |
| Id | Unique Identifier (GUID) | No |
| Code | string | No |
| Name | string | No |
| RegionImageUrl | string | Yes |

### **Difficulty Table**

| **Column Name** | **Type** | **Nullable** |
| --- | --- | --- |
| Id | Unique Identifier (GUID) | No |
| Name | string | No |Domain-Driven Development (DDD)