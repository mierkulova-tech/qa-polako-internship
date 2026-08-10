# Bug Reports & Security Findings

Selected examples from my QA Automation internship at **Polako Hedonist**.

During the internship, I independently discovered, investigated, and documented **12+ issues** covering functional behaviour, business logic, UI/UX, input validation, and security-related risks.

The findings below are presented in an **anonymized format** for portfolio purposes.

## What I Focused On

When investigating an issue, I looked beyond whether a feature simply worked. I also considered:

* What happens with unexpected input?
* What happens at boundary values?
* Does the application validate user input correctly?
* Does the behaviour match the expected business logic?
* Could the issue affect other users or system stability?
* Could the behaviour indicate a security risk?

## Severity Classification

I used severity and impact to help prioritize reported issues.

| Severity   | Meaning                                                         |
| ---------- | --------------------------------------------------------------- |
| **High**   | Significant functional, security, stability, or business impact |
| **Medium** | Noticeable impact that affects functionality or user experience |
| **Low**    | Minor issue with limited impact                                 |

---

# Security & Critical Findings

The following examples demonstrate my security-oriented testing approach.

> **Important:** No confidential application data, credentials, private URLs, source code, or exploitable production details are included.

---

## 1. Potential Stored SQL Injection Risk

**Severity:** High

### What I Found

An API endpoint accepted and stored unsafe input without appropriate server-side validation.

The behaviour indicated a potential injection risk and showed that relying on client-side validation alone was insufficient.

### Testing Approach

* REST API testing
* Negative testing
* Input validation testing
* Malicious input testing
* OWASP-oriented security testing

### Expected Behaviour

The server should validate and safely handle user-controlled input before processing or storing it.

### Actual Behaviour

Unexpected input was accepted and stored by the application.

### Skills Demonstrated

`API Testing` `Input Validation` `Security Testing` `OWASP` `Negative Testing`

---

## 2. Integer Overflow / DoS Risk

**Severity:** High

### What I Found

Unexpectedly large numeric input caused backend instability and abnormal application behaviour.

### Testing Approach

I tested boundary and extreme input values instead of limiting testing to normal user scenarios.

### Expected Behaviour

The application should validate numeric input and reject values outside the permitted range without affecting system stability.

### Actual Behaviour

Extreme input caused abnormal backend behaviour and affected application stability.

### Skills Demonstrated

`Boundary Value Analysis` `Negative Testing` `Backend Testing` `DoS Risk Analysis`

---

## 3. Input Validation Gaps

**Severity:** High

### What I Found

Name fields accepted unexpected characters and potentially unsafe payloads.

### Testing Approach

* Boundary testing
* Negative testing
* Input validation
* Security-oriented testing
* Data integrity checks

### Expected Behaviour

The application should validate and sanitize user-controlled input according to the field requirements.

### Actual Behaviour

Unexpected input was accepted and stored/rendered by the application.

### Skills Demonstrated

`Input Validation` `Negative Testing` `Security Testing` `Data Integrity`



# Functional & Logic Findings

Not all issues were security-related. A significant part of my testing focused on verifying whether the application behaved according to its functional requirements and business logic.

---

## 4. Broken Profile Routing in English Version

**Severity:** High

### What I Found

The **Profile** navigation link stopped working correctly after switching the application to the English language.

### Testing Approach

* Functional testing
* Navigation testing
* Multilingual testing
* Regression testing

### Expected Behaviour

The Profile link should navigate to the correct profile page regardless of the selected language.

### Actual Behaviour

The link did not navigate to the expected destination in the English version.

### Skills Demonstrated

`Functional Testing` `Navigation Testing` `Localization Testing` `Regression Testing`

---

## 5. Missing Form Field & Language Synchronization Issue

**Severity:** High

### What I Found

A required title field was missing from the main form, while changes made in one language were not correctly synchronized with another language version.

### Testing Approach

* Functional testing
* Form validation
* Localization testing
* Cross-language comparison

### Expected Behaviour

All required fields should be available, and content changes should remain consistent across supported languages.

### Actual Behaviour

The required field was missing and language versions could become inconsistent.

### Skills Demonstrated

`Functional Testing` `Form Testing` `Localization Testing` `Data Consistency`

---

## 6. Missing Delete Action for New Drafts

**Severity:** High

### What I Found

Newly created drafts did not display the expected delete action.

### Testing Approach

* Functional testing
* UI testing
* User workflow testing
* Exploratory testing

### Expected Behaviour

Users should be able to remove newly created drafts using the available delete functionality.

### Actual Behaviour

The delete action was missing for newly created drafts.

### Skills Demonstrated

`Functional Testing` `Exploratory Testing` `UI Testing` `User Flow Testing`

---

## 7. Invalid Promotional Configuration

**Severity:** Low

### What I Found

The application allowed creation of a promotional configuration with a **0% discount**.

### Testing Approach

I tested boundary and edge-case values rather than only typical discount values.

### Expected Behaviour

The application should prevent configurations that have no meaningful promotional effect if they are outside the intended business rules.

### Actual Behaviour

A 0% promotional configuration could be created successfully.

### Skills Demonstrated

`Business Logic Testing` `Boundary Testing` `Negative Testing` `Requirements Analysis`

---


# UI / UX Findings

I also tested the application from the user's perspective, looking for visual inconsistencies, usability problems, and responsive behaviour issues.

---

## 8. Search Results & Case Sensitivity

**Severity:** Medium

### What I Found

Search behaviour was inconsistent depending on the capitalization of the entered text and could return unexpected results.

### Testing Approach

* Functional testing
* Exploratory testing
* Positive and negative scenarios
* Input variation testing

### Expected Behaviour

Search should provide consistent and relevant results regardless of reasonable capitalization differences.

### Actual Behaviour

Changing the capitalization of the search input could affect the returned results.

### Skills Demonstrated

`Functional Testing` `Exploratory Testing` `Search Testing`

---

## 9. Invisible Autofill Text in Dark Mode

**Severity:** Low

### What I Found

Browser autofill behaviour caused text visibility problems when the application was displayed in Dark Mode.

### Testing Approach

* UI testing
* Dark Mode testing
* Browser compatibility testing
* Visual validation

### Expected Behaviour

Autofilled text should remain clearly visible and readable.

### Actual Behaviour

The autofilled text could become difficult or impossible to read because of insufficient visual contrast.

### Skills Demonstrated

`UI Testing` `Dark Mode Testing` `Browser Testing` `Accessibility Awareness`

---

## 10. Horizontal Scrolling and UI Clipping

**Severity:** Medium

### What I Found

A table could extend beyond the visible viewport and create horizontal scrolling and UI clipping at certain screen sizes.

### Testing Approach

* Responsive testing
* Different viewport sizes
* Desktop and mobile web testing
* Visual inspection

### Expected Behaviour

Content should remain usable without unexpected clipping or layout problems.

### Actual Behaviour

The table exceeded the available viewport width.

### Skills Demonstrated

`Responsive Testing` `Mobile Testing` `UI Testing`

---

## 11. Video Player Error

**Severity:** Medium

### What I Found

The embedded video player displayed an error when a YouTube playlist URL was used.

### Testing Approach

* Functional testing
* Input variation
* Media functionality testing
* Negative testing

### Expected Behaviour

Supported video URLs should load and play correctly.

### Actual Behaviour

The player displayed a black screen and an error instead of loading the expected content.

### Skills Demonstrated

`Functional Testing` `Negative Testing` `Input Validation`

---

## 12. Excessive Price Precision

**Severity:** Low

### What I Found

Price values could be displayed with excessive decimal precision, reducing readability.

### Testing Approach

* UI testing
* Data presentation testing
* Boundary and formatting checks

### Expected Behaviour

Prices should be displayed using an appropriate and consistent monetary format.

### Actual Behaviour

Long decimal values could appear in the user interface.

### Skills Demonstrated

`UI Testing` `Data Validation` `Boundary Testing`


# Findings Summary

The internship resulted in **12+ independently discovered and documented issues** across security, backend behaviour, functionality, business logic, and UI/UX.

|  # | Finding                                       | Area                        | Severity |
| -: | --------------------------------------------- | --------------------------- | -------- |
|  1 | Potential Stored SQL Injection Risk           | Security / API              | High     |
|  2 | Integer Overflow / DoS Risk                   | Security / Backend          | High     |
|  3 | Input Validation Gaps                         | Security / Input Validation | High     |
|  4 | Broken Profile Routing                        | Functional / Localization   | High     |
|  5 | Missing Form Field & Language Synchronization | Functional / Localization   | High     |
|  6 | Missing Delete Action for New Drafts          | Functional / UI             | High     |
|  7 | Invalid Promotional Configuration             | Business Logic              | Low      |
|  8 | Search Results & Case Sensitivity             | Functional / Search         | Medium   |
|  9 | Invisible Autofill Text in Dark Mode          | UI / UX                     | Low      |
| 10 | Horizontal Scrolling & UI Clipping            | UI / Responsive             | Medium   |
| 11 | Video Player Error                            | Functional / Media          | Medium   |
| 12 | Excessive Price Precision                     | UI / Data Presentation      | Low      |

---


# What These Findings Demonstrate

These findings demonstrate my ability to approach testing from multiple perspectives:

### Functional

Does the feature behave according to its intended requirements?

### Technical

What happens when the system receives unexpected or boundary input?

### User Experience

Can users actually use the feature comfortably and consistently?

### Security

Could unexpected input or application behaviour create a security or reliability risk?

### Communication

Can the issue be reproduced, understood, prioritized, and communicated clearly to developers?

---


# Key Takeaways

This experience taught me that effective QA is not simply about finding as many bugs as possible.

The most valuable part is understanding:

**What happened → Why it happened → How serious it is → How to reproduce it → What risk it creates.**

That mindset is something I want to continue developing as I grow from **QA Automation toward Application Security and Security Testing**.

