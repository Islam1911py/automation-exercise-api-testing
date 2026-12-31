# Automation Exercise – Manual & Automated API Testing

A self-directed QA portfolio project testing the REST API of the [Automation Exercise](https://automationexercise.com/) public e-commerce practice site.

- **API documentation:** [API List](https://automationexercise.com/api_list)
- **Base URL:** `https://automationexercise.com/api`
- **Tools:** Postman, Postman test scripts, Collection Runner, Microsoft Excel

## Scope

Selected scenarios from the published API:

- **Products:** retrieve all products, unsupported HTTP method.
- **Search:** valid keyword, missing parameter.
- **Login:** valid and invalid credentials.
- **Account lifecycle:** create, duplicate email, update, verify update, delete, verify deletion.
- **Input validation:** missing parameters, empty email value, invalid email format.

## Approach

- Designed test cases from the API documentation, plus additional validation scenarios.
- Executed requests manually in Postman.
- Automated the checks with Postman test scripts and ran them with Collection Runner.
- Validated the HTTP status and the JSON `responseCode` separately.

## Results

**14 test cases: 12 passed, 2 failed, 2 defects logged.**

Collection run: 44 assertions, 41 passed, 3 failed, 0 errors. The 3 failures are expected and map to the two defects below.

| Defect | Severity | Summary |
|---|---|---|
| DEF-001 (TC-021) | Medium | Account is created with an invalid email format. |
| DEF-002 (TC-023) | High | An empty email value returns another user's personal details. |

The expected behavior for both is an assumption, as the API documentation does not define these rules.

**Observation:** several error responses return HTTP 200, with the error code only in the JSON body.

## How to Run

1. Import `Postman/Automation_Exercise.json` into Postman.
2. Select the collection and click **Run**.
3. Keep the request order, because the account tests depend on each other.

A new test email is generated on each run.

## Repository Structure

```text
├── Documentation/   Test cases, execution log, defect log, summary, traceability
├── Evidence/        Screenshots
├── Postman/         Postman collection with test scripts
└── README.md
```
