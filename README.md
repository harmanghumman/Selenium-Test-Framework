# Selenium Test Automation Framework – OrangeHRM

## Overview

This project is a Selenium WebDriver automation framework developed using **Java, Maven, and TestNG** to automate web application testing for OrangeHRM.

The framework is designed with maintainability, reusability, and scalability in mind. It uses a Page Object Model (POM) structure, reusable browser interaction methods, and centralized browser configuration.

## Tech Stack

| Technology | Version / Purpose |
|---|---|
| Java | 17 |
| Selenium WebDriver | 4.50.0 |
| TestNG | 7.12.0 |
| Maven | Build and dependency management |
| Eclipse IDE | Development environment |
| Git & GitHub | Version control |

## Framework Features

- **Page Object Model (POM):** Separates page locators and page-specific actions from test logic.
- **Cross-Browser Testing:** Supports Chrome, Firefox, and Microsoft Edge.
- **Reusable ActionDriver:** Centralized methods for clicking, entering text, retrieving text, scrolling, and validating elements.
- **Explicit Waits:** Uses Selenium WebDriverWait and ExpectedConditions.
- **Implicit Waits:** Configurable browser wait settings.
- **ThreadLocal WebDriver:** Maintains separate WebDriver instances for individual execution threads.
- **Centralized Configuration:** Browser selection and wait settings are managed through a properties file.
- **TestNG Integration:** Uses TestNG lifecycle annotations for browser setup and teardown.

## Project Structure

```text
Selenium-Test-Framework/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/orangehrm/
│   │   │       ├── actiondriver/
│   │   │       │   └── ActionDriver.java
│   │   │       │
│   │   │       ├── base/
│   │   │       │   └── BaseClass.java
│   │   │       │
│   │   │       └── pages/
│   │   │           └── HomePage.java
│   │   │
│   │   └── resources/
│   │       └── config.properties
│   │
│   └── test/
│       └── java/
│           └── (TestNG test classes)
│
├── pom.xml
└── README.md
```

*Note: This represents the main framework structure. Additional test classes and resources may be added as the project develops.*

## Prerequisites

Before running the project, ensure you have:

1. Java JDK 17 or later.
2. Maven installed and configured.
3. Eclipse IDE or another Java IDE.
4. Google Chrome, Mozilla Firefox, or Microsoft Edge.
5. Git installed.

## Configuration

Update the `config.properties` file located in:

`src/main/resources/config.properties`

Example configuration:

```properties
url=https://your-orangehrm-test-environment
browser=chrome
implicitWait=10
explicitWait=15
```

You can change the browser value to:

- `chrome`
- `firefox`
- `edge`

Replace the URL with the OrangeHRM environment you intend to test.

## Installation and Execution

**1. Clone the repository**

```bash
git clone https://github.com/harmanghumman/Selenium-Test-Framework.git
```

**2. Navigate to the project directory**

```bash
cd Selenium-Test-Framework
```

**3. Install Maven dependencies**

```bash
mvn clean install
```

**4. Execute the automated tests**

```bash
mvn test
```

Ensure your TestNG test classes are configured and available before execution.

## Current Automation Components

The framework currently includes:

- Browser initialization and configuration.
- Browser teardown and driver management.
- Reusable Selenium interaction methods.
- OrangeHRM homepage element visibility checks.
- Admin tab visibility verification.
- OrangeHRM logo verification.
- Logout functionality.

## Future Enhancements

Planned improvements include:

- Expand automated test coverage.
- Implement data-driven testing.
- Integrate Extent Reports for execution reporting.
- Add screenshot capture for failed test cases.
- Implement CI/CD integration using Jenkins or GitHub Actions.
- Enhance parallel test execution.
- Improve test data management.

## Author

**Harmandeep Singh Ghumman**

GitHub: [@harmanghumman](https://github.com/harmanghumman)

---

*This project is part of my continuous learning journey in Selenium WebDriver, Java, and Software Test Automation.*
