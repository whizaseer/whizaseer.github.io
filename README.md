# Whiz a Seer — Pre-order

เว็บพรีออเดอร์ไพ่ Tarot และ Lenormand ของร้าน Whiz a Seer

- เว็บ: https://chairatnext-collab.github.io/whiz-a-seer-preorder/
- เว็บเป็นไฟล์ HTML ไฟล์เดียว (`index.html`) ไม่ต้อง build
- รูปอยู่ใน `assets/`
- ออเดอร์ส่งไป Google Apps Script (ตั้ง URL ไว้ใน `index.html`)

## แก้ข้อมูลที่ใช้บ่อย

| ต้องการแก้ | จุดที่แก้ใน `index.html` |
|---|---|
| ราคา / ชื่อสินค้า / variant | `const catalog = { ... }` |
| รูปเพิ่มเติม / รายละเอียดใน popup | `var PRODUCT_DETAILS = { ... }` |
| ช่องทางติดต่อ | ลิงก์ Facebook / Messenger ใน footer |

แก้แล้ว commit ไปที่ branch `main` แล้ว GitHub Pages จะอัปเดตเว็บเองภายใน 1–2 นาที
