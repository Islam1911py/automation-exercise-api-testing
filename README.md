# Automation Exercise – Manual API Testing

## Project Overview

A self-directed Manual API Testing project based on the Automation Exercise public e-commerce practice platform.

The project focuses on testing REST API functionality, validating requests and responses, checking input validation, and verifying user account operations.

## Application Under Test

- **Website:** [Automation Exercise](https://automationexercise.com/)
- **API Documentation:** [Automation Exercise API List](https://automationexercise.com/api_list)
- **Base URL:** `https://automationexercise.com/api`

## Tools & Technologies

- Postman
- Postman Collection Runner
- REST API
- HTTP Methods
- JSON
- Microsoft Excel

## Testing Scope

### 1. Products
- Retrieve all products.
- Validate product response data and structure.
- Verify unsupported HTTP methods.

### 2. Product Search
- Search products using valid keywords.
- Test requests with missing search parameters.
- Test searches using unmatched keywords.

### 3. User Accounts & Authentication
- Create a new account.
- Verify login with valid credentials.
- Test login with invalid credentials.
- Verify duplicate email handling.
- Retrieve user account details.
- Update account information.
- Verify updated account details.
- Delete an account.
- Verify account deletion.

### 4. Negative & Exploratory Testing
- Missing required parameters.
- Empty parameter values.
- Invalid email format.
- Duplicate account registration.
- Unexpected API behavior.

## Testing Approach

- Designed and executed API test cases based on the API documentation and additional validation scenarios.
- Validated HTTP status codes and JSON response codes separately.
- Inspected response bodies and returned data.
- Performed positive, negative, and exploratory testing.
- Used Postman Collection Runner to execute the API requests and review execution results.
- Recorded actual results and documented findings with supporting screenshots.

## Execution Results

**Latest Recorded Postman Collection Run**

| Metric | Result |
|---|---:|
| Total Assertions | 44 |
| Passed | 41 |
| Failed | 3 |
| Skipped | 0 |
| Errors | 0 |

The failed assertions were associated with two test scenarios:

- **TC-021 – Invalid Email Format:** The API accepted an invalid email format and returned a successful account creation response.
- **TC-023 – Empty Email Value:** The API returned a user record when an empty email value was submitted.

Both findings are documented in the project Defect Log with supporting evidence.

## Project Deliverables

### Documentation
Excel workbook containing:
- Test Cases
- Test Execution Log
- Defect Log
- Test Summary
- Traceability Information

### Postman
Postman Collection containing the API requests used for the test scenarios.

### Evidence
Screenshots supporting the documented API test execution and findings.

## Repository Structure

```text
automation-exercise-api-testing/
│
├── Documentation/
│   └── Manual_Exercise_API_Testing.xlsx
├── Evidence/
│   ├── Empty_Email_Response.png
│   ├── Invalid_Email_Format.png
│   ├── Runner_Detailed_Results.png
│   └── Runner_Failed_Assertions.png
│
├── Postman/
│   └── Automation_Exercise.json
│
└── README.md
```

## Project Classification

**Manual API Testing – QA Portfolio Project**

This project demonstrates practical experience in API test design, Postman request execution, response validation, negative testing, and defect documentation.
