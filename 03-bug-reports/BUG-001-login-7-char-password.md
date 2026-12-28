# BUG-001. User is logged in with a 7-character password (minimum is 8)

> **Note:** This is a sample bug report written for practice. It is based on test case TC-001 for a hypothetical login page.

| Field | Value |
|---|---|
| **ID** | BUG-001 |
| **Environment** | Chrome 120, Windows 11 |
| **Severity** | Major |
| **Priority** | High |
| **Status** | New |

## Precondition

The user is registered.

## Steps to Reproduce

1. Open the login page.
2. Enter a valid email: `test.user@example.com`
3. Enter a password with 7 characters: `Test123`
4. Click "Login".

## Expected result

An error message is shown. The user is not logged in.

## Actual result

The user is logged in.

## Attachment

Screenshot of the logged-in page (add here).

## Notes

- Requirement: the password must have 8 to 16 characters.
- The password length validation does not work at the lower boundary.
- Severity would be **Critical** if a wrong password also allowed login (a security issue).
