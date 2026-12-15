# Decision Table Testing

This document describes decision table testing for the hypothetical user registration form.

## Conditions

- C1: Username is valid.
- C2: Email is valid.
- C3: Password is valid.
- C4: Age is valid.
- C5: Country is valid.

## Action

- A1: Registration result.

## Business Rule

Registration is successful only when all five conditions are valid.

If at least one condition is invalid, registration fails.

## Decision Table

| Conditions / Rules | R1 | R2 | R3 | R4 | R5 | R6 |
|---|---|---|---|---|---|---|
| C1: Username valid | Yes | No | Yes | Yes | Yes | Yes |
| C2: Email valid | Yes | Yes | No | Yes | Yes | Yes |
| C3: Password valid | Yes | Yes | Yes | No | Yes | Yes |
| C4: Age valid | Yes | Yes | Yes | Yes | No | Yes |
| C5: Country valid | Yes | Yes | Yes | Yes | Yes | No |
| **A1: Registration result** | Success | Fail | Fail | Fail | Fail | Fail |

## Rules Description

- R1: All fields are valid. Registration is successful.
- R2: Username is invalid. Registration fails.
- R3: Email is invalid. Registration fails.
- R4: Password is invalid. Registration fails.
- R5: Age is invalid. Registration fails.
- R6: Country is invalid. Registration fails.

## Test Coverage

The decision table covers:
- One combination where all fields are valid.
- Five combinations where one field at a time is invalid while all other fields are valid.

The table contains 6 representative combinations out of 32 theoretically possible combinations.

## Limitations

- Combinations with two or more invalid fields are not included.
- The table is based on the explicitly stated hypothetical requirements.
- Detailed field validation rules are documented separately in Equivalence Partitioning and Boundary Value Analysis.

## Conclusion

The decision table demonstrates that registration succeeds only when all five fields are valid.

If at least one field is invalid, registration fails.
