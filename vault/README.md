---
title: สมองที่สองของคุณกบ
date: 2026-12-10
author_bot: setup
tags:
  - system
source: ""
status: active
type: system
---

# สมองที่สองของคุณกบ

สมุดโน้ตนี้เป็นที่ทำงานของ Kob (คุณกบ) นักวิจัยเศรษฐกิจการเกษตร สำนักงานเศรษฐกิจการเกษตร บอทประมาณ 25 ตัวเขียนไฟล์ Markdown ลง repo นี้บน GitHub คุณกบอ่านและแก้ใน Obsidian บนคอมพิวเตอร์และ iPad แล้วให้ Git เป็นตัวซิงก์

เปิด **รากของ repo** เป็น vault ไม่ใช่โฟลเดอร์ `vault/` อย่างเดียว เพราะไฟล์ตั้งค่า Obsidian อยู่ที่ราก โน้ตงานอยู่ใน `vault/` คอร์สภาษาอังกฤษที่เหลือเป็นของต้นฉบับ บอทไม่แก้ไฟล์นอก `vault/`

เริ่มที่นี่ แล้วเปิด [กติกาบอท](_system/BOT_RULES.md) กับ [วิธีติดตั้ง Obsidian Git](_system/OBSIDIAN_GIT.md)

## โฟลเดอร์

โครงสร้างแนว PARA งานที่มีกำหนดส่งอยู่ที่ projects เรื่องที่ดูต่อเนื่องอยู่ที่ areas แหล่งข้อมูลอยู่ที่ resources ของที่ยังไม่จัดเข้าที่อยู่ที่ inbox

| โฟลเดอร์ | ใส่อะไร |
| --- | --- |
| [inbox](inbox/README.md) | ของใหม่ที่ยังไม่รู้ว่าเป็นโปรเจกต์ พื้นที่ หรือแหล่งไหน |
| [projects](projects/README.md) | งานที่มีเป้าหมายและจุดจบ |
| [areas](areas/README.md) | ความรับผิดชอบที่ไม่มีวันปิด |
| [resources](resources/README.md) | แหล่งข้อมูลและโน้ตจากแหล่ง |
| [daily](daily/README.md) | โน้ตรายวัน หนึ่งไฟล์ต่อวัน เติมท้ายอย่างเดียว |
| [meetings](meetings/README.md) | บันทึกการประชุม หนึ่งไฟล์ต่อครั้ง |
| [decisions](decisions/README.md) | มติที่ตัดสินแล้ว หนึ่งไฟล์ต่อเรื่อง |
| [archive](archive/README.md) | งานที่จบหรือพัก ย้ายมาทั้งก้อน ไม่ลบ |
| [_system](_system/README.md) | กติกาบอทและคู่มือติดตั้ง |
| [assets](assets/README.md) | รูปแนบขนาดเล็ก |
| [templates](templates/) | แบบฟอร์มของ Obsidian ไม่มี README ในโฟลเดอร์นี้ เพื่อไม่ให้ไปโผล่ในรายการแทรกเทมเพลต |

```text
vault/
├── README.md
├── _system/
│   ├── README.md
│   ├── BOT_RULES.md
│   └── OBSIDIAN_GIT.md
├── inbox/
├── projects/
│   ├── promotion-9ch/
│   ├── thai-apu-index/
│   ├── x-growth/
│   └── youtube-spatial-economics/
├── areas/
│   ├── agricultural-prices-markets/
│   ├── trade-policy/
│   ├── io-macro-modeling/
│   ├── forecasting-econometrics/
│   ├── spatial-zoning-gee/
│   ├── chulalongkorn-research/
│   └── ai-tools/
├── resources/
├── daily/
├── meetings/
├── decisions/
├── archive/
├── assets/
└── templates/
```

## เทมเพลต

อยู่ใน `templates/` เปิดใช้จากปุ่ม daily note หรือคำสั่ง Insert template

- `daily` โน้ตรายวัน
- `meeting` การประชุม
- `source` แหล่งข้อมูล มีช่อง `apa7`
- `data-analysis` งานวิเคราะห์ข้อมูล
- `decision` บันทึกมติ
- `bot-note` โน้ตที่บอทเขียนเมื่อยังไม่เข้าแบบอื่น

## ลิงก์

vault ของ Obsidian คือราก repo ดังนั้น wikilink ต้องมี `vault/` นำหน้า เช่น `[[vault/projects/thai-apu-index/README|ดัชนี APU ไทย]]` อย่าลิงก์แค่ `[[README]]` เพราะมีไฟล์ชื่อนี้หลายใบ
