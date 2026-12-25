# Day 4 – JUnit Test Suites Mockito

## Project Overview
This project focuses on writing unit tests for the service layer using JUnit and Mockito. Database dependencies are mocked to test business logic independently and ensure application reliability.

## Concepts Covered
- **JUnit:** Framework used for writing and executing unit tests.
- **Mockito:** Used to create mock objects and simulate dependencies.
- **Mocking:** Simulates database responses without accessing the actual database.
- **Service Layer Testing:** Verifies business logic independently.
- **Assertions:** Checks whether actual results match expected results.
- **Input Validation:** Tests valid and invalid input scenarios.

## Technologies Used
- Java
- Spring Boot
- JUnit 5
- Mockito
- Maven
- IntelliJ IDEA

## How to Run
1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open the project in IntelliJ IDEA.
3. Configure JDK and Maven dependencies.
4. Execute the test cases using:

   ```bash
   mvn test
   ```

## Design Choices
- Used JUnit 5 for structured unit testing.
- Used Mockito to mock repository dependencies.
- Tested the service layer separately from the database.
- Included positive and negative test cases.
- Used assertions to verify expected results.

## Learning Outcomes
- Learned to write unit tests using JUnit.
- Practiced mocking dependencies using Mockito.
- Tested service layer business logic.
- Understood how to isolate database operations during testing.
- Improved code reliability through automated tests.

## Conclusion
Successfully implemented unit test suites using JUnit and Mockito to verify service layer functionality and handle different test scenarios.

---
**Day 4 – Task 1 | JUnit Test Suites Mockito | Level 4**
