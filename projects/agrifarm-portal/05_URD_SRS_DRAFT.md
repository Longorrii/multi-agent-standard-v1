# 05 URD/SRS DRAFT - AGRIFARM PORTAL

Mode: WAIT_CONFIRM
Status: Draft v0.1
Owner A: BA-4 Spec Writer
Source: 04_USECASE_BASELINE.md

## Function F-001: Quan ly ma so vung trong

### Source Use Case
- UC-001, UC-002

### URD Section
- User objective: Quan ly ho so va trang thai ma so vung trong theo tung thi truong xuat khau.
- User role: Can bo HTX, can bo quan ly, doanh nghiep, admin.
- User pain point: Du lieu ma so vung trong dang nam trong Excel/giay to, kho biet trang thai moi nhat va lich su thay doi.
- Expected outcome: Moi vung trong co ho so tap trung, trang thai ro rang, trace duoc theo thi truong va lich su cap nhat.

### SRS Section
- Functional description:
  - He thong cho phep tao, cap nhat, tim kiem, xem chi tiet va quan ly trang thai ma so vung trong.
  - Moi thay doi quan trong phai ghi audit log.
- Inputs:
  - Ma so vung trong, ten vung, dia ban, dien tich, cay trong, ho/HTX lien quan, thi truong ap dung, trang thai, file dinh kem.
- Processing rules:
  - Ma so vung trong khong duoc trung.
  - Trang thai chi duoc chuyen theo lifecycle duoc PO xac nhan.
  - Du lieu hien thi theo pham vi quyen cua user.
- Outputs:
  - Danh sach vung trong, chi tiet vung trong, trang thai, lich su cap nhat.
- Validations:
  - Bat buoc ma so, ten vung, dia ban, dien tich, cay trong.
  - Dien tich phai la so duong.
  - Trang thai hop le theo danh muc.
- Error handling:
  - Bao loi khi trung ma, thieu truong bat buoc, khong co quyen, chuyen trang thai sai.
- Audit/logging:
  - Log tao/sua/xoa/chuyen trang thai, gia tri cu/moi, user, timestamp.
- Permissions:
  - Admin: full access.
  - Can bo quan ly: xem/cap nhat trong pham vi dia ban.
  - HTX: tao/cap nhat vung phu trach.
  - Doanh nghiep: xem vung lien quan.

### Acceptance Criteria
1. Given user co quyen tao vung trong, when nhap du thong tin bat buoc va ma khong trung, then he thong tao ho so vung trong o trang thai hop le.
2. Given ma so vung trong da ton tai, when user tao vung trong voi cung ma, then he thong tu choi va hien thong bao trung ma.
3. Given user chuyen trang thai, when trang thai moi khong hop le theo lifecycle, then he thong tu choi va ghi nhan loi.

### Traceability
- Linked UC ID: UC-001, UC-002
- Linked business rule IDs: BR-001, BR-002, BR-003
- Linked test scenario IDs: TC-001, TC-002, TC-003

## Function F-002: Nhat ky canh tac va thuoc BVTV

### Source Use Case
- UC-005, UC-006

### URD Section
- User objective: Ghi nhan hoat dong canh tac va lich su su dung thuoc BVTV de phuc vu truy xuat nguon goc.
- User role: Nong dan, HTX, doanh nghiep, can bo quan ly.
- User pain point: Ghi chep thu cong khong dong nhat, kho kiem tra lich su su dung thuoc va thoi gian cach ly.
- Expected outcome: Nhat ky duoc ghi tap trung, de tim kiem, co canh bao rule co ban va co audit log khi sua.

### SRS Section
- Functional description:
  - User tao/sua/xem nhat ky canh tac theo vung trong va mua vu.
  - User ghi nhan su dung thuoc BVTV voi danh muc thuoc, lieu luong, don vi, ngay su dung va thoi gian cach ly.
- Inputs:
  - Mua vu, vung trong, ngay hoat dong, loai hoat dong, noi dung, vat tu/thuoc, lieu luong, don vi, dien tich, anh dinh kem.
- Processing rules:
  - Nhat ky phai thuoc mua vu active.
  - Ngay nhat ky khong duoc ngoai khoang mua vu, tru khi user co quyen dac biet.
  - Thuoc BVTV phai thuoc danh muc duoc phe duyet.
  - He thong canh bao khi lieu luong/thoi gian cach ly khong hop le theo rule duoc cau hinh.
- Outputs:
  - Danh sach nhat ky, chi tiet nhat ky, lich su thuoc BVTV, canh bao.
- Validations:
  - Bat buoc ngay, loai hoat dong, vung trong/mua vu.
  - Lieu luong phai la so duong neu co thuoc BVTV.
- Error handling:
  - Bao loi khi khong co quyen, mat ket noi, thieu truong, danh muc thuoc khong hop le.
- Audit/logging:
  - Log tao/sua/xoa nhat ky va thay doi thong tin thuoc BVTV.
- Permissions:
  - Nong dan: tao/sua nhat ky cua ho minh theo rule.
  - HTX: xem va ho tro cap nhat nhat ky trong HTX.
  - Doanh nghiep/can bo quan ly: xem theo pham vi.

### Acceptance Criteria
1. Given nong dan co mua vu active, when tao nhat ky voi ngay hop le va day du thong tin, then he thong luu nhat ky thanh cong.
2. Given user ghi thuoc BVTV khong nam trong danh muc, when bam luu, then he thong tu choi hoac yeu cau chon thuoc hop le.
3. Given mang yeu lam luu that bai, when user dang nhap tren web responsive, then he thong phai bao trang thai that bai ro rang va khong lam mat noi dung dang nhap neu co kha nang ky thuat.

### Traceability
- Linked UC ID: UC-005, UC-006
- Linked business rule IDs: BR-006, BR-007, BR-008
- Linked test scenario IDs: TC-004, TC-005, TC-006

## Function F-003: Bao cao, dashboard va truy xuat

### Source Use Case
- UC-007, UC-008

### URD Section
- User objective: Tong hop nhanh so lieu vung trong, nhat ky, trang thai ma so va xuat ho so phuc vu quan ly/xuat khau.
- User role: Doanh nghiep, can bo quan ly, PO, HTX.
- User pain point: Bao cao hien mat nhieu thoi gian do du lieu nam o nhieu file va kenh lien lac.
- Expected outcome: User loc du lieu theo pham vi, xem dashboard va xuat Excel/PDF theo mau duoc duyet.

### SRS Section
- Functional description:
  - He thong cung cap dashboard KPI va chuc nang xuat bao cao Excel/PDF.
- Inputs:
  - Ky bao cao, dia ban, vung trong, mua vu, thi truong, mau bao cao, dinh dang file.
- Processing rules:
  - Du lieu bao cao phai loc theo quyen user.
  - Mau bao cao bat buoc can duoc PO xac nhan truoc khi freeze SRS.
  - Dashboard chi tinh tren du lieu user duoc phep xem.
- Outputs:
  - Dashboard KPI, file Excel, file PDF, lich su xuat bao cao.
- Validations:
  - Bat buoc chon mau bao cao va ky du lieu.
- Error handling:
  - Bao loi khi du lieu qua lon, mau chua cau hinh, export that bai.
- Audit/logging:
  - Log nguoi xuat, thoi gian, bo loc va mau bao cao.
- Permissions:
  - Theo role va pham vi du lieu.

### Acceptance Criteria
1. Given user co quyen xem bao cao, when chon mau bao cao va filter hop le, then he thong tao file Excel/PDF.
2. Given user khong co quyen voi dia ban/vung trong, when xuat bao cao, then du lieu ngoai pham vi khong xuat hien.
3. Given dashboard khong co du lieu theo filter, when user xem dashboard, then he thong hien empty state ro rang.

### Traceability
- Linked UC ID: UC-007, UC-008
- Linked business rule IDs: BR-009, BR-010
- Linked test scenario IDs: TC-007, TC-008, TC-009

## Function F-004: Phan quyen, audit log va API dong bo

### Source Use Case
- UC-009, UC-010, UC-011

### URD Section
- User objective: Quan tri user, bao ve du lieu theo pham vi, luu vet chinh sua va dong bo voi he thong cu.
- User role: Admin, can bo quan ly, he thong ngoai.
- User pain point: Du lieu phan tan, kho truy vet ai da sua gi, va can tich hop voi co so du lieu cu.
- Expected outcome: User co quyen phu hop, audit log du phuc vu thanh tra, API dong bo co log loi.

### SRS Section
- Functional description:
  - Admin quan ly user/role/scope du lieu.
  - He thong ghi audit log cho thao tac quan trong.
  - He thong cung cap API dong bo theo spec duoc confirm.
- Inputs:
  - User, role, scope, endpoint, token, payload, object changed.
- Processing rules:
  - Moi user phai co it nhat mot role.
  - Thao tac quyen cao phai ghi log.
  - Audit log luu toi thieu 5 nam.
  - API phai validate authentication, payload va mapping.
- Outputs:
  - User/role configuration, audit timeline, API sync result.
- Validations:
  - Role hop le, scope du lieu hop le, token hop le, payload dung schema.
- Error handling:
  - Auth fail, mapping fail, duplicate data, permission denied.
- Audit/logging:
  - Bat buoc log user management, data changes, export report, API sync.
- Permissions:
  - Admin full; role khac theo RACI/scope du lieu duoc cau hinh.

### Acceptance Criteria
1. Given admin tao user moi, when gan role va scope hop le, then user dang nhap va chi xem du lieu trong scope.
2. Given mot ban ghi bi sua, when admin/can bo thanh tra xem audit, then thay duoc user, thoi gian, hanh dong va gia tri cu/moi.
3. Given API request sai token, when goi endpoint dong bo, then he thong tra loi unauthorized va ghi log loi.

### Traceability
- Linked UC ID: UC-009, UC-010, UC-011
- Linked business rule IDs: BR-011, BR-012, BR-013, BR-014, BR-015
- Linked test scenario IDs: TC-010, TC-011, TC-012
