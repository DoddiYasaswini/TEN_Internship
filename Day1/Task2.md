# Day 1 – OOP Business Hierarchy

## Project Overview
This project demonstrates the four fundamental principles of Object-Oriented Programming (OOP) using a real-world business hierarchy model.

The project represents employees in an organization and demonstrates how inheritance, encapsulation, polymorphism, and interfaces are used in business logic.

## Concepts Covered

1. **Inheritance:** Creating subclasses such as Manager and Developer from a common Employee class.
2. **Encapsulation:** Keeping data private and accessing it through getters and setters.
3. **Polymorphism:** Using the same method with different implementations for different employee types.
4. **Interfaces:** Defining common behaviors that classes must implement.

## Business Hierarchy

```text
             Employee
                |
        -----------------
        |               |
      Manager        Developer
        |               |
   Manage Team      Develop Software
```

## Technologies Used
- Java
- JDK
- IntelliJ IDEA
- Maven / Gradle
- Git & GitHub

## Project Structure

```text
OOP-Business-Hierarchy/
│
├── src/
│   └── main/
│       └── java/
│           ├── Employee.java
│           ├── Manager.java
│           ├── Developer.java
│           ├── Workable.java
│           └── Main.java
│
└── README.md
```

## How to Run the Project

### Prerequisites
- Java JDK installed.
- IntelliJ IDEA installed.
- Maven or Gradle configured (if used).

### Execution Steps
1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Open the project in IntelliJ IDEA.
3. Configure the JDK.
4. Open the `Main.java` file.
5. Run the `main()` method.
6. Observe the output in the console.

## Expected Output

The program displays employee details and demonstrates different employee behaviors based on their roles.

```text
Employee Details:
Manager: Managing the team
Developer: Developing software

OOP Concepts Demonstrated Successfully!
```

## Learning Outcomes
- Understood the four pillars of OOP.
- Implemented inheritance using a business hierarchy.
- Applied encapsulation to protect employee data.
- Demonstrated runtime polymorphism.
- Used interfaces to achieve abstraction.
- Learned to organize and upload Java projects using GitHub.

## Conclusion
Successfully implemented a business hierarchy using Java and demonstrated the four fundamental OOP concepts: Inheritance, Encapsulation, Polymorphism, and Interfaces.

---

**Day 1 – OOP Business Hierarchy | Level 1 | Completed ✅**
