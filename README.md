# 🍬 Sweet Shop Automation Framework

## 📌 Project Overview

This project is a **Selenium Automation Testing Framework** developed for the Sweet Shop web application. It validates core functionalities such as authentication, product browsing, basket operations, account details, and navigation.

The framework is built using **Java, Selenium WebDriver, TestNG, and Maven**, following the **Page Object Model (POM)** design pattern for maintainability and scalability.

---

## 🛠️ Tech Stack

* **Language**: Java
* **Automation Tool**: Selenium WebDriver
* **Test Framework**: TestNG
* **Build Tool**: Maven
* **Reporting**: Extent Reports
* **Design Pattern**: Page Object Model (POM)

---

## 📂 Project Structure

```
SweetShopAutomation/
│
├── src/test/java/
│   ├── base/
│   │   ├── BaseTest.java
│   │   ├── BasePage.java
│   │
│   ├── pages/
│   │   ├── LoginPage.java
│   │   ├── SweetsPage.java
│   │   ├── BasketPage.java
│   │   ├── AccountPage.java
│   │   ├── NavigationPage.java
│   │
│   ├── tests/
│   │   ├── LoginTest.java
│   │   ├── ProductTest.java
│   │   ├── BasketTest.java
│   │   ├── AccountTest.java
│   │   ├── NavigationTest.java
│   │
│   ├── utils/
│   │   ├── ConfigReader.java
│   │   ├── ScreenshotUtil.java
│   │   ├── ExtentManager.java
│   │   ├── Listener.java
│
├── src/test/resources/
│   ├── config.properties
│
├── testng.xml
├── pom.xml
├── screenshots/
├── reports/
```

---

## 🚀 Features Implemented

### 🔐 1. Authentication Module

* Valid login with multiple user accounts
* Invalid login validation
* Error message handling

---

### 🍭 2. Product Module

* Verify sweets listing page displays products
* Validate presence of "Add to Basket" buttons
* Ensure products persist after navigation

---

### 🧺 3. Basket Module

* Add product to basket
* Verify basket count updates
* Validate product details in basket
* Remove product with alert handling
* Add multiple products and verify

---

### 👤 4. Account Module

* Validate user name after login
* Verify order history section
* Validate order details (date & total amount)

---

### 🧭 5. Navigation Module

* Verify navbar links (Home, Sweets, About, Login)
* Validate About page heading
* Verify footer content

---

## ⚙️ Framework Highlights

### ✔ Page Object Model (POM)

* Separation of test logic and UI elements
* Improved maintainability

### ✔ Explicit Waits

* Used `WebDriverWait` for stable execution
* No hardcoded waits

### ✔ Data-Driven Testing

* Implemented using TestNG `@DataProvider`

### ✔ Screenshot on Failure

* Automatically captures screenshots using TestNG Listener

### ✔ Extent Reports

* Generates HTML reports after execution

---

## ▶️ How to Run the Project

### 🔹 Prerequisites

* Java 17+
* Maven installed
* Chrome browser

---

### 🔹 Run Tests

```bash
mvn clean test
```

OR using TestNG:

* Right-click `testng.xml`
* Run as → TestNG Suite

---

## 📊 Test Execution Summary

* All modules successfully automated
* All test cases passing
* Framework handles dynamic UI and edge cases

---

## ⚠️ Important Notes

* Home navigation is implemented using **navbar-brand (logo)** instead of a text link
* No logout functionality available in the application
* No separate product detail page available
* Order validation is conditional based on data availability
* Error messages may appear dynamically (handled using waits)

---

## 📸 Reporting & Screenshots

* Screenshots are captured **only on test failure**
* Extent Report is generated in `/reports` folder

---

## 💡 Future Improvements

* Add Cross-browser testing
* Integrate CI/CD (GitHub Actions / Jenkins)
* Add API testing integration
* Enhance reporting with logs

---

## 👩‍💻 Author

**Deepika Kantheti**

---

## 🎉 Conclusion

This project demonstrates a complete automation framework with real-world testing practices, including handling dynamic elements, alerts, conditional validations, and structured test design.
