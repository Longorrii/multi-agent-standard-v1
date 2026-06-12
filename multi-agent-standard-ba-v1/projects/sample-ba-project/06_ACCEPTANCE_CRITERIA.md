# ACCEPTANCE CRITERIA

| AC ID | Related SRS | Type | Given | When | Then | Priority | Notes |
|---|---|---|---|---|---|---|---|
| AC-001 | SRS-001 | Happy path | A guest user enters valid required information with a unique email | The user submits the registration form | The system creates the account and shows confirmation | Must |  |
| AC-002 | SRS-001 | Negative | A guest user enters an email that already exists | The user submits the registration form | The system does not create a new account and shows duplicate email error | Must |  |
| AC-003 | SRS-001 | Negative | A required field is empty | The user submits the registration form | The system blocks submission and shows required field error | Must |  |
