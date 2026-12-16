# Registration Test Data

This document contains test data for the hypothetical user registration form.

The test data is designed to support the test cases and cover:
- Valid input values.
- Invalid input values.
- Boundary values.
- Empty values.
- Default valid values for fields that are not being tested in a particular test case.

## 1. Username

**Requirements:**
- Required field.
- Minimum length: 3 characters.
- Maximum length: 15 characters.

| Test Data ID | Value | Description |
|---|---|---|
| TD-01 | `""` | Empty value |
| TD-02 | `Al` | Username Below Minimum Length |
| TD-03 | `Ann` | Username at Minimum Length |
| TD-04 | `AlexanderJoseph` | Username at Maximum Length |
| TD-05 | `AlexanderMichael` | Username Above Maximum Length |

## 2. Email

**Requirements:**
- Required field.
- Must have a valid email format.

| Test Data ID | Value | Description |
|---|---|---|
| TD-06 | `anna@example.com` | Example of valid email format |
| TD-07 | `""` | Empty value |

**Note:** Exact email validation rules have not been specified and require clarification.

## 3. Password

**Requirements:**
- Required field.
- Minimum length: 8 characters.
- Maximum length: 20 characters.

| Test Data ID | Value | Description |
|---|---|---|
| TD-08 | `""` | Empty value |
| TD-09 | `Amber-7` | Password Below Minimum Length |
| TD-10 | `Amber-7!` | Password at Minimum Length |
| TD-11 | `Amber-Fox.Quiet-Sky7` | Password at Maximum Length |
| TD-12 | `Amber-Fox.Quiet-Moon7` | Password Above Maximum Length |

## 4. Age

**Requirements:**
- Required field.
- Minimum value: 18.
- Maximum value: 100.

| Test Data ID | Value | Description |
|---|---|---|
| TD-13 | `""` | Empty value |
| TD-14 | `17` | Age Below Minimum Value |
| TD-15 | `18` | Age at Minimum Value |
| TD-16 | `100` | Age at Maximum Value |
| TD-17 | `101` | Age Above Maximum Value |

**Note:** These values assume that age is entered as a whole number. The input format still requires clarification.

## 5. Country

**Requirements:**
- Required field.
- Country must be selected from the available list.

| Test Data ID | Value | Description |
|---|---|---|
| TD-18 | `""` | Empty value |
| TD-19 | `France` | Selected country from the available list |

## 6. Default Valid Test Data

This data set is used as default valid input for fields that are not being tested in a particular test case.

| Test Data ID | Field | Value | Description |
|---|---|---|---|
| TD-20 | Username | `Anna` | Valid username |
| TD-21 | Email | `anna@example.com` | Example of valid email format |
| TD-22 | Password | `BlueSky-2026!` | Valid password |
| TD-23 | Age | `25` | Valid age |
| TD-24 | Country | `France` | Selected country from the available list |

## Notes

- Test data is based on the explicitly stated hypothetical requirements.
- Unspecified validation rules are not treated as confirmed requirements.
- Email validation rules require further clarification.
- Additional character restrictions for Username and Password require clarification.
- Age input format requires clarification.
- Default valid test data is used for fields that are not being tested in a particular test case.
- Test data IDs are unique and can be referenced in test cases.
