## Feature ลงทะเบียนการฉีดวัคซีน

### User Flow

<img src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/UI%20Flow.png" data-canonical-src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/UI%20Flow.png" width="780" height="310"/>

### UI Flow

<img src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/1.png" data-canonical-src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/1.png" width="780" height="310"/>



<img src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/2.png" data-canonical-src="https://raw.githubusercontent.com/bambam4334/Final-SoftDev/main/Pics/2.png" width="780" height="310"/>


#### Detail
1. User เข้ามายังหน้า Main Page User ทำกาารลงทะเบียนการฉีดวัคซีนโดยการเลือกสถานที่ที่จะฉีดวัคซีน
2. User เข้ามายังหน้า Register Page และทำการกรอกข้อมูลส่วนตัว 
3. เมื่อทำการลงทะเบียนเสร็จสิ้น จะไปยังหน้า Info Page เพื่อดูข้อมูลที่กรอก หากต้องการแก้ไขจะทำการย้อนกลับไปแก้ได้ที่หน้า Register Page
4. เมื่อดูหน้า Info Page แล้วถัดมาจะเป็นหน้า Confirm Page จะเลือกวันและเวลาในการเข้ารับวัคซีน เมื่อทำการยืนยันจะกลับไปยังหน้า Main Page 

-----------------


### Acceptance Test

- [Acceptance Test](https://docs.google.com/spreadsheets/d/1xTp4667V6rp1MVMm1pccm_YNg7VUZCzgsLd7vQfdIYM/edit#gid=0) 
----------------------
### Testing Strategies

Tools ที่ใช้ในการตรวจสอบ

Frontend : Cypress

Backend : Jest

### Frontend

#### Unit Testing

1. ในหน้า Main Page ตรวจสอบการเลือกการลงทะเบียนวัคซีนว่าสามารถเข้าใช้งานได้หรือไม่
2. Info Page ตรวจสอบ Button ตรงแก้ข้อมูลว่าสามารถกลับมาแก้ไขได้หรือไม่

 
#### Integration Testing
1. ในหน้า Register ทำการตรวจขสอบการลงทะเบียนเข้าใช้งาน

#### E2E Testing
1. นำการทดสอบของ Unit และ Integration มาทดสอบร่วมกัน


### Backend

#### Integration Testing 
1. ตรวจสอบการดึงข้อมูล API ที่จะมาแสดงผลออกมาในหน้า Info Page

------------
### Technical

#### Frontend
- UI Design : Axure RP 10
- Coding - Vue.js HTML Node.js JavaScript
- Styling - Bootstrap 5
- Testing - Cypress 

#### Backend
- Test API : POSTMAN
- Deployment - Docker
- Database : MySQL
- Testing : Jest 


--------------------------
### Project Management Tools
- [Jira Software](https://62070205.atlassian.net/jira/software/projects/SF/boards/1) 

