# ROLE SELECTION MATRIX

Dung bang nay de biet "tinh huong nao goi role nao".

| Situation | Primary Role | Secondary Role | Output can nhan | Escalate when |
|----------|--------------|----------------|-----------------|---------------|
| Nhan yeu cau moi tu PO | PO-1 Scope Owner | BA-1 Intake Checker | Signed intake + scope in/out | Scope mo ho hoac thieu KPI |
| Tai lieu dau vao lon, roi rac | BA-1 Intake Checker | BA-2 Usecase Analyst | Missing list + assumptions + cleaned inputs | >20% thong tin chua xac nhan |
| Can bang use case baseline | BA-2 Usecase Analyst | PO-2 Acceptance Owner | UC table v1 | Use case xung dot rule |
| Can so do tong quan module/luong | BA-3 Business Flow Modeler | BA-2 Usecase Analyst | Mindmap + business flow | Luong chua trace duoc voi UC |
| Can viet URD/SRS tung chuc nang | BA-4 Spec Writer | BA-2 Usecase Analyst | Function specs + acceptance criteria | Rule nghiep vu chua du bang chung |
| Can lap ke hoach va milestone | PM-1 Planning Coordinator | PO-1 Scope Owner | Plan baseline + owners + deadlines | Dependency chua ro |
| Can ra soat logic/noi dung tai lieu | QA-1 Logic Checker | BA-5 Change Integrator | Findings P0-P3 + fix list | P0/P1 con mo |
| Can danh gia pass/fail truoc sign-off | QA-2 Quality Gate Reviewer | PO-2 Acceptance Owner | Gate result + residual risks | Gate fail hoac confidence < 0.7 |
| Tien do tre han hoac blocker tang | PM-2 Progress Controller | PO-1 Scope Owner | RAG status + recovery plan | Variance > 10% timeline |
| Can chot bo tai lieu cuoi | BA-5 Change Integrator | QA-2 Quality Gate Reviewer | Final package | Thieu traceability UC->URD/SRS->QA |
