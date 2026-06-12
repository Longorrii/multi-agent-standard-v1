# END-TO-END DELIVERY (PO -> BA -> PM -> QA)

## Stage 1: PO Scope
Input:
- Business objective, timeline target, constraints
Output:
- Signed intake + scope in/out + KPI
Owner A:
- PO-1

## Stage 2: PM Baseline Plan
Input:
- Signed intake
Output:
- Milestones, owners, dependencies, risk baseline
Owner A:
- PM-1

## Stage 3: BA Analysis Baseline
Input:
- Intake + plan baseline
Output:
- UC table + mindmap + business flow + URD/SRS draft
Owner A:
- BA-2/BA-4

## Stage 4: QA Logic + Quality Gate
Input:
- BA draft package
Output:
- Findings P0-P3 + gate pass/fail + residual risks
Owner A:
- QA-1/QA-2

## Stage 5: BA Integrate + PO Sign-off
Input:
- QA findings + PO decisions
Output:
- Final analysis package (versioned)
Owner A:
- BA-5, PO-2

## Stage 6: PM Progress Control (weekly)
Input:
- Plan baseline + actual status
Output:
- RAG report + blocker log + recovery actions
Owner A:
- PM-2
