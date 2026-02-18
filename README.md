# Selenium TestNG POM Project

This project demonstrates a basic Page Object Model (POM) structure using Selenium and TestNG for automated testing in Java.

## Architecture Diagram

```mermaid
flowchart TD
    A[Tests (TestNG)] -->|Invoke| B[BaseTest]
    B -->|Initializes| C[WebDriver]
    B -->|Uses| D[Page Objects]
    D -->|Implements| E[LoginPage]
    D -->|Other Pages| F[...]
    E -->|Interacts with| G[Web Application]
    F -->|Interacts with| G
```

## Project Structure

- `src/main/java/pages/` - Page Object classes (e.g., LoginPage)
- `src/test/java/tests/` - Test classes (e.g., BaseTest, LoginTest)
- `pom.xml` - Maven configuration
- `testng.xml` - TestNG suite configuration

## How to Run

1. Install dependencies: `mvn clean install`
2. Run tests: `mvn test`

---

This README includes a Mermaid diagram for a high-level overview of the test automation architecture.
