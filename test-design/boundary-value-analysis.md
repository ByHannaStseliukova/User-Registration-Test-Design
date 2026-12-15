# Boundary Value Analysis

This document describes boundary value analysis for the fields of the hypothetical user registration form.

The three-point Boundary Value Analysis (BVA) technique is used to check:
- The value immediately below the boundary (-1).
- The boundary value itself.
- The value immediately above the boundary (+1).

## 1. Username

**Requirements:**
- Required field.
- Minimum length: 3 characters.
- Maximum length: 15 characters.

**Boundary Values:**

| Test | Input Length | Expected Result |
|---|---:|---|
| BVA-01 | 2 | Invalid |
| BVA-02 | 3 | Valid |
| BVA-03 | 4 | Valid |
| BVA-04 | 14 | Valid |
| BVA-05 | 15 | Valid |
| BVA-06 | 16 | Invalid |

## 2. Password

**Requirements:**
- Required field.
- Minimum length: 8 characters.
- Maximum length: 20 characters.

**Boundary Values:**

| Test | Input Length | Expected Result |
|---|---:|---|
| BVA-07 | 7 | Invalid |
| BVA-08 | 8 | Valid |
| BVA-09 | 9 | Valid |
| BVA-10 | 19 | Valid |
| BVA-11 | 20 | Valid |
| BVA-12 | 21 | Invalid |

## 3. Age

**Requirements:**
- Required field.
- Minimum value: 18.
- Maximum value: 100.

**Boundary Values:**

| Test | Input Value | Expected Result |
|---|---:|---|
| BVA-13 | 17 | Invalid |
| BVA-14 | 18 | Valid |
| BVA-15 | 19 | Valid |
| BVA-16 | 99 | Valid |
| BVA-17 | 100 | Valid |
| BVA-18 | 101 | Invalid |

**Note:** These values assume that age is entered as a whole number. The input format still requires clarification.

## 4. Email

Boundary Value Analysis is not currently applicable because the requirements do not specify minimum or maximum email length limits.

The email format validation rules are not defined in sufficient detail to identify specific boundary values.

Further clarification is required before defining boundary values.

## 5. Country

Boundary Value Analysis is not applicable based on the current requirements.

The Country field is required, and the user must select one country from the available list. No numerical input range or minimum/maximum value is specified.

The empty value and a selected country are already covered by Equivalence Partitioning.

## Notes

- The analysis is based on the explicitly stated hypothetical requirements.
- Three-point BVA is applied to fields with defined minimum and maximum values.
- Unspecified validation rules are not treated as confirmed requirements.
- Expected results may need to be updated after requirements clarification.
