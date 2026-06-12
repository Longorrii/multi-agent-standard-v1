# 01 PROJECT INTAKE - AGRIFARM PORTAL

Mode: WAIT_CONFIRM
Status: Draft v0.1
Owner A: PO-1 Scope Owner
Created date: 2026-05-25

## Project Information
- Project name: AgriFarm Portal - He thong quan ly vung trong va nhat ky canh tac
- Sponsor / PO: Truong phong chuyen doi so nong nghiep
- BA owner: Nguyen Van A
- Stakeholders:
  - So Nong nghiep
  - Doanh nghiep thu mua/xuat khau
  - Dai dien hop tac xa
  - Nong dan / ho san xuat
  - Can bo quan ly nong nghiep cap tinh/huyen
  - Admin he thong
- Analysis target completion: 1 thang
- MVP / UAT target: sau 3 thang
- Go-live target: truoc mua vu Quy IV/2026

## Business Goal
- Problem statement:
  - Quy trinh quan ly vung trong va nhat ky canh tac hien dang phu thuoc vao giay to, Excel, Zalo va du lieu phan tan.
  - Nong dan ghi chep khong dong nhat, kho kiem tra lich su su dung thuoc BVTV va tinh trang ma so vung trong theo tung thi truong.
  - Doanh nghiep mat nhieu thoi gian tong hop ho so khi xuat khau.
- Target users:
  - Nong dan / ho san xuat
  - Hop tac xa
  - Doanh nghiep thu mua / xuat khau
  - Can bo quan ly nong nghiep cap tinh/huyen
  - Admin he thong
- Success metrics (KPI):
  - 90% vung trong duoc quan ly tren he thong sau 6 thang.
  - Giam 70% thoi gian lam bao cao tong hop.
  - It nhat 1,000 nhat ky canh tac duoc tao moi thang.
  - Ty le nguoi dung hoat dong hang tuan >= 60%.
  - Thoi gian phan hoi he thong < 3 giay.

## Scope
### In scope
- Quan ly ma so vung trong.
- Quan ly thong tin ho dan.
- Nhat ky canh tac.
- Quan ly su dung thuoc bao ve thuc vat.
- Quan ly mua vu.
- Dashboard thong ke.
- Phan quyen nguoi dung.
- Xuat bao cao Excel/PDF.
- API dong bo du lieu voi he thong khac.
- Web responsive cho giai doan 1.

### Out of scope
- Tich hop IoT/cam bien ngoai thuc dia.
- Thanh toan online.
- AI du doan sau benh.
- Quan ly kho van/logistics.
- Mobile app native.

## Constraints
- Budget/time/resource:
  - Ngan sach giai doan 1 gioi han duoi 500 trieu VND.
  - Hoan thanh phan tich nghiep vu trong 1 thang.
  - MVP/UAT sau 3 thang.
  - Go-live truoc mua vu Quy IV/2026.
- Dependencies:
  - Can thong tin API va cau truc du lieu cua co so du lieu cu.
  - Can danh muc quy dinh/yeu cau ho so theo thi truong EU, My, Trung Quoc.
  - Can danh muc thuoc BVTV, don vi tinh, cay trong, mua vu, dia ban hanh chinh.
- Approval gates:
  - M1: Intake approved.
  - M2: Use case baseline approved.
  - M3: URD/SRS draft approved.
  - M4: QA logic review approved.
  - M5: Final analysis package signed off.

## Risks (initial)
| Risk ID | Risk | Impact | Mitigation |
|---------|------|--------|------------|
| R-001 | Nguoi dung khong ranh cong nghe | Adoption thap, du lieu khong day du | UI don gian, flow ngan, huong dan tai cho, mobile responsive |
| R-002 | Mang yeu tai khu vuc san xuat | Ghi nhat ky cham hoac that bai | Thiet ke form nhe, auto-save/queue draft neu kha thi |
| R-003 | Du lieu cu phan tan va khong dong nhat | Import/dong bo cham, sai lech bao cao | Chuan hoa data mapping va data cleansing plan |
| R-004 | Quy dinh xuat khau theo thi truong thay doi | Ho so khong dap ung thanh tra/doi tac | Luu version rule va co cau hinh theo thi truong |
| R-005 | Bat buoc luu log chinh sua toi thieu 5 nam | Tang chi phi luu tru va yeu cau audit | Thiet ke audit log ngay tu dau, co retention policy |

## Open Questions
| ID | Question | Owner | Needed by |
|----|----------|-------|-----------|
| OQ-001 | He thong cu can dong bo la he thong nao, co API spec hay database schema khong? | PO / Tech Lead | Truoc SRS API |
| OQ-002 | Ma so vung trong can theo doi nhung trang thai nao theo tung thi truong? | PO / So Nong nghiep | Truoc UC baseline |
| OQ-003 | Danh muc thuoc BVTV va quy tac canh bao can lay tu nguon nao? | PO / Domain Expert | Truoc URD/SRS |
| OQ-004 | Can ho tro offline hoan toan hay chi toi uu cho mang yeu? | PO / Tech Lead | Truoc MVP planning |
| OQ-005 | Cac mau bao cao Excel/PDF bat buoc gom nhung mau nao? | PO / Doanh nghiep XK | Truoc SRS bao cao |
