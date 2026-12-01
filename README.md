# Automation Exercises – Selenium Automation Framework

# Automation Exercises – Selenium Automation Framework

[![E2E Regression Pipeline](https://github.com/AMAhmednasr/AutomationExcersies/actions/workflows/E2E%20Regression%20Pipline.yml/badge.svg)](https://github.com/AMAhmednasr/AutomationExcersies/actions/workflows/E2E%20Regression%20Pipline.yml)
A Java-based Test Automation Framework for automating UI and API test scenarios on the [Automation Exercise](https://automationexercise.com/) website.

The framework is designed using reusable components, Page Object Model (POM), data-driven testing, and automated reporting.

## Technologies & Tools

- Java 21
- Selenium WebDriver
- TestNG
- Maven
- REST Assured
- Postman
- JSON
- Allure Reports
- Git & GitHub
- GitHub Actions
- Dependabot

## Prerequisites

Before running the project, make sure you have:

- Java JDK 21 or later
- Maven 3.9.11 or later
- IntelliJ IDEA (recommended)
- Google Chrome or Microsoft Edge

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AMAhmednasr/AutomationExcersies.git
```

### 2. Open the project

- Open IntelliJ IDEA.
- Select **Open** and choose the cloned project folder.
- Wait for Maven to download the required dependencies.

### 3. Configure the project

- Check the test configuration and required properties.
- Make sure your browser and Java environment are configured correctly.

### 4. Run the tests

- Navigate to `src/test/java`.
- Open the desired test class, for example:
  - `LoginTest`
  - `InvoicesTest`
  - `CheckoutTest`
- Right-click inside the Java file.
- Select **Run TestClassName**.

You can also execute tests using Maven:

```bash
mvn clean test
```

## Framework Features

- Selenium WebDriver with Page Object Model (POM).
- TestNG test execution.
- UI and API automation.
- Data-driven testing using JSON.
- Reusable utilities and explicit waits.
- Automatic screenshots and screen recording.
- Logging and Allure reporting.
- Automatic Allure report generation and opening.
- Cross-browser test execution.
- CI/CD integration using GitHub Actions.
- Automated dependency management using Dependabot.

## Test Scenarios

- User Registration and Login.
- Product Browsing.
- Shopping Cart.
- Checkout and Payment.
- API Registration.

## CI/CD – GitHub Actions

The framework integrates with GitHub Actions to automatically execute E2E regression tests.

### Workflow Triggers

The regression pipeline runs on:

- **Push:** Whenever code is pushed to the `main` branch.
- **Pull Request:** Whenever a pull request targets `main`.
- **Schedule:** Daily execution at 15:00 UTC.
- **Manual Execution:** Using the GitHub Actions workflow dispatch feature.

### Execution Environments

| Environment | Operating System | Browser |
|---|---|---|
| Chrome_Linux | Ubuntu Latest | Google Chrome |
| Edge_Windows | Windows Latest | Microsoft Edge |

### Pipeline Features

- Automated Maven test execution.
- Headless browser execution.
- Java 21 environment setup.
- Automated test execution across different browsers and operating systems.
- Test report artifact uploading.
- Scheduled regression testing.

## Dependabot

Dependabot is configured to monitor project dependencies and identify available updates, helping keep framework dependencies up to date and secure.

## Test Reports

The framework generates Allure results and reports after test execution.

GitHub Actions also uploads the configured HTML test report files as workflow artifacts, allowing test reports to be downloaded and reviewed after pipeline execution.

## Author

**Ahmed Abdelmoneim**

GitHub: [AMAhmednasr](https://github.com/AMAhmednasr)

Repository: [AutomationExcersies](https://github.com/AMAhmednasr/AutomationExcersies)
