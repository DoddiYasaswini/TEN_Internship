# Day 3 – Global Error Handlers

## Project Overview
This project demonstrates centralized exception handling in a Spring Boot application using `@ControllerAdvice`. It includes custom exceptions, meaningful error responses, and logging using SLF4J or Logback. Automated tests are added to verify the main error-handling scenarios.

## Concepts Covered
- **Global Exception Handling:** Handles application errors from a single location.
- **@ControllerAdvice:** Provides centralized exception handling across controllers.
- **Custom Exceptions:** Used to handle application-specific errors.
- **SLF4J / Logback:** Used for logging errors and application activities.
- **Input Validation:** Checks invalid inputs and displays clear error messages.
- **Automated Testing:** Verifies exception handling and error responses.

## Technologies Used
- Java
- Spring Boot
- Spring Web
- SLF4J / Logback
- Maven
- JUnit
- Mockito

## How to Run
1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open the project in IntelliJ IDEA.
3. Configure the JDK and Maven dependencies.
4. Run the Spring Boot application.
5. Test the API using a browser or Postman.
6. Run automated tests using:

   ```bash
   mvn test
   ```

## Sample Code

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleException(Exception ex) {
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Something went wrong: " + ex.getMessage());
    }
}
```

## Expected Output

**For valid requests:**
```text
Request processed successfully.
```

**For invalid requests:**
```text
Error: Invalid input provided.
```

## Learning Outcomes
- Understood centralized exception handling.
- Implemented `@ControllerAdvice` and `@ExceptionHandler`.
- Created custom exception classes.
- Practiced application logging using SLF4J/Logback.
- Added automated tests for error-handling scenarios.

## Conclusion
Successfully implemented global exception handling in Spring Boot using custom exception handlers and logging, along with automated testing and input validation.

---
**Day 3 – Global Error Handlers | Level 3**
