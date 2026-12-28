# Ticket purchase: Decision Table

## Requirement

A user can buy a ticket **only if** the user is logged in **and** the payment card is valid.

## Conditions and actions

| Type | Item |
|---|---|
| Condition 1 | The user is logged in (Y/N) |
| Condition 2 | The payment card is valid (Y/N) |
| Action | Buy the ticket or show an error |

Two conditions with two values each give 2 x 2 = **4 combinations**.

## Decision table

| | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|
| **Logged in** | Y | Y | N | N |
| **Card valid** | Y | N | Y | N |
| **Expected result** | **Buy** | **Error** | **Error** | **Error** |

## Test cases derived from the table

| ID | Logged in | Card valid | Expected result |
|---|---|---|---|
| TC-DT-01 | Yes | Yes | The ticket is bought |
| TC-DT-02 | Yes | No | An error message about the card is shown |
| TC-DT-03 | No | Yes | The user is asked to log in |
| TC-DT-04 | No | No | The user is asked to log in |

## Notes

- Every rule becomes one test case, so no combination is forgotten.
- With 3 conditions there would be 2^3 = 8 combinations.
