# 07 QA LOGIC REVIEW - AGRIFARM PORTAL

Mode: WAIT_CONFIRM
Status: Draft v0.1
Owner A: QA-1 Logic Checker / QA-2 Quality Gate Reviewer
Review Scope: 01_PROJECT_INTAKE.md, 02_BA_INTAKE_CHECK.md, 03_PROJECT_PLAN_BASELINE.md, 04_USECASE_BASELINE.md, 05_URD_SRS_DRAFT.md, 06_TRACEABILITY_MATRIX.md

## Findings
| Finding ID | Severity | Finding | Required Fix |
|------------|----------|---------|--------------|
| QA-001 | P1 | Lifecycle trang thai ma so vung trong chua duoc confirm, nhung UC-002 va F-001 phu thuoc truc tiep vao lifecycle nay. | PO/So Nong nghiep can chot danh sach trang thai va rule chuyen trang thai. |
| QA-002 | P1 | Rule thuoc BVTV, lieu luong va thoi gian cach ly chua co nguon/danh muc xac thuc. | Can domain source va danh muc thuoc/rule truoc khi freeze SRS F-002. |
| QA-003 | P2 | UC ho dan va mua vu la core dependency nhung chua co SRS chi tiet. | Bo sung F-005 cho ho dan/mua vu hoac tach thanh package rieng. |
| QA-004 | P2 | Bao cao Excel/PDF chua co mau bat buoc, nen acceptance criteria chua du testable. | Lay danh sach mau bao cao MVP va field bat buoc. |
| QA-005 | P2 | Phan quyen moi o muc role tong quan, chua co ma tran role-action-data-scope. | Tao permission matrix cho Admin/Can bo/Doanh nghiep/HTX/Nong dan. |
| QA-006 | P1 | API dong bo voi he thong cu chua co spec, auth pattern, source of truth, conflict handling. | Chay technical discovery va cap nhat Sequence/API standard. |

## Missing Tests / Missing Evidence
- Chua co test case chi tiet cho weak network behavior.
- Chua co evidence ve quy dinh luu tru audit log toi thieu 5 nam.
- Chua co mau bao cao hoac quy chuan xuat khau theo EU/My/Trung Quoc.
- Chua co API spec he thong cu.

## Quality Gate Result
| Gate | Result | Rationale |
|------|--------|-----------|
| Gate 1 - Scope Fit | Pass with risk | Scope in/out ro, nhung MVP priority can confirm. |
| Gate 2 - Evidence | Fail | Cac rule cot loi ve thuoc BVTV, ma so vung trong, API chua co bang chung. |
| Gate 3 - Completeness | Fail | SRS chua phu day du ho dan/mua vu/API sequence/report template. |
| Gate 4 - Risk | Pass | Risk da duoc neu va co mitigation ban dau. |
| Gate 5 - Handoff Readiness | Amber | Co the handoff cho workshop/domain discovery, chua nen handoff build. |

## Decision
- Reject for final sign-off.
- Approve for next iteration and stakeholder workshop.

## Required Fixes Before M2/M3 Freeze
1. Confirm lifecycle ma so vung trong.
2. Confirm danh muc/rule thuoc BVTV.
3. Confirm report templates for MVP.
4. Confirm permission matrix.
5. Obtain API spec or integration constraints for old database.
6. Add SRS detail for ho dan and mua vu.

## Residual Risks
- MVP 3 thang co nguy co bi anh huong neu API he thong cu khong san sang.
- Ngan sach duoi 500 trieu VND co the khong du neu yeu cau offline-first day du va bao cao phuc tap.
- Adoption cua nong dan phu thuoc manh vao UX, huong dan su dung va ho tro pilot.

## Next Handoff
- To: PO-1, BA-5, Tech Lead
- Task: Chay workshop confirm business rules va technical discovery API.
- Deadline: Week 1.
