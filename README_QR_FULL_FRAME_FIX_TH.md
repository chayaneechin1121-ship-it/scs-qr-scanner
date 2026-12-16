# Smart Coupon Studio External QR Scanner — Full Frame Fix

อัปเดตเฉพาะหน้า GitHub Pages Scanner:
- ตัด `qrbox: 250x250` ออก เพื่อให้ decoder อ่านภาพจากพื้นที่กล้องทั้งหมด
- ตัด `aspectRatio: 1.0` เพื่อไม่บังคับครอป/ยืดภาพกล้อง
- จำกัดรูปแบบที่อ่านเป็น QR Code
- เพิ่ม FPS เป็น 15
- เปิดใช้ BarcodeDetector หาก Browser รองรับ และ fallback ไป decoder ของไลบรารี
- แสดงความละเอียดภาพกล้องเพื่อช่วยตรวจสอบ

## วิธีอัปเดต
1. เปิด repository `scs-qr-scanner`
2. เปิดไฟล์ `index.html`
3. กดไอคอนดินสอ (Edit this file)
4. แทนที่เนื้อหาทั้งหมดด้วยไฟล์ `index.html` เวอร์ชันใหม่นี้
5. กด Commit changes
6. รอ GitHub Pages deploy แล้วเปิด Scanner ใหม่จากปุ่ม Start Camera ใน Smart Coupon Studio

ไม่ต้องแก้ `Client.html`, `Code.gs`, `Index.html` หรือ Google Sheets สำหรับการทดสอบนี้

## วิธีทดสอบ
- ใช้ QR ใบเดิมที่แอป Camera ของ iPhone อ่านได้
- เปิด Scanner จากปุ่ม Start Camera ใน Smart Coupon Studio
- อนุญาตกล้อง
- ให้ QR อยู่กลางภาพ เห็นขอบขาวรอบ QR ครบ
- ทดสอบระยะประมาณ 15–25 ซม. และขยับช้า ๆ เพื่อให้กล้องโฟกัส
- เมื่ออ่านสำเร็จ ระบบจะส่ง Token กลับไปยัง Smart Coupon Studio และเรียก Check Only เท่านั้น
