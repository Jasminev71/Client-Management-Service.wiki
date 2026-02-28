Welcome to the Client-Management-Service wiki!

# CS 320 – Software Testing & Validation Enhancements

## Overview

This artifact originates from CS 320: Software Testing, Automation, and Quality Assurance. The project includes three core domain models:

- Contact  
- Task  
- Appointment  

Each model is paired with a service layer and comprehensive JUnit tests. The purpose of this project was to enforce strict validation rules, implement reliable service logic, and verify correctness through unit testing.

This enhanced version improves validation consistency, test isolation, and overall code reliability.

---

## Architecture

### Domain Models

#### Contact
- Unique contact ID (1–10 characters)
- First and last name (1–10 characters)
- Phone number (exactly 10 digits)
- Address (1–30 characters)

#### Task
- Immutable task ID
- Name (1–20 characters)
- Description (1–50 characters)

#### Appointment
- Immutable appointment ID
- Future date only
- Description (1–50 characters)
- Defensive copying of `Date` objects

---

## Enhancements Implemented

### 1. Validation Standardization

All validation logic now consistently throws:

`IllegalArgumentException`

This improves:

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
- Enforces unique IDs  
- Includes `size()` helper for test clarity  

---

## Testing Strategy

JUnit 5 was used for all unit testing.

Test coverage includes:

- Constructor validation  
- Setter validation  
- Duplicate ID enforcement  
- Update functionality  
- Deletion behavior  
- Exception handling  
- Boundary condition testing  

The goal was to ensure both functional correctness and defensive validation enforcement.

---

## How to Run the Project

1. Clone the repository  
2. Open in Eclipse or VS Code with Java support  
3. Ensure JUnit 5 and AssertJ dependencies are available  
4. Run tests from:
   - `ContactTest`
   - `ContactServiceTest`
   - `TaskTest`
   - `TaskServiceTest`
   - `AppointmentTest`
   - `AppointmentServiceTest`

All tests should pass successfully.

---

## Tech Stack

- Java  
- JUnit 5  
- AssertJ  
- Eclipse / VS Code  

---

## Key Takeaways

This project demonstrates:

- Input validation best practices  
- Defensive programming  
- Unit testing discipline  
- Test isolation techniques  
- Proper exception handling  
- Clean service-layer design  
- Maintainable object-oriented structure  

These enhancements strengthen reliability, maintainability, and correctness while aligning with professional software engineering standards.