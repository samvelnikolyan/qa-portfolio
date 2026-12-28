# Login page: Test cases (password length)

**Requirement:** The password must have 8 to 16 characters.
**Technique:** Boundary Value Analysis (see `01-test-design`).
**Test data is fake.** Status is filled in after the test is executed on a real application.

## Summary

| ID | Title | Password length | Expected result | Status |
|---|---|---|---|---|
| TC-001 | Login with a 7-character password | 7 | Error message, not logged in | Not executed |
| TC-002 | Login with an 8-character password | 8 | Logged in | Not executed |
| TC-003 | Login with a 9-character password | 9 | Logged in | Not executed |
| TC-004 | Login with a 15-character password | 15 | Logged in | Not executed |
| TC-005 | Login with a 16-character password | 16 | Logged in | Not executed |
| TC-006 | Login with a 17-character password | 17 | Error message, not logged in | Not executed |

## Details

### TC-001. Login with a 7-character password

**Precondition:** The user is registered.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a password with 7 characters.
4. Click "Login".

**Test data:** Email: `test.user@example.com`, Password: `Test123`
**Expected result:** An error message is shown. The user is not logged in.

---

### TC-002. Login with an 8-character password

**Precondition:** The user is registered with an 8-character password.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a password with 8 characters.
4. Click "Login".

**Test data:** Email: `test.user@example.com`, Password: `Test1234`
**Expected result:** The user is logged in and sees the main page.

---

### TC-003. Login with a 9-character password

**Precondition:** The user is registered with a 9-character password.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a password with 9 characters.
4. Click "Login".

**Test data:** Email: `test.user@example.com`, Password: `Test12345`
**Expected result:** The user is logged in and sees the main page.

---

### TC-004. Login with a 15-character password

**Precondition:** The user is registered with a 15-character password.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a password with 15 characters.
4. Click "Login".

**Test data:** Email: `test.user@example.com`, Password: `Test12345678901`
**Expected result:** The user is logged in and sees the main page.

---

### TC-005. Login with a 16-character password

**Precondition:** The user is registered with a 16-character password.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a password with 16 characters.
4. Click "Login".

**Test data:** Email: `test.user@example.com`, Password: `Test123456789012`
**Expected result:** The user is logged in and sees the main page.

---

### TC-006. Login with a 17-character password

**Precondition:** The user is registered.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a password with 17 characters.
4. Click "Login".

**Test data:** Email: `test.user@example.com`, Password: `Test1234567890123`
**Expected result:** An error message is shown. The user is not logged in.
