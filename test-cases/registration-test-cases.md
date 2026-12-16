# Registration Test Cases

## TC-01. Successful Registration with Valid Data

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because all five fields contain valid data.

---

## TC-02. Registration with Empty Username

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | Empty |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Leave the Username field empty.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Username field is empty.

## TC-03. Registration with Username Below Minimum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Al` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a username that contains 2 characters in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Username contains fewer than 3 characters.

## TC-04. Registration with Username at Minimum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Ann` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a username that contains 3 characters in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because the Username meets the minimum length requirement and all other fields contain valid data.

## TC-05. Registration with Username at Maximum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `AlexanderJoseph` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a username that contains 15 characters in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because the Username meets the maximum length requirement and all other fields contain valid data.

## TC-06. Registration with Username Above Maximum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `AlexanderMichael` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a username that contains 16 characters in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Username exceeds the maximum length of 15 characters.

## TC-07. Registration with Empty Email

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | Empty |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Leave the Email field empty.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Email field is empty.

## TC-08. Registration with Empty Password

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | Empty |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Leave the Password field empty.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Password field is empty.

## TC-09. Registration with Password Below Minimum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `Amber-7` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a password that contains 7 characters in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Password contains fewer than 8 characters.

## TC-10. Registration with Password at Minimum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `Amber-7!` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a password that contains 8 characters in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because the Password meets the minimum length requirement and all other fields contain valid data.

## TC-11. Registration with Password at Maximum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `Amber-Fox.Quiet-Sky7` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a password that contains 20 characters in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because the Password meets the maximum length requirement and all other fields contain valid data.

## TC-12. Registration with Password Above Maximum Length

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `Amber-Fox.Quiet-Moon7` |
| Age | `25` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a password that contains 21 characters in the Password field.
4. Enter a valid age in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Password exceeds the maximum length of 20 characters.

## TC-13. Registration with Empty Age

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | Empty |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Leave the Age field empty.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Age field is empty.

## TC-14. Registration with Age Below Minimum Value

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `17` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter an age of 17 in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Age is below the minimum allowed value of 18.

## TC-15. Registration with Age at Minimum Value

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `18` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter an age of 18 in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because the Age meets the minimum value requirement and all other fields contain valid data.

## TC-16. Registration with Age at Maximum Value

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `100` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter an age of 100 in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is successful because the Age meets the maximum value requirement and all other fields contain valid data.

## TC-17. Registration with Age Above Maximum Value

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `101` |
| Country | `France` |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter an age of 101 in the Age field.
5. Select a country from the Country drop-down list.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Age exceeds the maximum allowed value of 100.

## TC-18. Registration with Empty Country

**Preconditions:**
- The user registration form is available.
- All required fields are empty.

**Test Data:**

| Field | Value |
|---|---|
| Username | `Anna` |
| Email | `anna@example.com` |
| Password | `BlueSky-2026!` |
| Age | `25` |
| Country | Empty |

**Steps:**
1. Enter a valid username in the Username field.
2. Enter a valid email address in the Email field.
3. Enter a valid password in the Password field.
4. Enter a valid age in the Age field.
5. Leave the Country field without a selection.
6. Click the Register button.

**Expected Result:**

Registration is not successful because the Country field is empty.
