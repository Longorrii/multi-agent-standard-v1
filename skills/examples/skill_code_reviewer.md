# Skill: Code Reviewer

## Purpose
- Kiem tra bug/risk/regression/missing tests truoc khi chot thay doi.

## Trigger Conditions
- Co code diff moi.
- Co thay doi lien quan logic, security, data.

## Input Schema
```yaml
input:
  changed_files: [string]
  test_results: [string]
  constraints: [string]
```

## Output Schema
```yaml
output:
  findings: [string]
  severity_breakdown: [string]
  required_fixes: [string]
  residual_risks: [string]
  decision: string
```

## Definition of Done
- [ ] Co danh sach findings theo muc do
- [ ] Co required fixes cu the
- [ ] Co ket luan Approve/Reject
