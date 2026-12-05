# TODO Application – REST API Automation

A Java-based REST API test automation project for a TODO application, built with REST Assured and TestNG.

## Overview

The project organizes API automation into API service classes, reusable request/response specifications, data and route definitions, model classes, step classes, and test cases.

## Technologies & Tools

- Java (Maven compiler configured for Java 23)
- REST Assured 6.0.0
- TestNG 7.12.0
- Jackson Databind 3.2.0
- JavaFaker 1.0.2
- Allure TestNG 2.35.2
- Maven
- GitHub Actions
- Qodana

## Project Structure

```text
src/test/java/com/qacart/todo/
├── apis/
│   ├── TodoApi.java
│   └── UserApi.java
├── base/
│   └── Specs.java
├── data/
│   ├── Errors.java
│   └── Route.java
├── models/
│   ├── ErrorMessages.java
│   ├── Todo.java
│   └── User.java
├── steps/
│   ├── TodoSteps.java
│   └── UserSteps.java
└── testcases/
    ├── TodoTest.java
    └── UserTest.java
```

## Test Areas

The repository contains API test classes and supporting code for:

- User API operations
- TODO API operations
- Request and response specifications
- API routes and error handling
- User and TODO data models

Refer to the test classes for the exact scenarios and assertions currently implemented.

## Prerequisites

- JDK 23
- Maven
- Internet access to download Maven dependencies
- Access to the TODO API environment under test

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/noureldin74/TODO-Application-REST-Assured-Project.git
   ```

2. Open the project in your IDE.
3. Configure JDK 23 and Maven.
4. Review the API base URL and environment configuration used by the project before running tests.
5. Resolve the dependencies from `pom.xml`.

## Run Tests

Execute the TestNG tests through Maven:

```bash
mvn clean test
```

## Reports

Allure TestNG is included for test reporting. The repository also contains Allure result/report output and GitHub Actions workflow configuration.

## Author

**Nour Eldin Ahmed**

- GitHub: [@noureldin74](https://github.com/noureldin74)
