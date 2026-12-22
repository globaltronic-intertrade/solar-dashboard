# GTI Solar Solutions — Demo Hub

รวมหน้าตัวอย่างสำหรับ**เปิดให้ลูกค้าดู**ของธุรกิจโซลาร์ Globaltronic Intertrade ได้แก่ เครื่องคำนวณความคุ้มค่า
และ template แดชบอร์ดติดตามระบบหลังติดตั้ง เป็นเว็บ static ล้วน (HTML/CSS/JS ไม่มี backend)
เผยแพร่ผ่าน GitHub Pages:

**https://globaltronic-intertrade.github.io/solar-dashboard/**

> **repo นี้เป็น public** — ทุกหน้าใช้**ข้อมูลตัวอย่าง**เท่านั้น ห้ามใส่ชื่อ โลโก้ รูป วิดีโอ หรือข้อมูลจริงของลูกค้า
> งานติดตั้งจริงของลูกค้าแต่ละรายอยู่ใน private repo ของตัวเอง

![Factory Monitoring — หนึ่งใน template แดชบอร์ด](docs/screenshot.png)

|              |                                                                                 |
| ------------ | ------------------------------------------------------------------------------- |
| เจ้าของ      | Globaltronic Intertrade · Solar Solutions                                       |
| ผู้รับผิดชอบ | ทีม Edutronics (Tech Lead: Ioun)                                                |
| Stack        | HTML/CSS/JS ล้วน · Chart.js / ECharts จาก CDN · Prettier · Bun (เครื่องมือ dev) |
| ที่รัน       | GitHub Pages (branch `main`) — เปิดได้จาก browser ทุกเครื่อง                    |

## หน้าทั้งหมด

| หมวด                  | หน้า                                                         | ใช้ทำอะไร                                                                                                                                                    |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| —                     | [`/`](index.html)                                            | หน้า landing รวมลิงก์ทุก demo แบ่งตามหมวด                                                                                                                    |
| ประเมินความคุ้มค่า    | [`calculator/`](calculator/index.html)                       | **SolarSave** — คำนวณค่าไฟที่ประหยัดได้ ระยะคืนทุน และกำไรสุทธิ 25 ปี                                                                                        |
| เลือกสไตล์แดชบอร์ด    | [`styles/`](styles/index.html)                               | Gallery 8 สไตล์ (Minimal · Corporate · Glassmorphism · Dark Neon · Editorial · Luxury · Neo-Brutalism · Pastel) เปิด demo เต็มจอได้                          |
| ติดตามระบบหลังติดตั้ง | [`factory-monitoring/`](factory-monitoring/index.html)       | Factory Monitoring — การผลิตไฟของโรงงาน พร้อมผลด้านสิ่งแวดล้อม (ข้อมูลขยับทุก 5 วินาที)                                                                      |
| ติดตามระบบหลังติดตั้ง | [`plant-overview/`](plant-overview/index.html)               | Plant Overview — ภาพรวมโรงไฟฟ้า การจัดการพลังงาน และรายได้                                                                                                   |
| ติดตามระบบหลังติดตั้ง | [`solar-overview/`](solar-overview/index.html)               | Solar Overview — การผลิตพลังงาน แบตเตอรี่ และ power flow                                                                                                     |
| ติดตามระบบหลังติดตั้ง | [`multi-site-monitoring/`](multi-site-monitoring/index.html) | Multi-Site Monitoring — โรงไฟฟ้าหลายไซต์บนจอเดียว: กำลังผลิตขณะนี้ ยอดวันนี้/เมื่อวาน/เดือนนี้/สะสม และกราฟของวัน                                            |
| ติดตามระบบหลังติดตั้ง | [`power-flow-monitoring/`](power-flow-monitoring/index.html) | Power Flow Monitoring — แผนภาพการไหลของไฟ (โซลาร์ 2 ชุด → โรงงาน ← กริด) และการใช้พลังงานรายวัน/รายเดือน                                                     |
| ติดตามระบบหลังติดตั้ง | [`energy-analytics/`](energy-analytics/index.html)           | Energy Analytics — เกจประสิทธิภาพ/กำลังผลิต/สัดส่วนโซลาร์ แบตเตอรี่ กราฟผลิตเทียบใช้ไฟของวัน ไฟตามพื้นที่ อินเวอร์เตอร์ ผลผลิต 7 วัน และค่าไฟซื้อ/ขายกับกริด |

### SolarSave (calculator)

ผู้ใช้กรอก: ค่าไฟปัจจุบัน (เลื่อนแถบ หรือพิมพ์ตัวเลขเอง 500–20,000 บาท ปัดเป็นหลัก 100) · สัดส่วนการใช้ไฟเวลากลางวัน ·
ระบบไฟ (1 เฟส / 3 เฟส) · ขนาดระบบ (3 / 5 / 10 / 15 / 20 / 25 kWp)
ช่องที่ปรับได้มีป้าย "ปรับได้" ส่วนค่าคงที่ (ชั่วโมงแดด) แสดงเป็นกล่องสีเทา แล้วได้ผลทันที:
ประหยัดต่อปี (การ์ดใหญ่) · ประหยัดต่อเดือน · คืนทุน · กำไรสุทธิ 25 ปี · ไฟที่ผลิตได้ต่อปี · ราคาติดตั้ง · กราฟสะสม

- **ค่าไฟ:** อัตราบ้านอยู่อาศัยแบบขั้นบันได เริ่มบิล ก.ย. 69 (กฟน. และ กฟภ. ใช้อัตราเดียวกัน จึงไม่มีช่องเลือกการไฟฟ้า)
  รวม Ft 0.1623 บาท/หน่วย ค่าบริการ และ VAT 7% — แก้ตัวเลขที่ `TARIFF` ในหน้า เมื่อ กกพ. ประกาศ Ft งวดใหม่
- **หน่วยที่ใช้:** คิดย้อนจากค่าไฟที่กรอก ประเภทผู้ใช้ไฟเลือกให้อัตโนมัติ (ไม่เกิน 150 หน่วย/เดือน = 1.1)
- **เงินที่ประหยัด:** โซลาร์ลดหน่วยขั้นแพงที่สุดก่อน และลดได้ไม่เกินไฟที่ใช้ตอนกลางวัน ไฟส่วนเกินไม่นับเป็นเงิน
  ถ้าขนาดที่เลือกผลิตเกินไฟที่ใช้ตอนกลางวัน จะมีข้อความแนะนำขนาดที่เล็กลง
- **ระยะคืนทุน:** ตัวเลขเดียวทั้งหน้า คิดจากผลประหยัดสะสม 25 ปี (ปีที่ 1 ใช้อัตราและกำลังผลิตเต็ม
  ปีที่ 2 เป็นต้นไปแผงเสื่อม 0.5%/ปี และค่าไฟขึ้น 3%/ปี) แล้วประมาณค่าเป็นทศนิยมในปีที่คืนทุน
  ถ้าไม่คืนทุนใน 25 ปี แสดง "ยังไม่คืนทุนใน 25 ปี"
- **ราคาติดตั้ง:** ราคาแพ็กเกจรวม VAT อ้างอิงราคาตลาด ธ.ค. 69 ที่ `INSTALL_PRICE` (ขนาดที่ไม่มีแพ็กเกจในตลาด คือ 1 เฟส 15–25 kWp และ 3 เฟส 20–25 kWp ประมาณ 22 บาท/Wp)
  พร้อมปุ่มทัก LINE OA Global Byte สำหรับราคาจริง
- **ภาพส่วนหัว:** `calculator/hero-house.jpg` สร้างด้วย AI (Figma)

สมมติฐานที่ใช้ (แสดงไว้ในหน้าด้วย): แดด 4 ชม./วัน ทั้งปี · ประสิทธิภาพระบบ 80% · แผงเสื่อม 0.5%/ปี ·
ค่าไฟขึ้นเฉลี่ย 3%/ปี · On-grid ไม่มีแบตเตอรี่ · อายุแผง 25 ปี · ไม่รวมค่าบำรุงรักษา (~2,000 บาท/ปี)

### สไตล์แดชบอร์ด (`styles/`)

ทุกสไตล์คือหน้า Energy Analytics หน้าเดียว ข้อมูลชุดเดียวกัน เปิดด้วย `energy-analytics/?style=<ชื่อ>`
(`minimal` · `corporate` · `glass` · `neon` · `editorial` · `luxury` · `brutal` · `pastel`) ค่าสี ฟอนต์ มุมโค้ง
เงา และการจัดวางการ์ดบนจอกว้างอยู่ที่ `assets/dashboard-styles.css` จอแคบใช้การเรียงการ์ดตามปกติของหน้า

เพิ่มสไตล์ใหม่: เพิ่มบล็อก token และ `grid-template-areas` ในไฟล์ CSS แล้วเพิ่มรายการใน `MESSAGES` ของ `styles/index.html`

### ข้อมูลจำลองแบบ real-time (Multi-Site / Power Flow / Energy Analytics)

หน้าเหล่านี้ไม่มี backend — ตัวเลขทั้งหมดคำนวณในเบราว์เซอร์โดย `assets/mock-solar.js` จาก**นาฬิกาของเครื่อง**:
เส้นโค้งแสงแดดตามเวลา (06:00–18:30) เมฆที่ผ่านไปมา และสภาพอากาศของแต่ละวัน ค่าขณะนี้ขยับทุก 3 วินาที
ส่วนยอดวันนี้ เดือนนี้ และยอดสะสม ไล่เพิ่มตามค่าขณะนี้จริง เปิดซ้ำกี่ครั้งก็ได้ตัวเลขชุดเดิมของเวลานั้น

- กลางคืนโซลาร์ผลิตเป็น 0 ตามจริง — ถ้าจะโชช่วงเย็น/ค่ำ ให้ต่อท้าย URL ด้วย `?time=12:30`
  (ตั้งเวลาเริ่มของ demo แล้วนาฬิกาเดินต่อจากตรงนั้น) เช่น `power-flow-monitoring/?time=12:30`
- ปรับขนาดระบบ/จำนวนไซต์: แก้ `SITES` (Multi-Site) หรือ `PV_TOP` / `PV_BOTTOM` / `loadKw` (Power Flow)
  หรือ `PLANT` / `INVERTERS` / `AREAS` / `loadKw` (Energy Analytics — รวมแบตเตอรี่และอัตราค่าไฟตัวอย่าง) ในหน้านั้น
- นำไปใช้กับงานจริง: แทน `readDashboard()` / `refreshSite()` ด้วยการ `fetch` จาก logger ของไซต์ — ทำใน private repo ของลูกค้า

## การทำงาน

```mermaid
flowchart LR
  dev["แก้ไขบน branch"] -->|"push + เปิด PR"| ci["GitHub Actions<br/>bun run verify"]
  ci -->|"ผ่าน → merge"| main["branch main"]
  main -->|"GitHub Pages build อัตโนมัติ"| site["globaltronic-intertrade.github.io<br/>/solar-dashboard/"]
  site --> viewer["ลูกค้า / ทีมขาย<br/>เปิดใน browser"]
```

- `main` คือของจริงที่ลูกค้าเห็น — **ห้าม push ตรงเข้า `main`** ทุกการแก้ต้องผ่าน PR
- CI (`.github/workflows/verify.yml`) ตรวจ format และลิงก์ภายในที่เสีย — แก้แค่ไฟล์ `.md` จะไม่รัน CI
- กราฟโหลด Chart.js / ECharts และฟอนต์จาก CDN — เครื่องที่เปิดต้องต่อเน็ต

### แสดงเต็มจอไม่ต้อง scroll

แดชบอร์ดทุกหน้าโหลด `assets/fit-screen.js` ซึ่งย่อ/ขยายทั้งหน้าให้พอดีจอแนวนอน (กว้างตั้งแต่ 1201 px)
หน้าตาจึงเหมือนกันทั้งบนโน้ตบุ๊ก 1366×768, MacBook และทีวี 1920×1080 ส่วนจอแคบหรือแนวตั้ง (มือถือ แท็บเล็ต)
ใช้ layout ปกติของหน้าและ scroll ได้ตามเดิม

- เปิดโชบนทีวี: เปิดหน้าแล้วกด `F11` (เต็มจอ) ได้เลย
- ปิดการย่อขยาย: ต่อท้าย URL ด้วย `?fit=0` เช่น `factory-monitoring/?fit=0`

## เริ่มใช้งาน (สำหรับคนแก้ไข)

ต้องมี [Bun](https://bun.sh) และ Python 3 (ใช้เปิด server ดูตัวอย่างในเครื่อง)

```bash
bun install
bun run serve    # เปิด http://127.0.0.1:8765
```

ก่อน commit:

```bash
bun run format   # จัด format ด้วย Prettier
bun run verify   # ตรวจ format + ลิงก์/รูป/ไฟล์ภายในที่หาไม่เจอ (ตัวเดียวกับที่ CI รัน)
```

### เพิ่มหน้า demo ใหม่

1. สร้างโฟลเดอร์ชื่อ kebab-case มีไฟล์ `index.html` (เช่น `battery-monitor/index.html`)
2. ใส่ favicon และโลโก้จาก `assets/gti-logo.png` · ใช้ข้อมูลตัวอย่างและชื่อ Globaltronic เท่านั้น ·
   ถ้าเป็นแดชบอร์ด ใส่ `<script src="../assets/fit-screen.js"></script>` เป็นบรรทัดแรกใน `<body>`
3. เพิ่มการ์ดลิงก์ในหมวดที่เหมาะสม ใน dictionary `MESSAGES` ของ `index.html` (ข้อความบนหน้า landing อยู่ที่นี่ที่เดียว)
4. เพิ่มแถวในตาราง "หน้าทั้งหมด" ของ README นี้ แล้วเปิด PR

## โครงสร้างโปรเจกต์

```
index.html                 หน้า landing + dictionary ข้อความ MESSAGES
assets/gti-logo.png        โลโก้ GTI (ใช้เป็น favicon ทุกหน้า)
assets/fit-screen.js       ย่อ/ขยายแดชบอร์ดให้เต็มจอไม่ต้อง scroll
assets/dashboard-styles.css token และเลย์เอาต์ของแต่ละสไตล์แดชบอร์ด
assets/mock-solar.js       ตัวจำลองข้อมูลโซลาร์ตามเวลาจริง (ใช้โดย Multi-Site, Power Flow และ Energy Analytics)
docs/                      ภาพหน้าจอใน README
calculator/                SolarSave — เครื่องคำนวณความคุ้มค่า
factory-monitoring/        template Factory Monitoring
plant-overview/            template Plant Overview
solar-overview/            template Solar Overview
multi-site-monitoring/     template Multi-Site Monitoring
power-flow-monitoring/     template Power Flow Monitoring
energy-analytics/          template Energy Analytics
styles/                    gallery สไตล์แดชบอร์ด
scripts/check-links.mjs    ตรวจว่า src/href/url() ภายในทุกไฟล์มีอยู่จริง
.github/workflows/         CI: bun run verify
package.json               scripts format / verify / serve
.prettierrc.json           กติกา format (printWidth 100, singleAttributePerLine)
```

## สิ่งที่ยังขาด

- หน้าที่ย้ายมาจาก repo เดิม (Factory Monitoring, Plant Overview, Solar Overview และ calculator)
  ยังเขียนข้อความและสีไว้ในหน้าตรงๆ ยังไม่ได้ผ่าน dictionary กลางและ design token
  (Multi-Site และ Power Flow ใช้ dictionary `MESSAGES` และ CSS token แล้ว)

## สำหรับ AI assistant

คู่มือสำหรับ coding agent: [`AGENTS.md`](AGENTS.md)
