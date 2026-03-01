### 3. ไฟล์ `task.md`

```markdown
# Project Tasks & Phases (Checklist)

การพัฒนาจะถูกแบ่งออกเป็นเฟส เพื่อให้สามารถตรวจทาน (Code Review) และทดสอบได้ง่าย

## Phase 1: Database & Login (Setup & Authentication)
- [x] สร้างไฟล์ `docker-compose.yml` สำหรับ PHP (Apache) และ MySQL
- [x] นำเข้าโค้ด SQL จาก `architecture.md` เพื่อสร้างตาราง
- [x] สร้างไฟล์ `config/database.php` ด้วย PHP PDO (ทดสอบการเชื่อมต่อ)
- [ ] ร่างหน้า UI Login (`index.php`) ด้วย Tailwind CSS
- [ ] เขียน `api/auth_login.php` รับค่าผ่าน AJAX
- [ ] ใช้ jQuery Confirm แจ้งเตือนเมื่อ Login สำเร็จ หรือ รหัสผ่านผิด
- [ ] เก็บ Session เมื่อ Login สำเร็จ และระบบ Logout

## Phase 2: Equipment Management (CRUD สำหรับ Admin)
- [ ] ร่างหน้า `equipments.php` (UI: ตารางแสดงข้อมูล และปุ่ม เพิ่ม/แก้ไข/ลบ)
- [ ] เขียน API (`api/equipment_action.php`) รองรับ GET (ดึงข้อมูล)
- [ ] เขียน API รองรับ POST (เพิ่มข้อมูล) พร้อม Validate ค่า
- [ ] เขียน API รองรับ PUT/POST (แก้ไขข้อมูล)
- [ ] เขียน API รองรับ DELETE (ลบข้อมูล) พร้อม Confirmation ด้วย jQuery Confirm
- [ ] เชื่อมต่อ Frontend ด้วย AJAX เพื่อให้ตารางอัปเดตโดยไม่ต้องรีเฟรชหน้าเว็บ

## Phase 3: Borrow / Return System (Core Feature)
- [ ] ร่างหน้า UI สำหรับ User เลือกยืมอุปกรณ์ (แสดงจำนวน `available_qty`)
- [ ] เขียน API `api/borrow_action.php` สำหรับจัดการการยืม (เช็คสต๊อก -> อัปเดตตาราง `borrowings` -> ตัดยอด `available_qty`)
- [ ] สร้างหน้า UI สำหรับดูประวัติการยืมของตัวเอง
- [ ] เพิ่มปุ่ม "คืนอุปกรณ์" สำหรับ Admin หรือ User (แล้วแต่ Business Logic)
- [ ] เขียน API จัดการการคืน (อัปเดต `return_date`, `status` -> คืนยอด `available_qty`)

## Phase 4: UI/UX Polish & Final Testing
- [ ] ตรวจสอบการแสดงผลบน Mobile (Responsive Design)
- [ ] ตรวจสอบการป้องกัน SQL Injection และ XSS ในทุก API
- [ ] เคลียร์โค้ดที่ไม่ได้ใช้ และตรวจสอบ Documentation