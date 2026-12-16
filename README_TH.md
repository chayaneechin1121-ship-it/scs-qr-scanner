# Smart Coupon Studio — External QR Scanner

หน้า Scanner นี้เป็น Static HTTPS page สำหรับเปิดกล้องบน iPhone/Android แยกจาก Google Apps Script HTMLService

## สิ่งที่หน้านี้ทำ
- อ่าน QR ด้วยกล้องของ Browser ผ่าน HTTPS
- ส่ง QR Token กลับไปยังหน้าต่าง Smart Coupon Studio ด้วย `window.postMessage`
- ไม่รับ Apps Script session token, password หรือข้อมูล Google Sheets
- ไม่เรียก API แลกคูปอง
- ไม่บันทึก Token ลงฐานข้อมูลหรือส่ง Token ไปยัง server ของ Scanner
- ฝั่ง Smart Coupon Studio จะตรวจสอบ Token ด้วย `apiCheckCoupon()` แบบ read-only

## Publish ด้วย GitHub Pages
1. สร้าง **Public repository** ชื่อ `scs-qr-scanner` (หรือชื่ออื่นก็ได้)
2. Upload `index.html` ไฟล์นี้ไว้ที่ root ของ repository
3. ไปที่ **Settings → Pages**
4. เลือก **Deploy from a branch**
5. เลือก branch `main` และ folder `/ (root)` แล้วกด Save
6. รอ GitHub สร้างเว็บไซต์ แล้ว URL จะมีรูปแบบ:
   `https://YOUR_GITHUB_USERNAME.github.io/scs-qr-scanner/`

## เชื่อมกับ Apps Script
1. เปิด `Client_ExternalScanner.html` ในโปรเจกต์ Smart Coupon Studio
2. แก้บรรทัด `SCS_SCANNER_URL` ให้เป็น URL GitHub Pages จริง เช่น:
   `const SCS_SCANNER_URL = "https://YOUR_GITHUB_USERNAME.github.io/scs-qr-scanner/";`
3. แทนที่เนื้อหาไฟล์ Apps Script `Client.html` ด้วยเนื้อหาใน `Client_ExternalScanner.html`
4. ตรวจสอบว่า `Code.gs` มี `apiCheckCoupon()` และ `Index.html` มีปุ่ม Check Only ที่ผ่านการทดสอบแล้ว
5. Save และ Deploy เป็น New version

## การทดสอบ
1. เปิด Smart Coupon Studio และ Login ตามปกติ
2. เข้า QR Scanner แล้วกด **Start Camera**
3. Browser จะเปิดแท็บ External Scanner
4. อนุญาต Camera และสแกน QR คูปอง
5. External Scanner ส่ง Token กลับไปยัง Smart Coupon Studio
6. Smart Coupon Studio เรียก `apiCheckCoupon()` และแสดงผล VALID / ALREADY_REDEEMED / INVALID
7. การสแกนนี้ **ไม่แลกคูปอง**; ใช้ปุ่ม Verify & Redeem แยกต่างหากเมื่อพร้อมแลกจริงเท่านั้น

## ความปลอดภัย
- ห้ามใส่ Apps Script session token, password, spreadsheet ID, API key หรือ QR token ตัวอย่างจริงใน repository
- URL ที่ส่งไป Scanner มีเพียง nonce ชั่วคราวและ origin ของหน้าต่างต้นทาง ไม่ได้มี QR Token หรือ session token
- ฝั่ง Apps Script ตรวจสอบ `event.origin`, `event.source` และ nonce ก่อนรับ Token
- ใช้ GitHub Pages เป็น Public static page ได้ เพราะไม่มีข้อมูลลับใน source
- อย่าแชร์ภาพ QR หรือ Token จริงใน repository หรือ issue สาธารณะ

## หมายเหตุ
GitHub Pages ต้องใช้ HTTPS ซึ่งจำเป็นต่อ Camera API ของ Browser
หน้า Scanner ใช้ไลบรารี `html5-qrcode` รุ่น 2.3.8 จาก unpkg CDN
