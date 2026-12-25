# Day 3 – JPA Hibernate SQL Connect

## Project Overview
This project demonstrates database connectivity using Spring Data JPA and Hibernate. It includes creating entity classes, repository interfaces, and custom JPQL queries to perform database operations. Automated tests are added to verify the main functionalities.

## Concepts Covered
- **JPA:** Java Persistence API used to manage relational database data.
- **Hibernate:** ORM framework used to map Java objects to database tables.
- **Entities:** Java classes mapped to database tables.
- **Repository Interfaces:** Used to perform database operations.
- **JPQL:** Used to write custom queries using entity objects.
- **Automated Testing:** Tests used to verify application functionality.
- **Input Validation:** Checks invalid data and displays clear error messages.

## Technologies Used
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL / H2 Database
- Maven
- JUnit

## How to Run
1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open the project in IntelliJ IDEA.
3. Configure the JDK and Maven dependencies.
4. Configure the database connection in `application.properties`.
5. Run the Spring Boot application.
6. Execute the automated tests using:
   ```bash
   mvn test
   ```

## Sample JPQL Query

```java
@Query("SELECT e FROM Employee e WHERE e.name = :name")
List<Employee> findByEmployeeName(@Param("name") String name);
```

## Learning Outcomes
- Learned database connectivity using JPA and Hibernate.
- Created entity classes and repository interfaces.
- Practiced custom JPQL queries.
- Performed database operations.
- Added automated tests for important cases.
- Improved input validation and error handling.

## Conclusion
Successfully implemented database connectivity using JPA and Hibernate with entity mapping, repository interfaces, custom JPQL queries, and automated testing.

---
**Day 3 – JPA Hibernate SQL Connect | Level 3**
