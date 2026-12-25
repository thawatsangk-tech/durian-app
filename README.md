# สวนทุเรียนโปร — Subdomain Web Portal

หน้าเว็บซับโดเมน (Public GitHub Pages) สำหรับเปิดใช้งาน **ระบบจัดการสวนทุเรียนเชิงพาณิชย์ (Google Apps Script Web App)** ด้วยลิงก์ที่สั้น จำง่าย และรองรับ Deep-Link ไปแต่ละหน้าได้ทันที

> โปรเจกต์นี้ไม่มีรหัสลับ (Secrets) หรือฐานข้อมูลส่วนตัวเก็บไว้ใน Repository นี้ ข้อมูลทั้งหมดยังคงทำงานบน Google Sheets และ Google Drive ของเจ้าของสวน

## ลิงก์ซับโดเมนหลัก & Deep-Links
- **หน้าหลัก (ภาพรวมสวน):** https://thawatsangk-tech.github.io/durian-app/
- **คู่มือ 6 ระยะ:** https://thawatsangk-tech.github.io/durian-app/?page=knowledge
- **ทะเบียนแปลงและต้น:** https://thawatsangk-tech.github.io/durian-app/?page=plots
- **บันทึกงาน & อัปโหลดรูป:** https://thawatsangk-tech.github.io/durian-app/?page=logs
- **คลังโรค-แมลง & ลิงก์ร้านยา (Lazada/Shopee):** https://thawatsangk-tech.github.io/durian-app/?page=pests
- **คำนวณวันเก็บเกี่ยว:** https://thawatsangk-tech.github.io/durian-app/?page=harvest

## วิธีผูกซับโดเมนส่วนตัว (ตัวเลือกเสริม เช่น `durian.yourdomain.com`)
1. คัดลอกไฟล์ `CNAME.example` เป็น `CNAME` และใส่ชื่อซับโดเมนของคุณเพียงบรรทัดเดียว
2. ตั้งค่า DNS แบบ `CNAME`:
   - **Host / Name:** `durian`
   - **Target / Value:** `thawatsangk-tech.github.io`
3. เปิด **Settings → Pages → Enforce HTTPS** บน Repository นี้
