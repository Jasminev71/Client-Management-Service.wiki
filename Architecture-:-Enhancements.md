
### Domain Models

#### Contact
- Unique contact ID (1–10 characters)
- First and last name (1–10 characters)
- Phone number (exactly 10 digits)
- Address (1–30 characters)

#### Task
- Immutable task ID
- Name  between 1-20 characters
- Description between 1–50 characters

#### Appointment
- Appointment ID that cannot be altered
- Future dates can only be used; so nothing in the past can be used with this application 
- Description between 1-50 characters
- Defensive copying of `Date` objects

---

## Enhancements Implemented
I tweaked the artifact with several enhancments that include:

### 1. Validation Standardization

All validation logic now consistently throws:

`IllegalArgumentException`

This helps to improve:

- Predictability of failure behavior  
- Test precision  
- API clarity  
- Defensive programming consistency  

---

### 2. Test Isolation with `@BeforeEach`

The `ContactService` uses a singleton pattern. To prevent shared state between tests:

- A `clearAll()` method was added to the service  
- `@BeforeEach` ensures each test runs with a clean in-memory database  

This prevents test pollution and ensures deterministic test results.

---

### 3. Improved Parameterized Testing

Malformed CSV input was corrected in `ContactTest`.  
Parameterized tests now:

- Properly validate invalid constructor inputs  
- Assert specific exception types  
- Use clean, readable test data  

---

### 4. Service Layer Improvements

#### ContactService
- Uses `ConcurrentHashMap` for thread safety  
- Defensive null checks added  
- Update methods validate fields via model setters  

#### TaskService
- Enforces unique IDs  
- Throws meaningful exceptions for missing records  
- Includes helper method for task count validation  

#### AppointmentService
-  This will enforce the use of unique IDs  
- Includes `size()` helper for test clarity  

---