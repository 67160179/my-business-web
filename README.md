# Trip.com Replica Website ✈️🌏

เว็บไซต์จำลองของ **Trip.com** ผู้ให้บริการจองตั๋วเครื่องบินและที่พักชั้นนำระดับโลก โปรเจกต์นี้จัดทำขึ้นเพื่อฝึกทักษะการพัฒนาเว็บไซต์ด้วย **HTML5** และ **CSS3** ในธีม **"Blue Travel"** ที่ดูสะอาดตาและน่าเชื่อถือ

## ข้อมูล Assignment #1 & #2

เว็บไซต์นี้จำลองโครงสร้างเว็บไซต์ธุรกิจประกอบด้วย 4 หน้าหลัก ได้แก่ หน้าแรก, เกี่ยวกับเรา, บริการ, และติดต่อเรา โดยมีการนำ **CSS Fundamentals** มาประยุกต์ใช้เพื่อความสวยงามตามข้อกำหนด

## โครงสร้างไฟล์ (File Structure)

- ```text
  trip-com-replica/
  ├── index.html          # หน้าแรก (Home)
  ├── about.html          # หน้าเกี่ยวกับเรา (About Us)
  ├── services.html       # หน้าบริการ (Services)
  ├── contact.html        # หน้าติดต่อเรา (Contact)
  ├── css/
  │   └── styles.css      # ไฟล์ CSS หลัก (Theme: Blue/White)
  ├── images/             # โฟลเดอร์เก็บรูปภาพประกอบ
  │   ├── flight.jpg
  │   ├── hotel.jpg
  │   ├── train.jpg
  │   ├── ceo.jpg
  │   └── ...
  ├── screenshots/        # โฟลเดอร์เก็บรูปภาพหน้าจอ
  │   ├── home.png
  │   ├── about.png
  │   ├── services.png
  │   └── contact.png
  └── README.md           # เอกสารประกอบโปรเจกต์
  ```

สิ่งที่พัฒนาเพิ่มเติมใน Web (CSS Improvements)
ในส่วนของ Assignment #2 ได้มีการนำเทคนิค CSS จาก Lab 03 มาปรับปรุงเว็บไซต์ให้ทันสมัยในธีมท่องเที่ยว ดังนี้:

1. Reset & Typography:
   o รีเซ็ตค่า margin, padding และใช้ box-sizing: border-box
   o เลือกใช้ฟอนต์ 'Prompt' และ 'Roboto' เพื่อความทันสมัย อ่านง่าย
   o กำหนดธีมสีหลักเป็น Trip.com Blue (#0066cc), Light Blue (#e6f2ff) และ White
2. Navigation Bar (Sticky & Flexbox):
   o ใช้ position: sticky ให้เมนูติดด้านบนตลอดเวลาเพื่อความสะดวกในการใช้งาน
   o ใช้ Flexbox จัดโลโก้ไว้ด้านซ้ายและเมนูไว้ด้านขวา
   o เพิ่ม Hover Effect ให้เมนูมีความโปร่งแสงเมื่อชี้
3. Hero Section:
   o ใช้ภาพพื้นหลังขนาดใหญ่ (60vh) ซ้อนทับด้วย Linear Gradient สีฟ้า เพื่อให้ข้อความสีขาวอ่านง่ายและดูสบายตา
   o ปุ่มกด Call-to-Action (CTA) ตกแต่งด้วยสีส้มคู่ตรงข้าม (#ff9900) เพื่อความโดดเด่น
4. Grid Layout & Cards:
   o ใช้ CSS Grid (repeat(auto-fit, minmax(...))) จัดวางการ์ดบริการและรูปทีมผู้บริหาร
   o Card Design: ใส่เงา (Box Shadow) และเอฟเฟกต์ยกตัวขึ้นเมื่อ Hover (transform: translateY)
   o ใส่ไอคอน FontAwesome เพื่อสื่อความหมายบริการ
5. Responsive Tables:
   o ตกแต่งตารางสมาชิกด้วยการสลับสีบรรทัด (Zebra Striping) และหัวตารางสีน้ำเงิน
   o เพิ่ม table-responsive เพื่อให้ตารางเลื่อนซ้าย-ขวาได้เมื่อดูบนมือถือ
6. Contact Form Styling:
   o จัดฟอร์มด้วย Layout แบบ 2 คอลัมน์ (ซ้ายฟอร์ม ขวาแผนที่)
   o ตกแต่งช่องกรอกข้อมูล (input) ให้กว้างเต็มพื้นที่ มีขอบมน และเปลี่ยนสีขอบเมื่อกดพิมพ์ (:focus)

ลิงก์เข้าสู่หน้าเว็บ

หน้าแรก (Home)
[คลิกเพื่อดูหน้าแรก](./index.html)

เกี่ยวกับเรา (About Us)
[คลิกเพื่อดูเกี่ยวกับ](./about.html)

บริการและแพ็กเกจ (Services)
[คลิกเพื่อดูบริการ](./services.html)

ติดต่อเรา (Contact)
[คลิกเพื่อดูติดต่อ](./contact.html)

รูปหน้าจอทั้งหมด (Screenshots)

1. หน้าแรก (Home)
   [![คลิกเพื่อดูหน้าแรก](image/indexcss.png)](./index.html)

2. หน้าเกี่ยวกับเรา (About Us)
   [![คลิกเพื่อดูเกี่ยวกับ](image/aboutcss.png)](./about.html)

3. หน้าบริการ (Services)
   [![คลิกเพื่อดูบริการ](image/servicescss.png)](./services.html)

4. หน้าติดต่อเรา (Contact)
   [![คลิกเพื่อดูติดต่อ](image/concss.png)](./contact.html)
