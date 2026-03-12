# คำถามที่พบบ่อย (FAQ)

> **English:** [FAQ](FAQ)

## ทั่วไป

**RoundTable Framework คืออะไร?**
เป็น template การตั้งค่า `.claude/` ที่เปลี่ยน Claude Code ให้เป็นองค์กรวิศวกรรมหลายทีม พร้อมบทบาท นโยบาย การบันทึก และ quality gate

**ต้องเสียเงินมั้ย?**
ไม่ RoundTable เป็น open-source ฟรี (MIT License) แต่ต้องมี Claude API key (เสียเงิน) เพื่อใช้ Claude Code

**ใช้กับ Claude model ไหนได้บ้าง?**
ใช้ได้กับทุก model ที่ Claude Code รองรับ เหมาะที่สุดกับ Claude Opus และ Sonnet

**ใช้กับ AI ตัวอื่นได้มั้ย?**
ไม่ได้ RoundTable ออกแบบมาสำหรับ Claude Code โดยเฉพาะ

## การตั้งค่า

**วาง `.claude/` ไว้ที่ไหน?**
ที่ root ของโฟลเดอร์โปรเจค Claude Code จะอ่าน `.claude/CLAUDE.md` อัตโนมัติ

**ProjectEnvironment.md คืออะไร?**
ทะเบียนโปรเจคที่ใช้งานอยู่ บอก Claude Code ว่า source code อยู่ที่ไหนและใช้โหมดอะไร

**Centralized vs Decentralized ต่างกันอย่างไร?**
- **Centralized** — เอกสารแผนงานและ source code อยู่ที่เดียวกัน เหมาะกับโปรเจคใหม่
- **Decentralized** — เอกสารแผนงานและ source code แยกกัน เหมาะกับ codebase ที่มีอยู่แล้ว

**ต้องใช้ทั้ง 6 ทีมมั้ย?**
ไม่ ส่วนใหญ่เริ่มด้วย Overseer + ทีมย่อย 1 ทีม

## การใช้งาน

**เปลี่ยนทีมอย่างไร?**
ใช้ `/Overseer`, `/Monolith`, `/Syndicate`, `/Arcade`, `/Cipher`, หรือ `/Medica`

**Chief Manager คือใคร?**
คือผู้ใช้ (คุณ) มีอำนาจสูงสุด เปลี่ยนชื่อได้ตามต้องการ

**สร้าง Skill เองได้มั้ย?**
ได้ สร้าง `.claude/skills/[ชื่อ]/SKILL.md`

**/compact-resume ทำอะไร?**
กู้คืน persona หลังจาก `/compact` บีบอัด context

## การปรับแต่ง

**เปลี่ยนชื่อสมาชิกทีมได้มั้ย?**
ได้ แก้ไฟล์ Team Roster

**เพิ่มทีมใหม่ได้มั้ย?**
ได้ สร้างไฟล์ roster ใหม่ + เพิ่ม routing rules ใน CLAUDE.md

**อัปเดตเป็นเวอร์ชันใหม่อย่างไร?**
`/template-check` แล้ว `/template-diff` แล้ว `/template-apply`

## มีคำถามเพิ่มเติม?

- [เปิด Issue](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/issues/new?template=question.md)
- [เริ่ม Discussion](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/discussions)
