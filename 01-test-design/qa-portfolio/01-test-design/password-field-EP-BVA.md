# Password field: Equivalence Partitioning and Boundary Value Analysis

## Requirement

The password field accepts **8 to 16 characters**.

## Equivalence Partitioning (EP)

| Group | Length | Type | Representative value |
|---|---|---|---|
| 1 | 0-7 characters | Invalid (too short) | 4 characters |
| 2 | 8-16 characters | Valid | 12 characters |
| 3 | 17+ characters | Invalid (too long) | 20 characters |

Each value belongs to exactly one group. One value from each group is enough to represent the group.

## Boundary Value Analysis (BVA)

Bugs often appear at the edges of a range, so we test each edge, one value below it, and one value above it.

| Length | Expected result |
|---|---|
| 7 | Invalid. Error message is shown |
| 8 | Valid. Accepted |
| 9 | Valid. Accepted |
| 15 | Valid. Accepted |
| 16 | Valid. Accepted |
| 17 | Invalid. Error message is shown |

## Test data (fake)

| Length | Password |
|---|---|
| 7 | `Test123` |
| 8 | `Test1234` |
| 9 | `Test12345` |
| 15 | `Test12345678901` |
| 16 | `Test123456789012` |
| 17 | `Test1234567890123` |

## Notes

- EP reduces the number of tests: one value represents the whole group.
- BVA adds the values where defects are most likely.
- Together they give good coverage with few test cases.
