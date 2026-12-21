# Day 2 – Spring Boot Web REST API

## Project Overview
This project demonstrates the development of a REST API using Spring Boot. It includes a REST controller with query parameters, request validation, and Cross-Origin Resource Sharing (CORS) configuration.

## Concepts Covered
- **Spring Boot:** Framework used to develop Java-based applications.
- **REST API:** Enables communication between client and server using HTTP methods.
- **Query Parameters:** Used to pass additional information through URL requests.
- **Request Validation:** Checks incoming data and handles invalid inputs.
- **CORS:** Allows controlled access to API resources from different origins.

## Technologies Used
- Java
- Spring Boot
- Spring Web
- Maven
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
5. Run the main Spring Boot application class.
6. Open a browser or API testing tool such as Postman.
7. Test the REST API using the appropriate endpoint.

## Sample API Request

```http
GET http://localhost:8080/api/greet?name=Yasaswini
```

## Expected Output

```json
{
  "message": "Hello, Yasaswini!"
}
```

**Invalid Input Example:**

```text
Error: Name cannot be empty.
Please provide a valid name.
```

## Learning Outcomes
- Understood Spring Boot REST API development.
- Created REST controllers and handled query parameters.
- Implemented request validation.
- Configured CORS for cross-origin requests.
- Learned to handle invalid inputs with meaningful error messages.

## Result
Successfully developed a Spring Boot REST API with query parameter handling, input validation, and CORS configuration.

---
**Day 2 – Task 2 | Spring Boot Web REST API | Completed ✅**
