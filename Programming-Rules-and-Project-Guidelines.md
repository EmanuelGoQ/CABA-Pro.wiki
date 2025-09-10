This document defines the essential rules to be followed during the development of the Basketball Referee Management System. The goal is to ensure clean, consistent, and maintainable code, following best practices of Spring Boot, JPA, Thymeleaf, and the Google Java Style Guide.

# Global Instructions

- The system must be a web project with Spring Boot 3.x.
- The main database will be MySQL, with configuration defined in application.properties.
- The project must follow the Google Java Style Guide (formatting, naming, documentation, imports).
- Each class should have a single responsibility, following Clean Architecture principles.
- All database changes must be tracked using Flyway or Liquibase. If not using a migration tool, versioned SQL scripts must be maintained in the repository.
- Seed data must be created for testing purposes:
- Use a CommandLineRunner class to insert demo data at startup.

Create a README.md file including:

- Instructions to run the program (mvn spring-boot:run or via IDE).
- The main URL to access the system (http://localhost:8080/).
- Any required environment variables or additional configuration.

# Rules by Layer
## 1. Controllers (@Controller / @RestController)

- Never implement business logic directly in controllers.
- Every controller method must delegate to the appropriate Service.
- Each route must be mapped to its corresponding controller (e.g., /referee → RefereeController).
- Methods should only return Thymeleaf views or JSON responses — responsibilities must not be mixed.
- Input validation must be performed using @Valid

## 2. Services (@Service)

- Contain all business logic of the application.
- Must be called only from controllers or other services.
- Use dependency injection via @Autowired. Manual object creation with new should be avoided.
- Services should remain stateless whenever possible to avoid side effects.

## 3. Repositories (@Repository)

- Must extend JpaRepository or CrudRepository to manage entities.
- No business logic should be implemented here — only persistence operations.
- Queries should use Spring Data JPA method naming conventions. For complex queries, use @Query or a custom repository.
- Each entity must have a dedicated repository.

## 4. Entities (@Entity)

- Must represent domain models and be annotated with @Entity and @Table.
- Relationships must be explicitly defined (e.g., @OneToMany in Tournament for a List<Game>).
- Entities must not contain business logic, only attributes and mappings.
- Always override toString(), equals(), and hashCode() where necessary.

## 5. Views (Thymeleaf Templates)

- Templates must not contain business logic.
- Only data provided by the controller should be displayed.
- Use Thymeleaf expressions (th:text, th:each, etc.) to render dynamic content.
- Keep presentation logic in templates, but validation/business logic must remain in services.