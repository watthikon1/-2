# ระบบเลือกชุมนุม (Club Selection System)

ระบบลงทะเบียนเลือกชุมนุมสำหรับนักเรียน พัฒนาด้วย React (Frontend) และ Node.js/Express (Backend) โดยใช้ PostgreSQL เป็นฐานข้อมูล (พร้อมสำหรับการ Deploy)

## การตั้งค่าฐานข้อมูล
ระบบนี้ถูกตั้งค่าให้ใช้ PostgreSQL เพื่อรองรับการใช้งานออนไลน์:
1. สร้างฐานข้อมูลบน [Supabase](https://supabase.com/) หรือ PostgreSQL อื่นๆ
2. คัดลอก Connection String (DATABASE_URL)
3. สร้างไฟล์ `.env` ในโฟลเดอร์ `backend/`

## ข้อมูลสำหรับทดสอบ (Sample Data)
เมื่อรันระบบครั้งแรกบนฐานข้อมูลใหม่ ระบบจะสร้างข้อมูลตัวอย่างให้โดยอัตโนมัติ:

- **แอดมิน:** `admin` / `admin123`
- **นักเรียน:** `67001` ถึง `67005` / รหัสผ่าน: `password123`

## วิธีการรันบนเครื่อง (Local Development)

### 1. ตั้งค่า Environment Variables
สร้างไฟล์ `backend/.env` และใส่ค่าดังนี้:
```env
DATABASE_URL=your_postgresql_url
JWT_SECRET=your_secret_key
PORT=5000
```

### 2. รัน Backend
1. `cd backend`
2. `npm install`
3. `npm run dev`

### 3. รัน Frontend
1. `cd frontend`
2. `npm install`
3. `npm run dev`

## การนำขึ้นออนไลน์ (Deployment)
ดูรายละเอียดได้ในไฟล์ [README_DEPLOY.md](./README_DEPLOY.md)
