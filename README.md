# Selenium Framework – Web UI Automation Testing

![Java](https://img.shields.io/badge/Java-21-orange)
![Selenium](https://img.shields.io/badge/Selenium-4.45.0-green)
![TestNG](https://img.shields.io/badge/TestNG-7.12.0-red)
![Maven](https://img.shields.io/badge/Maven-Build-blue)
![ExtentReports](https://img.shields.io/badge/ExtentReports-5.1.2-purple)

## 1. Project Overview

This project is a Java-based Selenium Web Automation Testing Framework developed to automate functional testing of web applications.

The framework uses Selenium WebDriver to simulate user interactions with web applications, execute automated test cases, and validate application functionality.

TestNG is used to organize and execute test cases, while ExtentReports provides a reporting mechanism for test execution results.

## 2. Technologies and Tools

| Technology | Implementation |
|---|---|
| Java | JDK 21 |
| Selenium WebDriver | 4.45.0 |
| TestNG | 7.12.0 |
| Maven | Build and dependency management |
| ExtentReports | 5.1.2 |
| MySQL Connector/J | 9.3.0 dependency |
| Apache Commons IO | 2.18.0 |
| Git | Version control |
| GitHub | Repository hosting |

## 3. Key Features

### Browser Automation
- Automates browser interactions using Selenium WebDriver.
- Locates and interacts with web elements.
- Simulates real-world user activities.

### Functional Testing
- Validates home page content.
- Automates login-related test scenarios.
- Verifies successful login workflows.
- Checks expected application behaviour.

### Test Execution
- Uses TestNG to organize and execute automated test cases.
- Supports test suite configuration through `testng.xml`.
- Uses Maven Surefire Plugin for test execution.

### Test Reporting
- Integrates ExtentReports for test reporting.
- Registers a custom TestNG reporting listener.
- Provides a foundation for monitoring automated test execution results.

## 4. Automated Test Scenarios

| Test Method | Description |
|---|---|
| `verifyHomeContentTest` | Verifies the content displayed on the home page. |
| `submitLoginDetailsTest` | Automates submission of login details. |
| `verifyLoginFlowIsSuccessfulTest` | Verifies the successful login workflow. |

## 5. Project Configuration

The project uses Maven for dependency management.

The `pom.xml` file contains the required dependencies for Selenium WebDriver, TestNG, ExtentReports, MySQL Connector/J and Apache Commons IO.

The `testng.xml` file defines the automated test suite and registers the ExtentReports listener.

## 6. Getting Started

### Prerequisites

- Java Development Kit (JDK 21).
- IntelliJ IDEA or another Java IDE.
- Apache Maven.
- Google Chrome.
- Git.

### Clone the Repository

```bash
git clone https://github.com/Pabalelo96/SeleniumFramework.git
```

### Navigate to the Project Directory

```bash
cd SeleniumFramework
```

### Install Dependencies

```bash
mvn clean install
```

### Execute Automated Tests

```bash
mvn test
```

Maven Surefire is configured to execute the TestNG suite specified in `testng.xml`.

## 7. Skills Demonstrated

- Java programming.
- Selenium WebDriver.
- Web UI automation testing.
- Functional testing.
- TestNG test execution.
- Automated test reporting.
- Maven dependency management.
- Browser automation.
- Test case development.
- Git and GitHub.
- Debugging and problem-solving.
- Software Quality Assurance principles.

## 8. Future Improvements

- Implementing or expanding the Page Object Model (POM).
- Introducing data-driven testing.
- Adding negative login test scenarios.
- Implementing cross-browser testing.
- Integrating Jenkins for Continuous Integration.
- Enhancing test reports with screenshots of failed test cases.
- Integrating automated testing into a CI/CD pipeline.

## 9. Conclusion

This project demonstrates the practical application of Java and Selenium WebDriver in automating web application testing.

By combining Selenium WebDriver, TestNG, Maven and ExtentReports, the framework provides a foundation for structured automated testing and test execution reporting.

It reflects the application of programming knowledge to software testing challenges and the development of practical skills relevant to a QA Automation Engineer role.
