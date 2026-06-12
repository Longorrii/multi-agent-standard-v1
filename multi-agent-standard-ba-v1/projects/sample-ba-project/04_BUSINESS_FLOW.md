# BUSINESS FLOW

## Flow Summary
- Module: User registration
- Related UC: UC-001
- Goal: User creates account successfully if information is valid.

## Steps
| Step | Actor/System | Action | Decision/Rule | Output | Related UC |
|---|---|---|---|---|---|
| 1 | User | Opens registration page |  | Registration form displayed | UC-001 |
| 2 | User | Enters information and submits | Required fields must be filled | Request sent | UC-001 |
| 3 | System | Validates input | RULE-001 | Valid or error | UC-001 |
| 4 | System | Creates account | Email unique | Account created | UC-001 |
| 5 | System | Shows confirmation | Pending OQ-001 | Confirmation shown | UC-001 |

```mermaid
flowchart TD
    A["Open registration"] --> B["Enter information"]
    B --> C["Submit"]
    C --> D{"Valid data and unique email?"}
    D -->|Yes| E["Create account"]
    D -->|No| F["Show validation error"]
    E --> G["Show confirmation"]
```
