# URD/SRS DRAFT

## URD-001 User Registration
- Business goal: Allow guest users to register account.
- Related BR: BR-001, BR-002
- Related UC: UC-001

## User Need
- As a guest user
- I want to create an account
- So that I can access the system

## SRS-001 Registration Form Submission
- Related BR: BR-001, BR-002
- Related UC: UC-001

## Functional Behavior
- System displays registration form.
- User enters required information.
- System validates required fields and email uniqueness.
- If valid, system creates account.
- If invalid, system shows clear error and does not create account.

## Data Fields
| Field | Type | Required | Rule | Source | Notes |
|---|---|---|---|---|---|
| Email | String | Yes | Must be unique | RULE-001 | Primary identifier assumption |
| Password | String | Yes | Password policy TBD | Intake | Needs rule |
| Full name | String | Yes |  | Intake |  |

## Error Handling
| Error Case | System Behavior | User Message |
|---|---|---|
| Duplicate email | Stop account creation | Email is already registered |
| Missing required field | Stop submission | Required field is missing |
