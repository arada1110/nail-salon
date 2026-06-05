# 📌 Nail Salon Booking System

## 🔍 เกี่ยวกับโปรเจกต์

Nail Salon Booking System เป็นโปรเจกต์ที่พัฒนาขึ้นในรายวิชาระบบฐานข้อมูล โดยมีวัตถุประสงค์เพื่อศึกษาและฝึกปฏิบัติการออกแบบฐานข้อมูล รวมถึงการพัฒนาระบบที่สามารถจัดการข้อมูลด้วยการทำงานแบบ CRUD (Create, Read, Update, Delete)

ระบบนี้เป็นระบบจองคิวร้านทำเล็บ ซึ่งช่วยในการจัดการข้อมูลต่าง ๆ ภายในร้าน เช่น ข้อมูลรูปแบบเล็บ ข้อมูลการจอง และข้อมูลที่เกี่ยวข้องกับการให้บริการ โดยเน้นการเชื่อมต่อระหว่างฐานข้อมูล ระบบ Backend และ Frontend ให้สามารถทำงานร่วมกันได้อย่างถูกต้อง

---

## 👤 บทบาทและความรับผิดชอบ

โปรเจกต์นี้พัฒนาโดย **อารดา แว่นวงษ์**

รับผิดชอบการพัฒนาระบบในส่วนของ **รูปแบบเล็บ (Nail Design Management)** ตั้งแต่การออกแบบฐานข้อมูลไปจนถึงการพัฒนาระบบทั้งฝั่ง Frontend และ Backend โดยมีรายละเอียดดังนี้

* ออกแบบตารางฐานข้อมูลสำหรับจัดเก็บข้อมูลรูปแบบเล็บ
* ออกแบบความสัมพันธ์ของข้อมูลภายในระบบ
* พัฒนา REST API ด้วย FastAPI
* พัฒนาหน้าจอและฟังก์ชันการทำงานฝั่ง Frontend ด้วย Vue.js
* พัฒนาฟังก์ชัน CRUD สำหรับจัดการข้อมูลรูปแบบเล็บ
* เชื่อมต่อระบบ Frontend กับ Backend และฐานข้อมูล MySQL
* จัดการ Environment และการติดตั้งระบบด้วย Docker
* ทดสอบและแก้ไขข้อผิดพลาดของระบบ

---

## 🔗 GitHub Repositories

โปรเจกต์แบ่งออกเป็น 2 ส่วนหลัก ดังนี้

| ส่วนของระบบ    | Repository                                           |
| -------------- | ---------------------------------------------------- |
| API & Database | https://github.com/arada2003/api-database-nail-Salon |
| Frontend       | https://github.com/arada2003/vue-frontend-nail-salon |

---

## 🛠 เทคโนโลยีที่ใช้

### Frontend

* Vue.js

### Backend

* FastAPI
* Python

### Database

* MySQL

### DevOps และเครื่องมือ

* Docker
* Git
* GitHub

---

## 🚀 วิธีติดตั้งและใช้งาน

### 1. ติดตั้งระบบ API และฐานข้อมูล

Clone โปรเจกต์

```bash
git clone https://github.com/arada2003/api-database-nail-Salon.git
cd api-database-nail-Salon
```

สร้างและรัน Container

```bash
docker-compose build
docker-compose up -d
```

---

### 2. ติดตั้งระบบ Frontend

Clone โปรเจกต์

```bash
git clone https://github.com/arada2003/vue-frontend-nail-salon.git
cd vue-frontend-nail-salon
```

ติดตั้ง Dependencies

```bash
npm install
```

รันระบบ

```bash
npm run serve
```

---

## 🌐 การเข้าใช้งานระบบ

### Backend API

```txt
http://localhost:8001
```

### Frontend

```txt
http://localhost:8080
```

---

## 📚 ข้อมูลเพิ่มเติม

โปรเจกต์นี้เป็นส่วนหนึ่งของรายวิชาระบบฐานข้อมูล โดยมุ่งเน้นการออกแบบฐานข้อมูลและการพัฒนาระบบ CRUD แบบครบวงจร ตั้งแต่การออกแบบโครงสร้างข้อมูล การพัฒนา API การพัฒนาหน้าจอผู้ใช้งาน และการเชื่อมต่อระบบเข้าด้วยกัน

ข้าพเจ้ารับผิดชอบในส่วนของการจัดการข้อมูลรูปแบบเล็บ (Nail Design Management) ตั้งแต่การออกแบบฐานข้อมูล การพัฒนาระบบ Backend และ Frontend ตลอดจนการทดสอบและปรับปรุงระบบให้สามารถใช้งานได้จริง
