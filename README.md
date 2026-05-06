# Facebook Sign-Up Automation

This repository contains a Selenium WebDriver script written in Java to automate the registration process on Facebook. It demonstrates how to handle dynamic elements, dropdowns, and basic form validation.

## 🚀 Features
- **Automated Navigation:** Opens Facebook and navigates to the 'Create New Account' modal.
- **Form Filling:** Automatically enters user details like First Name, Surname, and Mobile Number.
- **Dropdown Interaction:** Selects Date of Birth (Day, Month, Year) using custom XPath selectors.
- **JavaScript Executor:** Uses JS clicks to interact with elements that may be hidden or obscured.
- **Error Handling:** Validates and prints error messages for missing required fields (like password).

## 🛠️ Prerequisites
- **Java JDK:** 8 or higher.
- **Selenium WebDriver:** Java bindings.
- **WebDriver Manager:** Or manual setup of `chromedriver`.
- **Browser:** Google Chrome.

## 📂 Project Structure
- **Package:** `project`
- **Main Class:** `SelectDOBFromDropdown.java`

## ⚙️ Configuration
The script currently uses dynamic IDs which Facebook often changes. If the script fails, update the selectors in the code to use more stable attributes:
- `By.name("firstname")`
- `By.name("lastname")`
- `By.name("reg_email__")`

## 📝 How to Use
1. Clone the repository.
2. Add Selenium JARs to your project build path.
3. Update the `chromedriver` path if not using a manager.
4. Run `SelectDOBFromDropdown.java` as a Java Application.

## ⚠️ Disclaimer
This project is for educational purposes only. Automating account creation on platforms like Facebook may violate their Terms of Service.
