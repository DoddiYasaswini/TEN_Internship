# Day 6 – Spring Boot Web REST API: Library Management System

## Project Overview
This project develops a RESTful Web API for a Library Management System using Spring Boot. It provides endpoints to manage books and library information with query parameters, request validation, and CORS configuration.

## Concepts Covered
- **Spring Boot:** Framework for developing Java web applications.
- **REST API:** Enables communication between clients and the library application.
- **REST Controller:** Handles incoming HTTP requests.
- **Query Parameters:** Used to search and filter books.
- **Request Validation:** Validates book details and user inputs.
- **CORS:** Allows controlled cross-origin communication.
- **Exception Handling:** Handles invalid requests without crashing.
- **Edge Case Testing:** Tests empty, very large, and wrong-type inputs.

## Technologies Used
- Java
- Spring Boot
- Spring Web
- Maven
- JUnit
- Mockito
- IntelliJ IDEA
- Git & GitHub

## How to Run
1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open the project in IntelliJ IDEA.
3. Configure the JDK.
4. Load Maven dependencies.
5. Run the Spring Boot main application class.
6. Test API endpoints using Postman or a browser.
7. Run automated tests:
   ```bash
   mvn test
   ```

## Sample API Requests

**Get all books:**
```http
GET http://localhost:8080/api/books
```

**Search books by title:**
```http
GET http://localhost:8080/api/books?title=Java
```

## Design Choices
- Used REST controllers to organize API endpoints.
- Used query parameters for searching and filtering books.
- Added validation to ensure correct book details.
- Configured CORS for controlled cross-origin access.
- Added exception handling and logging.
- Included edge case tests for different input scenarios.

## Learning Outcomes
- Learned Spring Boot REST API development.
- Created API endpoints for library operations.
- Practiced query parameter handling.
- Implemented request validation and CORS.
- Tested empty, large, and invalid inputs.
- Improved API reliability through automated testing.

## Conclusion
Successfully developed a Spring Boot REST API for the Library Management System with book management endpoints, query parameters, request validation, CORS configuration, and automated edge case testing.

---
**Day 6 – Task 2 | Level 6**
