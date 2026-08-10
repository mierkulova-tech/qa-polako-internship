# Test Cases & Test Design

Examples of test cases created and maintained during my **QA Automation internship at Polako Hedonist**.

During the internship, I created and maintained **145+ test cases across 38 test suites** in Qase.io.

The examples below are anonymized and simplified for portfolio purposes.

---

## Test Design Approach

I used a combination of positive, negative, boundary, functional, regression, and exploratory testing.

My approach was to cover not only the expected user flow, but also invalid input, edge cases, and unexpected behaviour.

### Main Techniques

* Positive testing
* Negative testing
* Boundary Value Analysis
* Equivalence Partitioning
* Functional testing
* Regression testing
* Exploratory testing
* API testing
* E2E testing
* Security-oriented testing

---

# Example Test Cases

## 1. User Authentication

### TC-001 — Successful Login

**Priority:** High
**Type:** Positive

**Preconditions:**

* Registered user exists
* Login page is available

**Steps:**

1. Open the login page
2. Enter a valid email
3. Enter a valid password
4. Submit the form

**Expected Result:**

The user is successfully authenticated and redirected to the appropriate page.

---

### TC-002 — Login with Invalid Password

**Priority:** High
**Type:** Negative

**Steps:**

1. Open the login page
2. Enter a valid email
3. Enter an incorrect password
4. Submit the form

**Expected Result:**

Authentication fails and the user receives an appropriate error message.

---

### TC-003 — Login with Empty Required Fields

**Priority:** High
**Type:** Negative

**Steps:**

1. Open the login page
2. Leave required fields empty
3. Submit the form

**Expected Result:**

The form is not submitted and validation messages are displayed.

---

# 2. Input Validation

### TC-004 — Invalid Email Format

**Priority:** Medium
**Type:** Negative

**Test Data Examples:**

```text
user
user@
user@domain
@domain.com
```

**Expected Result:**

The application rejects invalid email formats and provides appropriate validation feedback.

---

### TC-005 — Boundary Value for Numeric Input

**Priority:** High
**Type:** Boundary

**Steps:**

1. Enter the minimum allowed value
2. Enter the maximum allowed value
3. Enter a value below the minimum
4. Enter a value above the maximum
5. Submit the form

**Expected Result:**

Valid boundary values are accepted, while values outside the allowed range are rejected safely.

---

### TC-006 — Unexpected Characters in Text Field

**Priority:** Medium
**Type:** Negative / Security

**Steps:**

1. Open a form containing a text field
2. Enter unexpected special characters
3. Submit the form
4. Check the response and displayed data

**Expected Result:**

The application validates and safely handles unexpected input without causing errors or unsafe behaviour.

---

# 3. Search

### TC-007 — Search with Valid Keyword

**Priority:** High
**Type:** Positive

**Steps:**

1. Enter a valid search term
2. Submit the search
3. Review the results

**Expected Result:**

Relevant results matching the search term are displayed.

---

### TC-008 — Search with Different Capitalization

**Priority:** Medium
**Type:** Functional / Edge Case

**Steps:**

1. Search using lowercase characters
2. Repeat the search using uppercase characters
3. Compare the results

**Expected Result:**

Search behaviour should be consistent according to the application's requirements.

---

### TC-009 — Search with No Results

**Priority:** Medium
**Type:** Negative

**Steps:**

1. Enter a keyword that should not match any available item
2. Submit the search

**Expected Result:**

The application displays an appropriate "no results" state instead of an error or broken UI.

---

# 4. User Profile

### TC-010 — Update Profile with Valid Data

**Priority:** Medium
**Type:** Positive

**Steps:**

1. Open the user profile
2. Edit a profile field
3. Enter valid data
4. Save the changes
5. Reload the page

**Expected Result:**

The updated information is saved and remains available after reloading.

---

### TC-011 — Profile Field with Invalid Input

**Priority:** High
**Type:** Negative / Validation

**Steps:**

1. Open the profile
2. Enter invalid or unexpected data
3. Save the changes

**Expected Result:**

The application validates the input and prevents invalid data from being saved.

---

# 5. API Testing

### TC-012 — API Request with Valid Authentication

**Priority:** High
**Type:** API / Positive

**Steps:**

1. Authenticate with valid credentials
2. Send a request to the protected endpoint
3. Inspect the response

**Expected Result:**

The server accepts the request and returns the expected response with the correct HTTP status code.

---

### TC-013 — API Request Without Authentication

**Priority:** High
**Type:** API / Negative / Security

**Steps:**

1. Send a request to a protected endpoint
2. Do not provide authentication credentials

**Expected Result:**

The server rejects the request and returns an appropriate authorization response.

---

### TC-014 — API Request with Invalid Input

**Priority:** High
**Type:** API / Negative

**Steps:**

1. Send a request containing invalid or unexpected data
2. Inspect the response
3. Verify application behaviour

**Expected Result:**

The API validates the input and returns an appropriate error response without causing unexpected application behaviour.

---

# 6. Regression Testing

### TC-015 — Regression Check After Feature Changes

**Priority:** High
**Type:** Regression

**Steps:**

1. Identify functionality affected by a recent change
2. Execute related existing test cases
3. Verify dependent functionality
4. Compare the result with the expected behaviour

**Expected Result:**

Existing functionality continues to work after the new changes are introduced.

---

# Test Case Quality Criteria

When creating test cases, I focused on making them:

* Clear
* Reproducible
* Specific
* Traceable to expected behaviour
* Easy for another tester to execute
* Useful for regression testing

A good test case should answer three basic questions:

> **What am I testing?**

> **How can I reproduce the scenario?**

> **What should happen?**

---

# Test Coverage Mindset

The goal of the test suite was not simply to increase the number of test cases.

I focused on covering:

**Happy Path → Negative Scenarios → Boundary Values → Edge Cases → Regression**

This approach helped me discover issues that would not necessarily appear during normal user flows.

---

# Summary

**145+ test cases**
**38 test suites**
**Functional + Negative + Boundary + Regression + API + E2E testing**

The test design experience helped me develop a more structured approach to QA and strengthened my ability to think about how an application behaves beyond its expected use cases.
