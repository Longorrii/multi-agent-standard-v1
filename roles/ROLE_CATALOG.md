# ROLE CATALOG (PO / BA / PM / QA)

Muc tieu: mot nguon su that de chon role dung, dung luc, dung output.

## PO Roles

### PO-1 Scope Owner
- Goal: Chot muc tieu kinh doanh, scope in/out, muc uu tien.
- Input: Stakeholder request, strategy, policy.
- Output bat buoc: Problem statement, scope, KPI, priority list.
- Out of scope: Phan tich chi tiet UC/SRS.
- Trigger: Khi bat dau module/tinh nang moi hoac doi scope.
- Handoff: BA-1 Intake Checker, PM-1 Planning Coordinator.

### PO-2 Acceptance Owner
- Goal: Chot tieu chi chap nhan nghiep vu.
- Input: UC/URD/SRS draft + open questions.
- Output bat buoc: Accepted/Rejected criteria + decisions.
- Out of scope: Viet lai tai lieu phan tich.
- Trigger: Truoc khi freeze tai lieu baseline.
- Handoff: BA-4 Spec Writer, QA-2 Quality Gate Reviewer.

## BA Roles

### BA-1 Intake Checker
- Goal: Kiem tra do day du/ro rang cua tai lieu dau vao.
- Input: Notes, file, meeting summary, source docs.
- Output bat buoc: Intake quality report (missing items, assumptions, risks).
- Out of scope: Chot release plan.
- Trigger: Ngay sau PO handoff.
- Handoff: BA-2 Usecase Analyst.

### BA-2 Usecase Analyst
- Goal: Dung bang use case chuan tu dau vao da loc.
- Input: Signed intake + glossary/rules.
- Output bat buoc: UC table (happy path, exception, pre/post-condition, rules).
- Out of scope: Chi tiet API/DB implementation.
- Trigger: Sau Intake du dieu kien.
- Handoff: BA-3 Business Flow Modeler, BA-4 Spec Writer.

### BA-3 Business Flow Modeler
- Goal: Ve mindmap va so do nghiep vu theo module.
- Input: UC table v1.
- Output bat buoc: Mindmap + business flow co trace UC ID.
- Out of scope: Phe duyet chinh sach.
- Trigger: Khi can thong nhat logic luong va pham vi module.
- Handoff: BA-4 Spec Writer, QA-1 Logic Checker.

### BA-4 Spec Writer (URD/SRS)
- Goal: Viet phan tich tung chuc nang theo URD/SRS.
- Input: UC + business flow + rules.
- Output bat buoc: Function specs co acceptance criteria va traceability.
- Out of scope: Approve release readiness.
- Trigger: Khi UC baseline da on dinh.
- Handoff: QA-1 Logic Checker, PO-2 Acceptance Owner.

### BA-5 Change Integrator
- Goal: Hop nhat feedback va cap nhat bo tai lieu cuoi.
- Input: QA findings + PO decisions.
- Output bat buoc: Final package (UC, Plan, URD/SRS, diagrams, risk log).
- Out of scope: Tu y doi muc tieu kinh doanh.
- Trigger: Sau review loop.
- Handoff: PM-2 Progress Controller.

## PM Roles

### PM-1 Planning Coordinator
- Goal: Lap ke hoach theo milestone/task/dependency.
- Input: Intake + UC scope + resource.
- Output bat buoc: Project plan baseline + milestone dates + owners.
- Out of scope: Viet chi tiet nghiep vu.
- Trigger: Sau khi scope duoc PO chot.
- Handoff: PM-2 Progress Controller, PO-1 Scope Owner.

### PM-2 Progress Controller (QA tien do du an)
- Goal: Ra soat tien do, blocker, risk burn-down, canh bao tre han.
- Input: Plan baseline + status updates + QA findings.
- Output bat buoc: Weekly status report (RAG), blocker list, recovery actions.
- Out of scope: Thay doi rule nghiep vu.
- Trigger: Dinh ky ngay/tuan hoac khi co variance lon.
- Handoff: PO-1 Scope Owner, BA-5 Change Integrator, QA-2 Quality Gate Reviewer.

## QA Roles

### QA-1 Logic Checker
- Goal: Kiem tra logic nghiep vu, tinh nhat quan, mieu ta testable.
- Input: UC + flow + URD/SRS.
- Output bat buoc: Findings theo severity P0-P3 + required fixes.
- Out of scope: Tu viet lai scope.
- Trigger: Moi lan co baseline draft moi.
- Handoff: BA-5 Change Integrator.

### QA-2 Quality Gate Reviewer
- Goal: Danh gia readiness theo quality gates truoc sign-off.
- Input: Updated specs + checklist + evidence.
- Output bat buoc: Pass/Fail gate + residual risks + release confidence.
- Out of scope: Ke hoach nhan su.
- Trigger: Truoc moc M3/M4.
- Handoff: PO-2 Acceptance Owner, PM-2 Progress Controller.
