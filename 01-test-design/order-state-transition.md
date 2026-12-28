# Online order: State Transition Testing

## States

**New -> Paid -> Shipped -> Delivered**

## Valid transitions

| Current state | Event | Next state |
|---|---|---|
| New | The user pays | Paid |
| Paid | The seller ships the order | Shipped |
| Shipped | The courier delivers the order | Delivered |

## Invalid transitions (must not be possible)

| From | To | Reason |
|---|---|---|
| New | Delivered | The Paid and Shipped steps are skipped |
| New | Shipped | The order is not paid |
| Delivered | New | A delivered order cannot go back. Delivered is a final state |

## Test cases

| ID | Description | Expected result |
|---|---|---|
| TC-ST-01 | Pay for a new order | The state changes to Paid |
| TC-ST-02 | Ship a paid order | The state changes to Shipped |
| TC-ST-03 | Deliver a shipped order | The state changes to Delivered |
| TC-ST-04 | Try to ship an unpaid order | The action is rejected, the state stays New |
| TC-ST-05 | Try to change a delivered order to New | The action is rejected, the state stays Delivered |

## Second example: account lock

Rule: after 3 wrong passwords in a row, the account is locked.

| Current state | Event | Next state |
|---|---|---|
| Start | Wrong password | Attempt 1 failed |
| Attempt 1 failed | Wrong password | Attempt 2 failed |
| Attempt 2 failed | Wrong password | Locked |
| Any state except Locked | Correct password | Logged in |
| Locked | Correct password | Locked (login is not allowed) |
