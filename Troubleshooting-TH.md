# แก้ปัญหา (Troubleshooting)

> **English:** [Troubleshooting](Troubleshooting)

## Claude ไม่เข้าสู่โครงสร้างทีม

Claude ตอบปกติโดยไม่พูดถึงทีมหรือ RoundTable

**แก้ไข:** ตรวจสอบว่า `.claude/CLAUDE.md` อยู่ที่ root ของโปรเจค เปิด Claude Code จากโฟลเดอร์นั้น

## "Unit Undefined" ขึ้นซ้ำๆ

Claude แสดงหน้าเลือกทีมตลอด

**แก้ไข:** ใช้ persona switch skill: `/Overseer`, `/Monolith` เป็นต้น

## Claude หลุด persona หลัง /compact

Claude กลับเป็นพฤติกรรมปกติหลังบีบอัด context

**แก้ไข:** รัน `/compact-resume`

## /template-check เชื่อมต่อ remote ไม่ได้

**แก้ไข:** ตรวจสอบอินเทอร์เน็ต ตรวจ URL ใน `.claude/skills/template-check/SKILL.md`

## ไฟล์ RoundTable log ใหญ่เกินไป

**แก้ไข:** Rotation Policy จัดการอัตโนมัติที่ ~400 บรรทัด ถ้าไม่หมุนเอง ให้บอก Claude ว่า "Start a new RoundTable volume"

## Skills ไม่ทำงาน

**แก้ไข:** ตรวจว่า `.claude/skills/[ชื่อ]/SKILL.md` มีอยู่จริงและไม่ว่างเปล่า Restart Claude Code

## ยังแก้ไม่ได้?

- [แจ้ง Bug](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/issues/new?template=bug_report.md)
- [เริ่ม Discussion](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/discussions)
