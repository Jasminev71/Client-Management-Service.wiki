Welcome to the Client-Management-Service wiki!
## Overview


This artifact was the coursework I completed for CS 320. Here is the core of the application:
- Contact  
- Task  
- Appointment  


Each of the models is paired with a service layer and a corresponding JUNIT test. The main objective of this project was to use strict validation rules, implement enhanced service logic, and then verify that the application verifies entries through unit testing(JUNIT)
This enhanced version improves validation consistency, test isolation, and overall code reliability.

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