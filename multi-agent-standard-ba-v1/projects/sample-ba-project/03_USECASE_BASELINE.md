# USE CASE TABLE

| UC ID | Name | Actor | Trigger | Pre-condition | Main Flow | Alternative/Exception | Post-condition | Rules | Related BR |
|---|---|---|---|---|---|---|---|---|---|
| UC-001 | Register account | Guest user | User opens registration page | User is not logged in | Enter required info; submit form; system validates; system creates account; system shows confirmation | Duplicate email: show error and stop account creation | Account is created or validation error is shown | RULE-001 | BR-001, BR-002 |
