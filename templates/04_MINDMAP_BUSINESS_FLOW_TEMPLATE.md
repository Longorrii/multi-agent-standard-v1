# 04 MINDMAP + BUSINESS FLOW TEMPLATE

## Mindmap skeleton (text)
- Project Goal
  - Module A
    - UC-001
    - UC-002
  - Module B
    - UC-003

## Business flow skeleton (swimlane text)
- Lane PO: Define goal -> Approve scope
- Lane BA: Analyze requirement -> Draft use case -> Draft URD/SRS
- Lane QA: Validate logic -> Raise findings
- Lane PO: Confirm fix -> Sign off

## Mermaid example (flowchart)
```mermaid
flowchart LR
  PO[PO Define goal] --> BA1[BA Analyze requirement]
  BA1 --> BA2[BA Create use case]
  BA2 --> BA3[BA Draft URD SRS]
  BA3 --> QA[QA Logic review]
  QA -->|Issues| BA4[BA Fix and update]
  QA -->|Pass| PO2[PO Sign off]
  BA4 --> QA
```
