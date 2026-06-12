# 02 BA INTAKE CHECK - AGRIFARM PORTAL

Mode: WAIT_CONFIRM
Status: Draft v0.1
Owner A: BA-1 Intake Checker
Input: 01_PROJECT_INTAKE.md

## Intake Quality Summary
- Overall confidence: 0.78
- Intake completeness: Medium-High
- Scope clarity: High for module boundary, Medium for detailed business rules.
- Delivery risk: Amber because API integration, weak network behavior, audit log retention, and export-market rules need more detail.

## Facts Captured
| ID | Fact | Source |
|----|------|--------|
| F-001 | Giai doan 1 la web responsive, khong co native mobile app | User intake |
| F-002 | In scope gom ma so vung trong, ho dan, nhat ky canh tac, thuoc BVTV, mua vu, dashboard, phan quyen, bao cao, API | User intake |
| F-003 | Out of scope gom IoT, thanh toan, AI du doan sau benh, logistics, native mobile app | User intake |
| F-004 | Can luu log chinh sua du lieu de phuc vu thanh tra | User intake |
| F-005 | Du lieu can luu tru toi thieu 5 nam | User intake |
| F-006 | Ngan sach giai doan 1 duoi 500 trieu VND | User intake |

## Assumptions
| ID | Assumption | Confidence | Validation Plan | Owner |
|----|------------|------------|-----------------|-------|
| A-001 | Web responsive se uu tien mobile browser cho nong dan | 0.75 | Confirm voi PO va dai dien hop tac xa | PO |
| A-002 | He thong can role-based access control theo 5 nhom nguoi dung chinh | 0.8 | Review voi Admin va PO | BA |
| A-003 | API dong bo giai doan 1 chi can import/export batch hoac REST basic, chua yeu cau realtime | 0.55 | Lay API spec he thong cu | Tech Lead |
| A-004 | Ho so xuat khau can loc theo thi truong EU/My/Trung Quoc | 0.7 | Lay mau bao cao va rule thi truong | PO |
| A-005 | Mang yeu can co auto-save draft, chua bat buoc offline-first | 0.6 | Confirm muc offline voi PO | PO / Tech Lead |

## Missing Information
| ID | Missing Item | Impact | Priority |
|----|--------------|--------|----------|
| M-001 | Trang thai va lifecycle cua ma so vung trong | Anh huong UC/SRS cot loi | High |
| M-002 | Mau bao cao Excel/PDF bat buoc | Anh huong scope bao cao va UAT | High |
| M-003 | API/system cu can tich hop | Anh huong effort, plan, risk | High |
| M-004 | Danh muc va rule thuoc BVTV | Anh huong validation va canh bao | High |
| M-005 | Phan quyen chi tiet theo role va cap dia ban | Anh huong security va workflow | High |
| M-006 | Quy tac audit log: ai xem log, log truong nao, retention/backup | Anh huong compliance va storage | Medium |

## Initial Risk Assessment
| Risk ID | Severity | Description | Required Action |
|---------|----------|-------------|-----------------|
| R-001 | P1 | Neu khong chot lifecycle ma so vung trong, UC/SRS se mo va kho test | Confirm voi PO/So Nong nghiep |
| R-002 | P1 | API he thong cu chua ro co the lam lech MVP 3 thang | Can technical discovery |
| R-003 | P2 | User nong dan khong ranh cong nghe lam adoption thap | Can UX flow toi gian va pilot |
| R-004 | P2 | Rule thi truong xuat khau khac nhau co the lam dashboard/bao cao phuc tap | Tach configurable rules |

## BA Recommendation
- Cho phep tiep tuc tao UC baseline v0.1 voi cac assumption duoc danh dau.
- Khong freeze SRS/API cho den khi co thong tin M-001, M-002, M-003, M-004.
- Can 1 workshop 90 phut voi PO, So Nong nghiep, doanh nghiep xuat khau va dai dien hop tac xa de dong cac missing item High.
