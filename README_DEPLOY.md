# ขั้นตอนการนำระบบขึ้นออนไลน์ (Deployment Guide)

เพื่อให้ระบบทำงานได้ตลอดเวลาโดยไม่ต้องเปิดคอมพิวเตอร์ทิ้งไว้ ให้ทำตามขั้นตอนดังนี้ครับ:

## 1. เตรียมฐานข้อมูลออนไลน์ (Supabase)
1. ไปที่ [Supabase](https://supabase.com/) และสมัครใช้งาน (ฟรี)
2. สร้างโปรเจกต์ใหม่ (New Project)
3. ไปที่ **Project Settings > Database**
4. คัดลอก **Connection String** ในส่วนของ **URI** (ตัวอย่าง: `postgresql://postgres:[password]@db.xxx.supabase.co:5432/postgres`)
   *อย่าลืมแทนที่ `[password]` ด้วยรหัสผ่านที่คุณตั้งไว้*

## 2. นำโค้ดขึ้น GitHub
1. สร้าง Repository ใหม่บน GitHub ของคุณ
2. อัปโหลดโฟลเดอร์โปรเจกต์นี้ทั้งหมดขึ้นไป (ยกเว้น `node_modules` และ `.env`)

## 3. ตั้งค่าบน Render (Hosting)
1. ไปที่ [Render](https://render.com/) และสมัครใช้งาน (ฟรี)
2. กด **New > Web Service**
3. เชื่อมต่อกับ GitHub Repository ของคุณ
4. ตั้งค่าดังนี้:
   * **Name:** ชื่อเว็บของคุณ (เช่น `my-club-selection`)
   * **Runtime:** `Node`
   * **Build Command:** `npm run render-build`
   * **Start Command:** `npm start`
5. ไปที่ส่วน **Environment Variables** และเพิ่มค่าดังนี้:
   * `DATABASE_URL`: (วาง Connection String จาก Supabase ที่คัดลอกมาในข้อ 1)
   * `JWT_SECRET`: (ตั้งรหัสผ่านสุ่มๆ เช่น `my-secret-key-999`)
   * `NODE_VERSION`: `20` (หรือเวอร์ชันล่าสุด)

## 4. ใช้งาน
เมื่อ Render บิวด์เสร็จ (ขึ้นสถานะ Live) คุณจะได้ลิงก์เว็บไซต์มา (เช่น `https://my-club-selection.onrender.com`) สามารถส่งให้นักเรียนใช้งานได้ทันทีครับ!

---

**หมายเหตุ:** 
* ระบบจะทำการสร้างตารางและข้อมูลเริ่มต้น (Admin, ตัวอย่างชุมนุม) ให้โดยอัตโนมัติในการรันครั้งแรกบนฐานข้อมูลใหม่
* ข้อมูลใน Google Sheets จะยังทำงานได้ปกติเมื่อคุณนำ Webhook URL ไปใส่ในหน้า Settings ของแอดมินบนเว็บที่รันออนไลน์แล้ว
