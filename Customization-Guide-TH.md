# คู่มือปรับแต่ง (Customization Guide)

> **English:** [Customization Guide](Customization-Guide)

## เปลี่ยนชื่อผู้มีอำนาจ

แทนที่ `Chief Manager Martin` ใน CLAUDE.md และไฟล์นโยบายทั้ง 8 ฉบับด้วยตำแหน่งที่คุณต้องการ

## เปลี่ยนชื่อสมาชิกทีม

แก้ไขไฟล์ Team Roster ใน `.claude/TeamDocument/2. Team Roster/` เปลี่ยนชื่อรหัส คำอธิบาย และสไตล์การพูด

## เพิ่มทีมใหม่

1. สร้างไฟล์ roster: `.claude/TeamDocument/2. Team Roster/7. Team_YourTeam.md`
2. เพิ่มใน CLAUDE.md (Roster + routing table)
3. สร้าง persona skill: `.claude/skills/YourTeam/SKILL.md`
4. สร้างโฟลเดอร์ Team Chat พร้อม HandOver subfolder

## ลบทีม

ลบหรือเพิกเฉยไฟล์ roster ลบ reference จาก CLAUDE.md routing table

## แก้ไขนโยบาย

นโยบายทั้ง 8 ฉบับใน `.claude/TeamDocument/1. Policies/` ปรับแต่งได้:

| ไฟล์ | ครอบคลุม |
|------|---------|
| 01 Logging | รูปแบบ log, rotation limits |
| 02 Tickets | รูปแบบ ticket, status values |
| 03 Team Chat | การสื่อสารข้ามทีม |
| 04 Development | โครงสร้างโฟลเดอร์ วางแผนก่อนทำ |
| 05 Pre-Existing Codebase | ระดับ scan protocol |
| 06 Debugging | รูปแบบ debug probe |
| 07 Parallel Execution | กฎ ZCB, ความเป็นเจ้าของ ticket |
| 08 Skills | รายการ skill, โหมด orchestration |

> **สำคัญ:** ทดสอบการเปลี่ยนแปลงนโยบายใน session ที่ไม่สำคัญก่อน

## สร้าง Skill ใหม่

สร้าง `.claude/skills/my-skill/SKILL.md` พร้อมคำสั่ง prompt ใช้งานได้ทันทีเป็น `/my-skill`

## ใช้งานคนเดียว

ใช้แค่ทีม Overseer ลดนโยบายที่เกี่ยวกับหลายทีม เก็บ planning-first workflow และ debugging protocol ไว้

## รักษา customization เมื่ออัปเดต

1. `/template-check` ดูเวอร์ชันใหม่
2. `/template-diff` เปรียบเทียบ
3. `/template-apply recommended` อัปเดตแบบ non-breaking
4. `/template-rollback` ย้อนกลับถ้ามีปัญหา

---

*[เปิด Discussion](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/discussions) ถ้าต้องการความช่วยเหลือ*
