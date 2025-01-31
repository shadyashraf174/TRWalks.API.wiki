
## **User Stories and Use Cases**

---

### **User Stories**

1. **As a user, I want to register an account so that I can access the system.**
2. **As a user, I want to log in so that I can access protected resources.**
3. **As a reader, I want to view regions and walks so that I can explore the data.**
4. **As a writer, I want to create, update, and delete regions so that I can manage the data.**
5. **As a writer, I want to create, update, and delete walks so that I can manage the data.**

---

### **Use Cases**

#### **1. Use Case: User Registration**

- **Actor:** User
- **Steps:**
  1. User submits registration form.
  2. System validates input data.
  3. System creates user and assigns roles.
  4. System returns success message.

**Diagram:**  
![Use Case User Registration](https://github.com/user-attachments/assets/9b76862d-6e43-49f9-8a56-3184540972f1)

---

#### **2. Use Case: User Login**

- **Actor:** User
- **Steps:**
  1. User submits login form.
  2. System validates credentials.
  3. System generates JWT token.
  4. System returns token to user.

**Diagram:**  
![Use Case User Login](https://github.com/user-attachments/assets/e15d61ab-8879-4c20-9b19-0bbe652bc53e)

---

#### **3. Use Case: View Regions**

- **Actor:** Reader
- **Steps:**
  1. User requests region data.
  2. System fetches data from the database.
  3. System returns region data to the user.

**Diagram:**  
![Use Case View Regions](https://github.com/user-attachments/assets/be8b43ed-971c-4536-9af1-af20a55f2d97)

---

#### **4. Use Case: Create Walk**

- **Actor:** Writer
- **Steps:**
  1. User submits walk data.
  2. System validates input data.
  3. System saves walk to the database.
  4. System returns created walk data.

**Diagram:**  
![Use Case Create Walk](https://github.com/user-attachments/assets/73552f42-bcf8-4744-a5a9-882d69497634)

---

### **Workflow Diagrams**

#### **1. User Registration Workflow**
![User Registration Workflow](https://github.com/user-attachments/assets/da9f2bb4-a875-4783-91d8-a157e73aa342)

#### **2. User Login Workflow**
![User Login Workflow](https://github.com/user-attachments/assets/c0c5b244-0415-4ec7-b320-f0008fa9d92d)

#### **3. View Regions Workflow**
![Region Management Workflow](https://github.com/user-attachments/assets/2ee8678c-3d7a-4cfd-ab4f-93935c1a2bf4)

#### **4. Create Walk Workflow**
![Walk Management Workflow](https://github.com/user-attachments/assets/a3c4898e-1d75-41ee-a7c4-fc4c013ca3c3)

