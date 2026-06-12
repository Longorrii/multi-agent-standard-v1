# 03 PROJECT PLAN BASELINE - AGRIFARM PORTAL

Mode: WAIT_CONFIRM
Status: Draft v0.1
Owner A: PM-1 Planning Coordinator

## Milestones
| Milestone | Target | Output | Owner | Gate |
|-----------|--------|--------|-------|------|
| M1 | Week 1 | Signed intake + scope baseline | PO-1 / BA-1 | Scope Fit |
| M2 | Week 2 | UC baseline + open questions resolved for core modules | BA-2 | Evidence + Completeness |
| M3 | Week 4 | URD/SRS draft package | BA-4 | Traceability |
| M4 | Week 4 | QA logic review approved | QA-1 / QA-2 | Quality Gates |
| M5 | Month 3 | MVP/UAT ready | PM / Dev / QA | UAT readiness |
| M6 | Before Q4/2026 season | Go-live | PO / PM | Sign-off |

## Analysis Phase Plan
| Workstream | Task ID | Task name | Owner (PO/BA/Dev/QA) | Input | Output | Dependency | Start | End | Duration (days) | Status | Risk |
|-----------|---------|-----------|-----------------------|-------|--------|------------|-------|-----|------------------|--------|------|
| Discovery | T01 | Project intake sign-off | PO + BA | User intake | Signed intake | None | W1-D1 | W1-D2 | 2 | Draft | Missing API/rule details |
| Discovery | T02 | Domain workshop | PO + BA | Open questions | Confirmed rules, reports, statuses | T01 | W1-D2 | W1-D4 | 3 | Planned | Stakeholder availability |
| Analysis | T03 | Use case baseline | BA | Intake + workshop notes | UC table v1 | T01 | W1-D3 | W2-D2 | 5 | Draft started | Missing lifecycle details |
| Analysis | T04 | Business flow + mindmap | BA | UC table v1 | Flow baseline | T03 | W2-D2 | W2-D5 | 4 | Planned | Cross-role flow conflict |
| Analysis | T05 | URD/SRS core modules | BA | UC + flow + rules | Function specs v0.1 | T03/T04 | W3-D1 | W4-D1 | 6 | Planned | Rule gaps |
| Integration | T06 | API discovery | Tech Lead + BA | System old API/schema | API assumptions + integration scope | T01 | W2-D1 | W3-D2 | 7 | Planned | API unavailable |
| Validation | T07 | Logic review and fixes | QA + BA | UC/URD/SRS draft | Findings + fixes | T05 | W4-D1 | W4-D4 | 4 | Planned | P1 findings |
| Sign-off | T08 | Analysis package sign-off | PO + BA + QA | Final package | Signed analysis baseline | T07 | W4-D5 | W4-D5 | 1 | Planned | Unresolved P1 |

## MVP Workstream Outline
| Workstream | Priority | Scope |
|------------|----------|-------|
| Core master data | Must | Ho dan, vung trong, mua vu, cay trong, dia ban |
| Farming log | Must | Tao/sua/xem nhat ky canh tac, su dung thuoc BVTV, audit log |
| Permission | Must | Role-based access control theo nhom user |
| Reports | Must | Excel/PDF cho bao cao tong hop va truy xuat |
| Dashboard | Should | KPI vung trong, nhat ky, trang thai ma so, canh bao |
| Integration API | Should/Must pending discovery | Dong bo voi co so du lieu cu |
| Weak network support | Should | Form nhe, auto-save draft neu kha thi |

## RAG Status
- Overall RAG: Amber
- Reason: Scope ro o muc module, nhung API, report templates, market rules va weak-network requirement can confirm som.

## Recovery Actions
1. To chuc domain workshop trong Week 1.
2. Tach API discovery thanh workstream rieng, khong de chen ngang SRS core.
3. Chot MVP Must/Should/Could de bao ve ngan sach duoi 500 trieu VND.
