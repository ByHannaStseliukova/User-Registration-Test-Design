# Equivalence Partitioning

This document describes equivalence classes for the fields of the hypothetical user registration form.

## 1. Username

**Requirements:**
- Required field.
- Minimum length: 3 characters.
- Maximum length: 15 characters.

**Equivalence Classes:**

| Class | Input | Expected Result |
|---|---|---|
| EC-01 | Empty value | Invalid |
| EC-02 | Less than 3 characters | Invalid |
| EC-03 | From 3 to 15 characters | Valid |
| EC-04 | More than 15 characters | Invalid |

**Test Examples:**

| Class | Test Data | Expected Result |
|---|---|---|
| EC-01 | `""` | Invalid |
| EC-02 | `Al` | Invalid |
| EC-03 | `Anna` | Valid |
| EC-04 | `AlexanderMichael` | Invalid |

## 2. Email

**Requirements:**
- Required field.
- Must have a valid email format.

**Equivalence Classes:**

| Class | Input | Expected Result |
|---|---|---|
| EC-01 | Empty value | Invalid |
| EC-02 | Non-empty value with valid email format | Valid — format rules need clarification |
| EC-03 | Non-empty value with invalid email format | Invalid — format rules need clarification |

**Note:** Exact email validation rules have not been specified and require clarification.

## 3. Password

**Requirements:**
- Required field.
- Minimum length: 8 characters.
- Maximum length: 20 characters.

**Equivalence Classes:**

| Class | Input | Expected Result |
|---|---|---|
| EC-01 | Empty value | Invalid |
| EC-02 | Less than 8 characters | Invalid |
| EC-03 | From 8 to 20 characters | Valid |
| EC-04 | More than 20 characters | Invalid |

## 4. Age

**Requirements:**
- Required field.
- Minimum value: 18.
- Maximum value: 100.

**Equivalence Classes:**

| Class | Input | Expected Result |
|---|---|---|
| EC-01 | Empty value | Invalid |
| EC-02 | Less than 18 | Invalid |
| EC-03 | From 18 to 100 | Valid |
| EC-04 | More than 100 | Invalid |

**Note:** It has not yet been clarified whether age is entered as a whole number or another format.

## 5. Country

**Requirements:**
- Required field.
- Country must be selected from the available list.

**Equivalence Classes:**

| Class | Input | Expected Result |
|---|---|---|
| EC-01 | Empty value | Invalid |
| EC-02 | Any country from the available list | Valid |

## Notes

- Equivalence classes are based on the explicitly stated hypothetical requirements.
- Unspecified validation rules are not assumed to be confirmed.
- Email validation rules require further clarification.
- Additional character restrictions for Username and Password require clarification.
- Age input format requires clarification.
- Expected results may need to be updated after requirements clarification.
