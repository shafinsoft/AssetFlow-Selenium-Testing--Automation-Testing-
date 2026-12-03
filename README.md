# AssetFlow – Selenium Automation Testing

![Java](https://img.shields.io/badge/Java-17-orange)
![Selenium](https://img.shields.io/badge/Selenium-4.29.0-43B02A)
![TestNG](https://img.shields.io/badge/TestNG-7.10.2-red)
![Maven](https://img.shields.io/badge/Maven-3.x-C71A36)
![Testing](https://img.shields.io/badge/Testing-UI%20Automation-blue)

**AssetFlow – Selenium Automation Testing** is a Java-based browser automation project for testing **AssetFlow**, a full-stack Asset Management Web Application built with PHP and MySQL.

The project uses **Selenium WebDriver**, **TestNG**, and **Apache Maven** to automate important user flows and verify application behavior through assertions.

> **Application under test:** AssetFlow PHP application  
> **Automation repository:** AssetFlow Selenium Automation Testing

---

## Table of Contents

- [Project Overview](#project-overview)
- [Application Under Test](#application-under-test)
- [Technology Stack](#technology-stack)
- [Features and Test Coverage](#features-and-test-coverage)
- [Project Structure](#project-structure)
- [Application Screenshots](#application-screenshots)
- [Automation Code and Execution Results](#automation-code-and-execution-results)
- [Prerequisites](#prerequisites)
- [Application Setup](#application-setup)
- [Run the Automation Tests](#run-the-automation-tests)
- [Test Reports](#test-reports)
- [Current Limitations](#current-limitations)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Project Overview

AssetFlow helps users manage, organize, monitor, and track assets through a web-based system. It provides separate Admin and Customer experiences, asset management features, dashboards, and account access.

This repository focuses on functional UI automation of the AssetFlow application. Selenium WebDriver controls the Chrome browser, while TestNG provides test organization and assertions.

## Application Under Test

| Item | Details |
|---|---|
| Project | AssetFlow |
| Application type | Full-stack web application |
| Backend | PHP |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript |
| Automation language | Java 17 |
| Automation tool | Selenium WebDriver |
| Testing framework | TestNG |
| Build tool | Apache Maven |
| Browser | Google Chrome |

**Application source code:**  
https://github.com/shafinsoft/AssetFlow-PHP-Project

**Automation test source code:**  
https://github.com/shafinsoft/AssetFlow-Selenium-Testing--Automation-Testing-

## Technology Stack

| Technology | Version / Usage |
|---|---|
| Java | 17 |
| Selenium WebDriver | 4.29.0 |
| TestNG | 7.10.2 |
| Apache Maven | Dependency and build management |
| Maven Compiler Plugin | 3.13.0 |
| Maven Surefire Plugin | 3.5.2 |
| Google Chrome | Browser automation |
| PHP | Application backend |
| MySQL | Database |

## Features and Test Coverage

The automation project contains eight TestNG test classes covering the following scenarios:

| Test Class | Scenario |
|---|---|
| `HomepageTest` | Verify homepage loading |
| `LoginTest` | Verify login page loading |
| `ValidLoginTest` | Verify login with valid credentials |
| `InvalidLoginTest` | Verify login with invalid credentials |
| `SignupTest` | Verify new user registration |
| `DashboardTest` | Verify dashboard loading |
| `AssetAddTest` | Verify adding a new asset |
| `AssetEditTest` | Verify editing an existing asset |

### Testing approach

1. Launch the Chrome browser using Selenium WebDriver.
2. Navigate to the relevant AssetFlow page.
3. Locate page elements using Selenium locators.
4. Perform browser actions such as entering data and clicking buttons.
5. Validate the application response using TestNG assertions.
6. Close the browser after test execution.

---

## Project Structure

```text
AssetFlow-Selenium-Test/
│
├── assetflow-testing/
│   ├── pom.xml
│   │
│   └── src/
│       ├── main/
│       │   └── java/
│       │       └── com/
│       │           └── assetflow/
│       │               └── Main.java
│       │
│       └── test/
│           └── java/
│               └── com/
│                   └── assetflow/
│                       ├── HomepageTest.java
│                       ├── LoginTest.java
│                       ├── ValidLoginTest.java
│                       ├── InvalidLoginTest.java
│                       ├── SignupTest.java
│                       ├── DashboardTest.java
│                       ├── AssetAddTest.java
│                       └── AssetEditTest.java
│
└── README.md
```

---

## Application Screenshots

### Public homepage

![AssetFlow Homepage](assets/public-homepage.png)

### Login page

![AssetFlow Login Page](assets/login-page-dark.png)

### Admin dashboard

![AssetFlow Admin Dashboard](assets/admin-dashboard.png)

### Admin asset management

![AssetFlow Admin Asset Management](assets/admin-asset-management.png)

### Customer dashboard

![AssetFlow Customer Dashboard](assets/customer-dashboard.png)

### Customer asset management

![AssetFlow Customer Asset Management](assets/customer-asset-management.png)

---

## Automation Code and Execution Results

### Selenium test code

**Homepage test**

![Homepage Test Code](assets/homepage-test-code.png)

**Login test**

![Login Test Code](assets/login-test-code.png)

**Signup test**

![Signup Test Code](assets/signup-test-code.png)

### Test execution evidence

The following screenshots show individual Maven test executions with successful results in the captured runs.

**Valid login test**

![Valid Login Test Result](assets/valid-login-test-result.png)

**Invalid login test**

![Invalid Login Test Result](assets/invalid-login-test-result.png)

**Asset edit test**

![Asset Edit Test Result](assets/asset-edit-test-result.png)

The captured execution outputs show `BUILD SUCCESS` and zero failures for these individual runs. They are evidence of the displayed test executions, not a claim that every test class has passed in a single full-suite run.

---

## Prerequisites

Install the following before running the tests:

- Java JDK 17 or later
- Apache Maven
- Google Chrome
- XAMPP (Apache and MySQL)
- Git

## Application Setup

1. Clone or download the AssetFlow PHP application:

   ```bash
   git clone https://github.com/shafinsoft/AssetFlow-PHP-Project.git
   ```

2. Place the application folder inside the XAMPP `htdocs` directory.
3. Start **Apache** and **MySQL** from the XAMPP Control Panel.
4. Open phpMyAdmin and import the SQL database file supplied with the application.
5. Configure the database connection in the PHP application.
6. Open the application in your browser:

   ```text
   http://localhost/AssetFlow
   ```

7. Confirm that the application and database are working before starting the automation tests.

## Run the Automation Tests

### 1. Clone the automation repository

```bash
git clone https://github.com/shafinsoft/AssetFlow-Selenium-Testing--Automation-Testing-.git
```

### 2. Open the Maven project directory

```bash
cd AssetFlow-Selenium-Testing--Automation-Testing-/assetflow-testing
```

### 3. Install dependencies and build the project

```bash
mvn clean install
```

### 4. Run all TestNG tests

```bash
mvn clean test
```

### 5. Run a specific test class

For example:

```bash
mvn -Dtest=ValidLoginTest test
```

Replace `ValidLoginTest` with another test class name to run a different test.

**Important:** Start XAMPP, make sure the AssetFlow database is imported, and verify the local application URL before executing the tests. Test data and login credentials must match your local database setup.

## Test Reports

Maven Surefire generates test reports in:

```text
target/surefire-reports/
```

The reports include:

- Passed test cases
- Failed test cases
- Skipped test cases
- Test execution errors

Run the following command to generate fresh reports:

```bash
mvn clean test
```

## Current Limitations

The current automation framework can be improved by:

- Implementing the Page Object Model (POM).
- Replacing `Thread.sleep()` with Selenium explicit waits.
- Moving test credentials into configuration files or environment variables.
- Generating unique test data for repeated execution.
- Improving exception handling and failure diagnostics.
- Capturing screenshots automatically when a test fails.
- Expanding automation coverage for additional application modules.

## Future Improvements

- Asset delete testing
- Category management testing
- Search and filter testing
- Maintenance management testing
- Favorites functionality testing
- Notification testing
- Report and CSV export testing
- Profile management testing
- Role-based access control testing
- Cross-browser testing
- Automated test reporting
- CI/CD integration

---

## Author

**MD Shakib Hasan Shafin**  
Computer Science & Engineering

**Project:** AssetFlow – Selenium Automation Testing

**GitHub:** https://github.com/shafinsoft

---

*This project was developed for learning and practicing software quality assurance and Selenium-based web automation testing.*
