## Feature ลงทะเบียนการฉีดวัคซีน

### UI FLOW

<img src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/UI%20Flow.png" data-canonical-src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/UI%20Flow.png" width="780" height="310"/>

#### Detail
1. User เข้ามายังหน้า Main Page User ทำกาารลงทะเบียนการฉีดวัคซีนโดยการเลือกสถานที่ที่จะฉีดวัคซีน
2. User เข้ามายังหน้า Register Page และทำการกรอกข้อมูลส่วนตัว 
3. เมื่อทำการลงทะเบียนเสร็จสิ้น จะไปยังหน้า Info Page เพื่อดูข้อมูลที่กรอก หากต้องการแก้ไขจะทำการย้อนกลับไปแก้ได้ที่หน้า Register Page
4. เมื่อดูหน้า Info Page แล้วถัดมาจะเป็นหน้า Confirm Page จะเลือกวันและเวลาในการเข้ารับวัคซีน เมื่อทำการยืนยันจะกลับไปยังหน้า Main Page 




### Acceptance Test

| Case No.  | Case Name | Case description  | Input | Expected result | Test Result |
| ------------- | ------------- |  ------------- | ------------ | ------------ | ----------- |
| 1 | Register Success  | ทำการลงทะเบียนฉีดวัคซีนได้สำเร็จ |ทำการกรอกข้อมูลตรงเงื่อนไข | แสดงข้อความว่า "ลงทะเบียนสำเร็จ" |   |
| 2 |  Register Failed  | ลงทะเบียนไม่สำเร็จเนื่องจากกรอกบัตรประชาชนไม่ครบ | กรอกบัตรประชาชนไม่ครบตามกำหนด | แสดงข้อความว่า "กรุณากรอกข้อมูลให้ถูกต้อง"| |
| 3 | Register Failed  | ลงทะเบียนไม่สำเร็จเนื่องจากกรอกโทรศัพท์ไม่ครบ | กรอกเบอร์มือถือไม่ครบตามกำหนด | แสดงข้อความว่า "กรุณากรอกข้อมูลให้ถูกต้อง" |
| 3 | Register Failed  | ลงทะเบียนไม่สำเร็จเนื่องจากใส่ข้อมูลตามช่องไม่ครบ | ใส่ข้อมูลที่เป็น Dropdown ไม่ครบ | แสดงข้อความว่า "กรุณากรอกข้อมูลให้ถูกต้อง" |

### Project Management Tools
- [Jira Software](https://62070205.atlassian.net/jira/software/projects/SF/boards/1) 

