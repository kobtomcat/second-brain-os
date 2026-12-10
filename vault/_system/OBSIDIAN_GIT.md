---
title: ติดตั้ง Obsidian แล้วซิงก์ผ่าน GitHub
date: 2026-12-10
author_bot: setup
tags:
  - system
  - obsidian
  - git
source: https://publish.obsidian.md/git-doc/Getting+Started
status: active
type: system
---

# ติดตั้ง Obsidian แล้วซิงก์ผ่าน GitHub

คู่มือนี้ทำให้คอมพิวเตอร์กับ iPad ของคุณกบเปิด repo นี้เป็นสมุด Obsidian บอทเขียนโน้ตขึ้น GitHub แต่ละเครื่องดึงลงมาแก้ แล้วผลักกลับ แนวนี้ตรงกับที่ Techanit เปรียบ Notion กับ Obsidian สำหรับสมองที่สองคู่กับบอท ในโพสต์วันที่ 20 พฤศจิกายน 2026: ให้บอทเขียนที่ Git แล้วอุปกรณ์ Obsidian ดึงจากที่นั่น (<https://x.com/Te_te_krub/status/2123760931557748881>)

ไม่ใช้ Obsidian Sync แบบเสียเงิน ใช้ปลั๊กอินชุมชนชื่อ Git (คนเรียกว่า Obsidian Git) ของ Vinzent บนคอมพิวเตอร์ ส่วน iPad ให้ใช้แอป Working Copy เป็นทางหลัก เพราะตัวปลั๊กอินบนมือถือไม่เสถียร รายละเอียดอยู่ท้ายคู่มือ

ทำบนคอมพิวเตอร์ก่อน จนเห็นโน้ตบน GitHub ได้ แล้วค่อยตั้ง iPad

## สิ่งที่มีอยู่แล้วใน repo

- โน้ตอยู่ที่ `vault/` เปิดราก repo เป็น vault ไม่เปิดแค่โฟลเดอร์ `vault/`
- เทมเพลตชี้ไว้ที่ `vault/templates` โน้ตรายวันชี้ไว้ที่ `vault/daily`
- ไฟล์สถานะส่วนตัวของ Obsidian ไม่ถูก commit ดู `.gitignore` ที่ราก

ขนาด repo ตอนเขียนคู่มือนี้ (10 ธันวาคม 2026) ยังเล็ก: ไฟล์ที่ติดตามประมาณ 329 ไฟล์ เนื้อหาประมาณ 4.3 MB และประวัติ Git ประมาณ 1.2 MB ความเสี่ยงบน iPad ไม่ได้อยู่ที่ขนาดวันนี้ แต่อยู่ที่ตัว Git ในปลั๊กอิน ซึ่งผู้พัฒนาบอกว่าไม่เสถียร เมื่อบอทประมาณ 25 ตัว commit ต่อเนื่อง ประวัติจะยาวขึ้น

## 1. สร้างโทเคนบน GitHub

โทเคนคือรหัสผ่านเฉพาะงาน ใช้แทนรหัสผ่านบัญชี GitHub เพราะ GitHub ไม่รับรหัสผ่านบัญชีสำหรับ Git แล้ว GitHub แนะนำ fine-grained personal access token เพราะจำกัดได้ทั้ง repo และสิทธิ (<https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens>)

ทำให้ครบก่อนติดตั้งปลั๊กอิน แล้วเก็บโทเคนไว้ในที่เก็บรหัสของเครื่องหรือในช่องความลับของปลั๊กอินเท่านั้น

1. เปิด GitHub ในเบราว์เซอร์ ตรวจว่าอีเมลบัญชียืนยันแล้ว
2. กดรูปโปรไฟล์มุมขวาบน แล้วเลือก Settings
3. เลื่อนเมนูซ้ายไปที่ Developer settings
4. ใต้ Personal access tokens เลือก Fine-grained tokens
5. กด Generate new token
6. ตั้งชื่อที่จำได้ เช่น `obsidian-second-brain-ipad` แยกโทเคนคนละเครื่องได้ เวลารั่วจะได้ยกเลิกเฉพาะเครื่อง
7. ตั้งวันหมดอายุที่หน่วยงานยอมให้ สั้นกว่าปลอดภัยกว่า เมื่อหมดอายุให้สร้างใบใหม่ แล้วลบใบเก่า
8. Resource owner เลือกบัญชีที่เป็นเจ้าของ repo นี้
9. Repository access เลือก Only select repositories แล้วเลือก `kobtomcat/second-brain-os` เท่านั้น
10. ใน Permissions เปิดเท่านี้
    - Metadata: Read ซึ่ง GitHub ติดมาให้อยู่แล้ว
    - Contents: Read and write เพื่ออ่านและเขียนไฟล์โน้ต
    - Commit statuses: Read and write ตามสิทธิขั้นต่ำที่เอกสารปลั๊กอินระบุสำหรับ GitHub
11. กด Generate token แล้วคัดลอกทันที หน้านี้แสดงครั้งเดียว

ห้ามวางโทเคนในโน้ต ในแชต ในสกรีนช็อต หรือในไฟล์ใด ๆ ของ repo ถ้าเผลอวาง ให้เปิดหน้าโทเคนบน GitHub แล้วกดลบใบนั้นทันที จากนั้นสร้างใบใหม่

เอกสารปลั๊กอินระบุสิทธิขั้นต่ำเป็น Read access to metadata และ Read and Write access to contents and commit status (<https://github.com/Vinzent03/obsidian-git/blob/master/docs/Getting%20Started.md>)

## 2. คอมพิวเตอร์

ขั้นตอนสมมติว่าเครื่องเป็น Windows ซึ่งเข้ากับเครื่องทำงานทั่วไป ถ้าเป็น Mac ให้ติดตั้ง Git จากหน้าเว็บ Git แล้วใช้พวงกุญแจของ macOS ตามเอกสาร Authentication ของปลั๊กอิน แทน Git Credential Manager ช่องตั้งค่าของปลั๊กอินเหมือนกัน

### ติดตั้งโปรแกรม

1. ติดตั้ง Git จาก <https://git-scm.com/download/win> ระหว่างติดตั้งให้มี Git Credential Manager ซึ่งเป็นค่าที่ตัวติดตั้งใหม่ใส่ให้
2. เปิด PowerShell แล้วรัน `git config credential.helper` ควรได้คำว่า `manager` ถ้าไม่ได้ ให้รัน `git config --global credential.helper manager` ตามเอกสาร Authentication ของปลั๊กอิน (<https://publish.obsidian.md/git-doc/Authentication>)
3. ติดตั้ง Obsidian จาก <https://obsidian.md/download> แล้วเปิดครั้งแรกได้เลย ยังไม่ต้องสร้าง vault ว่าง

### ดึง repo

ใน PowerShell

```powershell
cd $HOME\Documents
git clone https://github.com/kobtomcat/second-brain-os.git
cd second-brain-os
```

ตอน clone หรือ pull ครั้งแรก Windows จะถามบัญชี ชื่อผู้ใช้คือชื่อผู้ใช้ GitHub ช่องรหัสผ่านให้วางโทเคน ไม่ใช่รหัสผ่านเว็บ Git Credential Manager จะจำไว้ในเครื่อง โทเคนไม่ถูกเขียนลงโฟลเดอร์สมุด

### เปิดเป็น vault

1. ใน Obsidian เลือก Open folder as vault
2. เลือกโฟลเดอร์ `second-brain-os` ที่เพิ่ง clone ซึ่งเป็นราก repo ไม่ใช่โฟลเดอร์ `vault` ข้างใน
3. เปิด `vault/README.md` ควรเห็นแผนที่โฟลเดอร์ภาษาไทย
4. ถ้า Obsidian ขึ้นว่าปลอดภัยและปิด community plugins อยู่ ให้ไป Settings แล้ว Community plugins แล้วปิด Restricted mode

ไฟล์ `.obsidian` ใน repo เปิดเทมเพลตและโน้ตรายวันไว้แล้ว และไม่ได้เปิด Obsidian Sync เพื่อไม่ให้ซิงก์สองระบบพร้อมกับ Git

### ติดตั้งปลั๊กอิน Git

1. Settings, Community plugins, Browse
2. ค้นหา Git ผู้พัฒนาคือ Vinzent ติดตั้งแล้วกด Enable
3. ออกจากหน้าปลั๊กอิน เปิด Settings ของ Git ได้จากรายการ Community plugins หรือจากไอคอนเฟือง

บนเดสก์ท็อป โค้ดปัจจุบันของปลั๊กอินไม่แสดงช่อง username และโทเคนในหน้า Identity ช่องนั้นขึ้นเฉพาะมือถือ การล็อกอินบนคอมพิวเตอร์คือหน้าต่างของ Git Credential Manager หรือหน้าต่างถามรหัสที่โผล่ตอน pull ครั้งแรก วางโทเคนที่นั่น

ในหน้า Identity ให้ใส่ Repository author name และ Repository author email ค่านี้เขียนลง `.git/config` ในเครื่อง ไม่ได้ commit ขึ้น GitHub ใช้อีเมล noreply ของ GitHub ได้ เปิด GitHub, Settings, Emails แล้วคัดลอกที่อยู่แบบ `...@users.noreply.github.com` จะได้ไม่ต้องใช้ที่อยู่อีเมลส่วนตัวในประวัติ commit โดยเฉพาะถ้า repo เป็นสาธารณะ

### ตั้งจังหวะซิงก์

ชื่อด้านล่างเป็นชื่อในปลั๊กอิน ซึ่งเป็นภาษาอังกฤษ ถ้าเวอร์ชันใหม่ย้ายชื่อไป ให้ค้นในช่องค้นการตั้งค่าด้วยคำว่า commit-and-sync และ Pull on startup คำอธิบายในหน้าตั้งค่าบอกว่าช่วงเวลาที่เป็น 0 คือปิด ให้ใส่เลขเอง และเปิด Pull on startup เองเพราะมันเป็นสวิตช์แยก

หน้า Automatic

- Auto commit-and-sync interval (minutes) ใส่ `20` บนคอมพิวเตอร์เครื่องที่คุณกบใช้เขียน แปลว่าทุก 20 นาทีจะ stage แล้ว commit แล้ว pull แล้ว push ถ้าช่วง 20 นาทีนั้นไม่ได้เปิดแอปค้างไว้ พอเปิดครั้งถัดไปปลั๊กอินจะชดเชยให้ ตามหน้า Features
- Auto pull interval (minutes) ใส่ `10` เพื่อดึงโน้ตที่บอทเพิ่งผลัก แม้ยังไม่ถึงรอบ commit
- ถ้ามีช่อง Use separate commit and push intervals ให้ปิดไว้ จะได้ใช้คำว่า commit-and-sync ชุดเดียว

หน้า Sync

- Pull on startup เปิด
- Merge strategy เลือก Merge อย่าเลือก Rebase เพราะมือถือทำ rebase ไม่ได้ ถ้าคอมพิวเตอร์ rebase แล้ว iPad จะตามไม่ทัน
- Merge strategy on conflicts เลือก None (Git default) อย่าเลือก Our changes หรือ Their changes เพราะจะทิ้งโน้ตของอีกฝั่งเงียบ ๆ
- Push on commit-and-sync เปิด
- Pull on commit-and-sync เปิด

หน้า Automatic อีกจุดหนึ่ง

- Auto commit-and-sync glob mode เลือก Include matches
- ช่อง glob ใส่บรรทัดเดียวว่า `vault/**`

รายการ glob มีผลเฉพาะการ stage อัตโนมัติ ไม่ครอบคลุมการ commit ที่กดเอง คำสั่ง Commit-and-sync จะ stage ทุกอย่างที่เปลี่ยน ดังนั้นอย่าแก้ไฟล์คอร์สนอก `vault/` แล้วกดซิงก์ทั้งหมด ไฟล์ `workspace.json` ถูก gitignore อยู่แล้ว จึงไม่ขึ้นไปกับ commit

หน้า Editor

- Show merge conflict resolution อย่าตั้งเป็น Disabled ปล่อย Both editing modes ได้ เวลาไฟล์ชนจะมีปุ่มเลือกในตัวแก้ไข

อย่าแก้หน้า Advanced เอกสารเริ่มต้นของปลั๊กอินบนมือถือก็บอกไม่ให้แตะส่วนนี้

### ทดลองหนึ่งรอบ

1. เปิด Command palette แล้วเลือกคำสั่ง Pull ของ Git ถ้าถามรหัส ให้วางโทเคน
2. สร้างโน้ตทดลองใน `vault/inbox/` หนึ่งประโยค ไม่ต้องมีตัวเลข
3. เลือก Commit-and-sync
4. เปิด repo บนเว็บ GitHub ต้องเห็นไฟล์นั้น
5. ลบโน้ตทดลอง แล้ว Commit-and-sync อีกครั้ง หรือปล่อยไว้แล้วค่อยย้ายไป archive ก็ได้
6. เปิด diff บน GitHub ตรวจว่าไม่มีสตริงโทเคน

ตั้งชื่อผู้เขียนใน Git ของเครื่องนอก Obsidian ได้ถ้าต้องการให้ commit จาก PowerShell ใช้ชื่อเดียวกัน แต่ไม่จำเป็นสำหรับทางปลั๊กอิน

## 3. iPad

ข้อเท็จจริงจากเอกสารของผู้พัฒนาปลั๊กอิน ตรวจวันที่ 10 ธันวาคม 2026

บนมือถือ ปลั๊กอินใช้ isomorphic-git ซึ่งเป็น Git ที่เขียนด้วย JavaScript เพราะปลั๊กอินเรียก Git ที่ติดตั้งในเครื่องของ iPadOS หรือ Android ไม่ได้ ผู้พัฒนาเขียนใน README และในหน้า Getting Started ว่าเวอร์ชันมือถือไม่เสถียรมาก และเขาไม่แนะนำให้ใช้บนมือถือ (<https://github.com/Vinzent03/obsidian-git> และ <https://publish.obsidian.md/git-doc/Getting+Started>)

ในกระทู้ State of the iPad version เมื่อ 15 ธันวาคม 2025 มีคนถามว่าคำเตือนนั้นหมายถึง iPad ด้วยหรือไม่ ผู้พัฒนาตอบว่า iPad ใช้ตัวเดียวกันกับที่ทำให้เกิดปัญหา สเปกเครื่องดีกว่า แต่เขาคาดว่าปัญหาชุดเดียวกันจะเกิด (<https://github.com/Vinzent03/obsidian-git/discussions/999>)

ข้อจำกัดที่เอกสารระบุตรง ๆ

- ล็อกอินแบบ SSH ไม่ได้ ต้องใช้ HTTPS กับ personal access token
- ขนาด repo ถูกจำกัดด้วยหน่วยความจำ ไม่มีตัวเลขเมกะไบต์ตายตัวในเอกสาร
- ใช้ rebase เป็นวิธีรวมสาขาไม่ได้
- ใช้ submodule ไม่ได้
- ใช้ symlink ไม่ได้ เพราะ API ไฟล์ของ Obsidian บนมือถือสร้างและอ่าน symlink ไม่ได้
- สิทธิ์ไฟล์และบิต executable ไม่ถูกเก็บ
- ระหว่าง clone หรือ pull แอปอาจแครช ขึ้น buffer overflow หรือหมุนค้างไม่จบ ผู้พัฒนาบอกว่ามาจากตัว Git บนมือถือ เขาไม่รู้วิธีแก้ และการมาแจ้งบั๊กเพิ่มไม่ได้ทำให้จุดนี้ถูกแก้

ดังนั้นอย่าฝาก iPad กับปลั๊กอิน Git เป็นทางเดียว แม้ repo วันนี้ยังประมาณ 4 MB ก็ตาม ทางที่ใช้ได้จริงคือแอป Working Copy ซึ่งเป็น Git จริงบน iPad ข้อเสียคือการผลักขึ้น GitHub และการผูกโฟลเดอร์กับ Obsidian เป็นฟีเจอร์ Pro

### ทางที่แนะนำ: Working Copy

Working Copy โหลดฟรีจาก App Store (<https://apps.apple.com/us/app/git-client-working-copy/id896694807>) หน้าร้านสหรัฐตอนที่ตรวจ ระบุการปลดล็อก Pro ในราคา 29.99 ดอลลาร์สหรัฐครั้งเดียว ไม่ใช่รายเดือน และมีทดลองฟีเจอร์ Pro 10 วัน ราคาบนร้านไทยเป็นบาทและอาจไม่เท่ากัน ให้ดูตัวเลขใน App Store บน iPad ก่อนซื้อ

คู่มือ Working Copy บอกว่า

- การ push ขึ้น remote ต้องปลดล็อก Pro (<https://workingcopy.app/manual/purchase/>)
- การลิงก์ repo เข้าโฟลเดอร์ของแอปอื่น ซึ่งรวมถึง Obsidian เป็นฟีเจอร์ Pro สำหรับคนที่ซื้อหรืออัปเกรดหลังเดือนกันยายน 2020 เมนูชื่อ Link Repository to Folder อยู่ในเมนูชื่อเรื่องของหน้า Status and Configuration
- Auto-Sync จะ commit, pull และ push ให้เมื่อมีไฟล์เปลี่ยน เป็นฟีเจอร์ Pro เช่นกัน เปิดจากปุ่มเหนือ Remotes ในหน้าสถานะ repo แอปจะขอสิทธิ์ตำแหน่งแบบ Always เพื่อให้ซิงก์ตอน Working Copy ไม่ได้อยู่หน้าจอ และกินแบตเตอรี่เพิ่ม ถ้าไฟล์ชน Auto-Sync จะหยุดรอให้แก้ใน Working Copy
- ถ้าไม่ต้องการเปิดตำแหน่งค้างไว้ ให้ใช้ปุ่ม Sync Now หรือช็อตคัต Sync Repository เป็นครั้ง ๆ แทน Auto-Sync
- แอปอย่าง Obsidian อาจงงถ้าไฟล์ถูกเปลี่ยนขณะ Obsidian เปิดอยู่ หลัง pull ถ้าโน้ตไม่สด ให้สลับออกจากโน้ตนั้นแล้วเปิดใหม่

หน้าเว็บ Working Copy ระบุว่า Auto-Sync ใช้กับโน้ตที่เขียนใน Obsidian ได้ (<https://workingcopy.app/>) รายละเอียดเมนูอยู่ในคู่มือส่วน external repositories (<https://workingcopy.app/manual/external-repos/>)

ทำตามนี้

1. บน iPad ติดตั้ง Obsidian จาก App Store
2. สร้าง vault ชื่อ `second-brain-os` เลือกเก็บในเครื่อง คือ On My iPad อย่าเลือก Store in iCloud เอกสารปลั๊กอิน Git เน้นข้อนี้ เพราะ iCloud กับโฟลเดอร์ `.git` ทำให้เปิดแอปช้าและไฟล์ชนกันคนละชั้น
3. ปิด Obsidian โดยปัดทิ้งจากตัวสลับแอป ไม่ใช่แค่กดปุ่มโฮม
4. ติดตั้ง Working Copy แล้ว clone ด้วย URL `https://github.com/kobtomcat/second-brain-os.git` ล็อกอิน GitHub ในแอปได้ หรือใส่ชื่อผู้ใช้แล้ววางโทเคนในช่องรหัสผ่าน อย่าพิมพ์โทเคนลงโน้ต
5. เปิดหน้า Status and Configuration ของ repo ที่ clone แล้วเลือก Link Repository to Folder จากเมนูชื่อเรื่อง ชี้ไปที่โฟลเดอร์ vault ของ Obsidian ใต้ On My iPad, Obsidian, `second-brain-os`
6. เปิด Obsidian ต้องเห็น `vault/README.md` และโฟลเดอร์โปรเจกต์ ถ้าโฟลเดอร์ยังว่าง ให้ปิดทั้งสองแอป แล้วเปิด Working Copy ตรวจว่ารอบลิงก์สำเร็จ ทางสำรองตามเอกสารปลั๊กอินคือใช้แอป Files คัดลอกเนื้อ repo จาก Working Copy ไปวางในโฟลเดอร์ vault ของ Obsidian แล้วลิงก์ใหม่
7. บน iPad อย่าติดตั้งปลั๊กอิน Git ของ Obsidian คู่กับ Auto-Sync ของ Working Copy สองตัวจะ commit คนละจังหวะแล้วชนกัน
8. ถ้าจะแก้โน้ตบน iPad แล้วให้คอมพิวเตอร์เห็น ต้อง push ได้ จึงต้องใช้ Pro อย่างน้อยช่วงทดลอง 10 วัน ถ้า iPad ใช้อ่านอย่างเดียว การ pull ใน Working Copy ก็พอ แต่การลิงก์โฟลเดอร์ให้ Obsidian เปิดไฟล์ชุดเดียวกันยังเป็นฟีเจอร์ Pro ตามคู่มือ

ข้อแลกเปลี่ยนเมื่อเทียบกับปลั๊กอินใน Obsidian: ต้องมีแอปที่สอง และฟีเจอร์ที่ซิงก์ได้จริงเป็นของ Pro แต่ Git เป็นตัวจริงของแอป ไม่ใช่ isomorphic-git จึงไม่ติดเพดานหน่วยความจำแบบที่ผู้พัฒนาปลั๊กอินเตือนไว้ การแก้ไฟล์ชนทำใน Working Copy ซึ่งมีเครื่องมือ Resolve

### ถ้าจะลองปลั๊กอิน Git บน iPad อยู่ดี

ลองได้เพราะ repo วันนี้ยังเล็ก แต่ให้ถือว่าเป็นการทดลอง ไม่ใช่ทางหลัก ถ้า clone แครชหรือหมุนไม่จบ ให้หยุด แล้วไปทาง Working Copy อย่ารอแพตช์

เอกสาร Getting Started ส่วนมือถือสั่งไว้ดังนี้

1. ให้คอมพิวเตอร์ push งานค้างให้หมดก่อน
2. ติดตั้ง Obsidian แล้วสร้าง vault ว่าง อย่าเก็บใน iCloud
3. เปิด community plugins ติดตั้ง Git แล้ว Enable
4. ที่ Options ของ Git หน้า Identity ใส่ Username on your Git server เป็นชื่อผู้ใช้ GitHub ช่อง Git server password or access token ให้สร้างหรือเลือก secret โทเคนอยู่ในการเก็บความลับของ Obsidian บนเครื่องนี้ ไม่อยู่ใน repo
5. อย่าแตะ Advanced
6. เปิด Command palette เลือก Clone an existing remote repo ใส่ `https://github.com/kobtomcat/second-brain-os.git` ให้มี `.git` ท้าย URL ห้ามใส่ URL หน้าเว็บธรรมดา
7. รอจนมีข้อความให้ Restart Obsidian อย่าปิดกลางคัน
8. ใส่ Repository author name และ email ในหน้า Identity เพราะบนมือถือไม่มีชื่อจาก Git ทั้งเครื่องให้ fallback
9. ใช้ Merge อย่าใช้ rebase และอย่าใช้ SSH
10. เปิด Pull on startup และ Auto pull interval ที่ 10 นาที ตั้ง Auto commit-and-sync interval เป็น 0 บน iPad แล้วกด commit เองเมื่อแก้เสร็จ จะได้ไม่ชนกับรอบ 20 นาทีของคอมพิวเตอร์
11. ถ้า pull ช้า เอกสาร README ของปลั๊กอินแนะนำให้ stage เฉพาะไฟล์ที่แก้ และตั้ง automatic commit glob เป็น Include matches โดยเว้นรายการว่าง การ commit อัตโนมัติจะได้ใช้เฉพาะไฟล์ที่ stage

ปุ่มแก้ไฟล์ชนในตัวแก้ไขใช้ได้เมื่อ Show merge conflict resolution ไม่ได้ปิด รายละเอียดอยู่ในหัวข้อแก้ไฟล์ชนด้านล่าง

## 4. Android

มือถือ Android ใช้ isomorphic-git ชุดเดียวกับ iPad ข้อจำกัดเรื่อง SSH, rebase, submodule, symlink, หน่วยความจำ และการ clone ที่อาจแครชหรือค้าง เป็นชุดเดียวกัน เอกสาร Getting Started พูดถึง Android กับ iOS พร้อมกัน

ผู้พัฒนาปลั๊กอินชี้ทางเลือกชื่อ GitSync ซึ่งเป็นแอปคนละตัว ใช้ได้ทั้ง Android และ iOS ไม่ได้เป็นส่วนหนึ่งของปลั๊กอิน (<https://github.com/ViscousPot/GitSync>) เขายังชี้บทสอนตั้งค่าไว้ที่ <https://viscouspotenti.al/posts/gitsync-all-devices-tutorial>

หลักที่เหมือน iPad: ใช้ HTTPS กับ fine-grained token เก็บโทเคนในแอปที่ซิงก์ อย่าเขียนลงโน้ต อย่าซิงก์โฟลเดอร์เดียวกันกับ Google Drive หรือคลาวด์อีกชั้นพร้อมกับ Git และใช้ merge

## 5. แก้ไฟล์ชน

ไฟล์ชนเกิดเมื่อสองฝั่งแก้บรรทัดเดียวกันแล้ว pull ไม่รู้จะเก็บฝั่งไหน โน้ตรายวันที่บอทเติมท้ายอย่างเดียวชนน้อยกว่าการเขียนทับทั้งไฟล์ ถ้าชน มักชนตรงท้ายไฟล์

ใน Obsidian Git เมื่อเปิดไฟล์ที่ชน ตัวแก้ไขจะไฮไลต์และมีปุ่มเก็บฝั่งในเครื่อง ฝั่งที่ดึงมา ทั้งสองฝั่ง หรือฉบับร่วมก่อนแยก ถ้าเห็นปุ่ม ให้กดเก็บทั้งสองฝั่งสำหรับโน้ตรายวัน แล้วลบข้อความที่ซ้ำจริง ๆ ด้วยมือ จากนั้น Commit-and-sync

ถ้าเห็นเครื่องหมายในโหมด source

```text
<<<<<<<
ข้อความในเครื่อง
=======
ข้อความจาก GitHub
>>>>>>>
```

ให้จัดข้อความที่อยากเก็บไว้ ลบสามบรรทัดเครื่องหมาย บันทึก แล้ว commit การรวมนี้ ห้ามปล่อยเครื่องหมายค้างในไฟล์

อย่าเปิด Merge strategy on conflicts เป็น Our changes หรือ Their changes เพื่อให้จบเร็ว เพราะโน้ตของบอทหรือของคุณกบจะหายโดยไม่มีปุ่มให้เลือก

ใน Working Copy ใช้เครื่องมือ Resolve ตามคู่มือแอป Auto-Sync จะไม่ผลักข้ามไฟล์ที่ยังชน

ห้าม `git push --force` ไปที่ `main` การบังคับผลักทับประวัติที่บอทคนอื่นใช้อยู่

ถ้าชนจนแก้ในแอปไม่ไหว ให้ไปที่คอมพิวเตอร์ เปิด PowerShell ในโฟลเดอร์ repo รัน `git status` แก้ไฟล์ที่มันบอกว่า both modified แล้ว commit และ push จากนั้นบน iPad ให้ pull รอบใหม่

## 6. ถ้า iPad ยังรับ repo นี้ไม่ไหว

วันนี้ยังไม่แยก repo เพราะมีที่เดียว บอทและเครื่องคุณกบจึงไม่หลงคนละสำเนา ถ้า Working Copy ก็ช้า หรือปลั๊กอินแครชทุกครั้งที่ pull ให้แยกสมุดโน้ตไป repo ใหม่ที่มีแค่โฟลเดอร์ `vault/`

ข้อดีของ repo แยก: iPad clone เฉพาะโน้ต ประวัติสั้น โอกาสที่ปลั๊กอิน Git จะรอดมีมากกว่า
ข้อเสีย: บอทต้องได้รับคำสั่งให้เขียน repo โน้ต ไม่ใช่ repo คอร์สนี้ คอมพิวเตอร์ต้อง pull สองที่ ถ้าลืมจะคนละเวอร์ชัน และคอร์สกับโน้ตไม่ได้อยู่ใน vault เดียวกัน

ยังไม่ต้องแยกจนกว่าทาง Working Copy จะใช้ไม่ได้จริง

## ตรวจว่าชุดนี้พร้อม

- คอมพิวเตอร์เปิดราก repo เป็น vault แล้วเห็น `vault/README.md`
- โน้ตทดลองโผล่บน GitHub และ diff ไม่มีโทเคน
- ปุ่มโน้ตรายวันสร้างไฟล์ใน `vault/daily/` ตามวันที่ไทย
- iPad เปิดโน้ตชุดเดียวกันได้โดยไม่เก็บ vault ใน iCloud
- มีโทเคนอย่างน้อยหนึ่งใบที่เพิกถอนได้ และไม่มีสำเนาโทเคนใน repo

กติกาที่บอทต้องทำตามอยู่ที่ [BOT_RULES.md](BOT_RULES.md)

## แหล่งที่ใช้อ้างในคู่มือนี้

- Techanit Liptawat, โพสต์ 20 พฤศจิกายน 2026, <https://x.com/Te_te_krub/status/2123760931557748881>
- Vinzent03, README ของ obsidian-git, <https://github.com/Vinzent03/obsidian-git>
- Vinzent03, Getting Started, <https://github.com/Vinzent03/obsidian-git/blob/master/docs/Getting+Started.md> และสำเนาที่เผยแพร่ <https://publish.obsidian.md/git-doc/Getting+Started>
- Vinzent03, Authentication, <https://publish.obsidian.md/git-doc/Authentication>
- Vinzent03, หน้า Features เรื่อง commit-and-sync อัตโนมัติ, <https://publish.obsidian.md/git-doc/Features>
- กระทู้ State of the iPad version, 15 ธันวาคม 2025, <https://github.com/Vinzent03/obsidian-git/discussions/999>
- GitHub Docs, Managing your personal access tokens, <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens>
- Working Copy, หน้าแรกและคู่มือ, <https://workingcopy.app/>, <https://workingcopy.app/manual/external-repos/>, <https://workingcopy.app/manual/purchase/>
- App Store, Git client - Working Copy, <https://apps.apple.com/us/app/git-client-working-copy/id896694807>
- GitSync, <https://github.com/ViscousPot/GitSync>
