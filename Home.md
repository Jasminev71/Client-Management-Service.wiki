Welcome to the Client-Management-Service wiki!
## Overview

original artifact: [ CS320 ](https://github.com/Jasminev71/CS-320-Software-Testing-)


This artifact was the coursework I completed for CS 320. Here is the core of the application:
- Contact  
- Task  
- Appointment  


Each of the models is paired with a service layer and a corresponding JUNIT test. The main objective of this project was to use strict validation rules, implement enhanced service logic, and then verify that the application verifies entries through unit testing(JUNIT)
This enhanced version improves validation consistency, test isolation, and overall code reliability.

---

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