# QA Automation Internship — Polako Hedonist

**Olena Mierkulova**
**QA Engineer | Test Automation & API Testing | Python | Playwright | Pytest | OWASP**

A practical portfolio documenting my **3-month QA Automation internship at Polako Hedonist** from March 25 to June 5, 2026.

This repository showcases my hands-on experience in manual and automated testing, API validation, bug investigation, test case design, and security-oriented testing.

> **Goal:** Build reliable software by finding functional, logical, and security-related issues before they reach users.

---

## Internship Overview

**Role:** QA Automation Intern
**Company:** Polako Hedonist
**Duration:** March 25 – June 5, 2026
**Format:** Practical QA Automation Internship

During the internship, I worked with a real web application and gained hands-on experience across the QA lifecycle — from test case design and manual testing to automated E2E testing and bug investigation.

### Key Results

* **145+ test cases** created and maintained
* **38 test suites** structured in Qase.io
* **12+ bugs and issues** independently discovered and documented
* Testing across **desktop and mobile web**
* Manual, functional, regression, API, and E2E testing
* Automated tests using **Python, Pytest, and Playwright**
* CI/CD workflows with **GitHub Actions**

---

## Testing Scope

During the internship, I tested different parts of the application from both functional and technical perspectives.

### Functional Testing

* User registration and authentication
* User profiles
* Forms and input validation
* Search functionality
* Navigation and routing
* Multilingual functionality
* Business logic
* Draft and content management
* Positive and negative scenarios
* Regression scenarios

### API Testing

* REST API endpoints
* Request and response validation
* HTTP status codes
* Authentication and authorization
* Input validation
* Boundary value testing
* Negative testing
* Unexpected input handling

### End-to-End Testing

* Critical user flows
* User interactions across multiple pages
* Form submission workflows
* Authentication flows
* Regression scenarios
* Cross-browser behaviour

### UI / UX Testing

* Responsive layouts
* Desktop and mobile web
* Dark Mode
* Browser autofill behaviour
* Search results
* UI consistency
* Error messages and visual feedback

### Security-Oriented Testing

As part of my testing approach, I also performed security-oriented checks focused on:

* Input validation
* Unexpected and malicious input
* Boundary conditions
* Access control behaviour
* Potential injection risks
* Application stability under unexpected input
* OWASP Top 10-related testing concepts

---

# Bug Reports & Security Findings

During the internship, I independently discovered, investigated, and documented **12+ issues** using Linear.

The findings covered functional behaviour, business logic, UI/UX, input validation, and security-related risks.

> **Note:** The examples below are anonymized and contain no confidential application data, credentials, or private source code.

## Security & Critical Findings

| Finding                                 | Severity | What I found                                                                                    | Testing approach                                                        |
| --------------------------------------- | -------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Potential Stored SQL Injection Risk** | High     | An API endpoint accepted and stored unsafe input without appropriate server-side validation.    | API testing, negative testing, input validation, OWASP-oriented testing |
| **Integer Overflow / DoS Risk**         | High     | Unexpectedly large numeric input caused backend instability and abnormal application behaviour. | Boundary value analysis, negative testing, backend behaviour analysis   |
| **Input Validation Gaps**               | High     | Name fields accepted unexpected characters and potentially unsafe payloads.                     | Negative testing, boundary testing, input validation                    |

## Functional & Logic Findings

Examples of functional and business-logic issues I identified:

* Broken routing in the English version of the application
* Missing form fields
* Language synchronization issues
* Missing functionality for newly created drafts
* Business logic allowing invalid promotional configurations

## UI / UX Findings

I also identified issues related to:

* Search behaviour and case sensitivity
* Dark Mode and browser autofill visibility
* Responsive layouts and horizontal scrolling
* Video player behaviour
* Price formatting and excessive decimal precision

## Bug Reporting

For each issue, I focused on making the report useful for developers by documenting:

* Clear reproduction steps
* Expected result
* Actual result
* Environment and affected functionality
* Severity and impact
* Screenshots or video evidence where appropriate
* Additional technical observations

This helped me develop a structured approach to investigating problems and communicating them clearly to a development team.

---

# Test Case Design

I created and maintained **145+ test cases across 38 test suites** in Qase.io.

The test suite covered both expected user behaviour and unexpected or edge-case scenarios.

### Areas covered

* Authentication
* User profiles
* Forms
* Search
* Business logic
* API behaviour
* Input validation
* Negative scenarios
* Boundary conditions
* UI behaviour
* Regression scenarios

### Testing techniques

* Positive testing
* Negative testing
* Boundary Value Analysis
* Equivalence Partitioning
* Regression testing
* Functional testing
* Exploratory testing
* E2E testing
* Security-oriented testing

The focus was not only on verifying that features worked as expected, but also on identifying how the application behaved outside the normal "happy path".

---

# Test Automation

During the internship, I developed and maintained automated E2E tests using **Python, Pytest, and Playwright**.

The automation focused on reusable test structures, critical user flows, and regression coverage.

## Technologies

* **Python** — test scripting and automation
* **Pytest** — test execution and fixtures
* **Playwright** — browser automation and E2E testing
* **Page Object Model (POM)** — reusable page and component structures
* **GitHub Actions** — CI/CD automation

## Automation Approach

I worked with the **Page Object Model (POM)** to separate test logic from page interaction logic and make automated tests easier to maintain.

The automated tests covered scenarios such as:

* User authentication
* Form interactions
* Navigation
* User workflows
* Positive and negative scenarios
* Regression scenarios
* Validation of expected UI behaviour

### Example Structure

```text
tests/
├── test_auth.py
├── test_profile.py
├── test_forms.py
└── test_navigation.py

pages/
├── login_page.py
├── profile_page.py
├── form_page.py
└── base_page.py

conftest.py
pytest.ini
```

> The structure above represents the automation approach demonstrated in my work and is provided as a portfolio example.

## CI/CD

I also worked with **GitHub Actions** to automate test execution as part of a CI/CD workflow.

This helped me understand how automated tests can be integrated into the development process and provide feedback when changes are introduced.

---

# API Testing

API testing was an important part of my QA practice.

I worked with REST APIs to validate application behaviour independently from the user interface.

### Areas tested

* HTTP methods and endpoints
* Status codes
* Request parameters
* Request and response data
* Authentication
* Authorization
* Input validation
* Negative scenarios
* Boundary values
* Unexpected input
* Error handling

### Tools

* **Postman**
* REST API
* Chrome DevTools
* Python
* Pytest

API testing also helped me better understand how frontend behaviour connects with backend logic — an important part of my development toward security-focused testing.

---

# Security Testing Mindset

One of the most valuable outcomes of this internship was developing a stronger security-oriented approach to QA.

Instead of asking only:

> **"Does the feature work?"**

I learned to also ask:

> **"What happens when the user does something unexpected?"**

> **"What assumptions does the application make?"**

> **"What happens at the boundaries?"**

> **"Can invalid input affect the system?"**

> **"Could this behaviour create a security or reliability risk?"**

This approach strengthened my interest in **Application Security and Security Testing**.

I see QA as a strong foundation for security because good security testing also requires understanding application logic, identifying unexpected behaviour, and thinking beyond the happy path.

---

# Tools & Technologies

| Area            | Tools / Technologies                                        |
| --------------- | ----------------------------------------------------------- |
| Programming     | Python                                                      |
| Test Automation | Playwright, Pytest                                          |
| API Testing     | REST API, Postman                                           |
| Test Management | Qase.io                                                     |
| Bug Tracking    | Linear                                                      |
| CI/CD           | GitHub Actions                                              |
| Browser Testing | Chrome DevTools                                             |
| Testing         | Functional, Regression, E2E, Negative, Boundary Testing     |
| Security        | OWASP Top 10 principles, Input Validation, Security Testing |

---

# What I Learned

This internship helped me develop skills beyond simply writing automated tests.

## Technical Skills

* Writing maintainable automated tests
* Structuring tests using Page Object Model
* Testing REST APIs
* Debugging unexpected application behaviour
* Working with CI/CD workflows
* Writing reproducible bug reports
* Designing structured test cases

## QA Mindset

* Thinking in edge cases
* Investigating unexpected behaviour
* Prioritizing issues by impact
* Validating assumptions
* Testing beyond the happy path
* Communicating technical findings clearly

## Security Mindset

* Looking for unsafe input handling
* Thinking about application boundaries
* Identifying potential security risks
* Testing unexpected and malicious input
* Considering how application behaviour can affect reliability and security

---

# Related Project — CozyBooking

My internship experience also complements my final development project, **CozyBooking**.

CozyBooking is a property rental REST API built with:

* Django REST Framework
* PostgreSQL
* Docker
* JWT Authentication
* Rate Limiting
* Race-condition protection

The project helped me understand backend architecture from the development side, while my QA experience taught me to examine the same type of system from a testing and risk perspective.

**Project:**
https://github.com/mierkulova-tech/cozybooking-demo

---

# Career Direction

I am currently developing as a **QA Engineer / QA Automation Engineer** with a strong interest in **API Testing, Security Testing, and Application Security**.

My current direction:

```text
QA Automation
      ↓
API & Security Testing
      ↓
Application Security
```

I want to combine my experience in Python, automated testing, backend systems, and security-oriented thinking to build more reliable and secure software.

---

# Internship Recommendation

I successfully completed the internship and received a recommendation from **Roman Surkov, Lead of Internship**.

The recommendation highlights my experience with:

* Desktop and mobile web testing
* Test case creation
* Bug reporting
* E2E automation with Playwright and Python
* CI/CD workflows with GitHub Actions
* Technical problem-solving
* Attention to detail

---

# Disclaimer

This repository is a portfolio representation of my internship experience.

All examples are **anonymized** and intended to demonstrate my testing approach, technical skills, and professional learning.

No confidential source code, credentials, private application data, or proprietary materials are included.

---

## Contact

**LinkedIn:**
https://www.linkedin.com/in/o-mierkulova/

**GitHub:**
https://github.com/mierkulova-tech
