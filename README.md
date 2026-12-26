# Anamai (Milo) — Profile Website

หน้าโปรไฟล์แบบ static (HTML + CSS) เปิด `index.html` ได้ทันที

## โครงสร้าง
```text
Website/
├── index.html
├── README.md
└── assets/
    ├── css/style.css
    └── images/  (profile.jpg, github.svg, krungthai.jpg, truemoney.jpg)
```

## ส่วนประกอบของหน้า index.html
| class | หน้าที่ |
|---|---|
| `profile` | รูปและข้อมูลติดต่อด้านซ้าย |
| `hero` | หัวข้อ ตำแหน่ง และปุ่มลิงก์ |
| `about-section` | แนะนำตัวและที่มาของ ITHubs-Org |
| `work-section` | ประวัติการทำงาน |
| `tech-section` | ทักษะและเครื่องมือ |
| `support-section` | QR สนับสนุน |

## style.css
เรียงตามลำดับ: ตัวแปรสี → พื้นฐาน → Layout → แต่ละส่วนของหน้า → Responsive (800 / 600 / 380px)
