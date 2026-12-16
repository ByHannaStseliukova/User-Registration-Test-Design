# User Registration — Manual QA Test Design

## About the Project

This is an educational Manual QA portfolio project focused on test design for a hypothetical user registration form.

The project demonstrates how manual testing documentation can be created based on requirements, without programming or testing a real application.

## Project Goals

- Analyze requirements and identify ambiguities.
- Apply test design techniques.
- Create equivalence partitions.
- Identify boundary values.
- Use decision table testing.
- Design manual test cases.
- Prepare test data for different scenarios.
- Document test design decisions and limitations.

## Test Design Techniques

| Technique | Status | Description |
|---|---|---|
| Requirements Analysis | Completed | Identified unclear and unspecified requirements. |
| Equivalence Partitioning (EP) | Completed | Divided input data into valid and invalid equivalence classes. |
| Boundary Value Analysis (BVA) | Completed | Identified and analyzed boundary values. |
| Decision Table Testing | Completed | Covered combinations of valid and invalid registration fields. |
| State Transition Testing | Not Applied | Current requirements do not define system states or transition rules. |

## Scope

The project covers the following registration fields:

- **Username**
  - Required.
  - Minimum length: 3 characters.
  - Maximum length: 15 characters.

- **Email**
  - Required.
  - Must have a valid email format.

- **Password**
  - Required.
  - Minimum length: 8 characters.
  - Maximum length: 20 characters.

- **Age**
  - Required.
  - Minimum value: 18.
  - Maximum value: 100.

- **Country**
  - Required.
  - Must be selected from the available list.

- **Registration Submission**
  - Registration is successful when all fields contain valid data.
  - Registration is unsuccessful if at least one field is invalid.

## Project Structure

```text
User-Registration-Test-Design/
│
├── README.md
├── requirements.md
├── requirements-analysis.md
│
├── test-design/
│   ├── equivalence-partitioning.md
│   ├── boundary-value-analysis.md
│   └── decision-table.md
│
├── test-cases/
│   └── registration-test-cases.md
│
├── test-data/
│   └── registration-test-data.md
│
└── test-summary.md
```

## Project Status

**In Progress**

Requirements analysis, test design techniques, test cases, and test data have been prepared.

Final documentation review and test summary are still pending.

## Limitations

- The project is based on hypothetical requirements.
- No real application is available for testing.
- Test cases are designed but have not been executed.
- Some validation rules require further clarification, including detailed email format rules, username and password character restrictions, and age input format.
- State Transition Testing was not applied because the available requirements do not define system states and transition rules.

## Disclaimer

This project is created for educational and portfolio purposes.

It demonstrates Manual QA test design skills and documentation practices. It does not represent actual testing of a live application.
