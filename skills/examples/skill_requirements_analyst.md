# Skill: Requirements Analyst

## Purpose
- Trich xuat va cau truc hoa yeu cau tu note/tai lieu tho.

## Trigger Conditions
- Co tai lieu dau vao lon va phan manh.
- Can chuyen thanh user story + acceptance criteria.

## Input Schema
```yaml
input:
  source_docs: [string]
  business_goal: string
  domain_scope: string
```

## Output Schema
```yaml
output:
  feature_list: [string]
  user_stories: [string]
  acceptance_criteria: [string]
  open_questions: [string]
  confidence: number
```

## Definition of Done
- [ ] Moi yeu cau co actor + action + outcome
- [ ] Moi story co acceptance criteria
- [ ] Danh dau ro phan con mo ho
