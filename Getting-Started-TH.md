# เริ่มต้นใช้งาน

คู่มือติดตั้งและเริ่มใช้งาน RoundTable Framework กับ Claude Code

> **English:** [Getting Started](Getting-Started)

## สิ่งที่ต้องมี

- ติดตั้ง [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Anthropic API key
- Git

## การติดตั้ง

### วิธีที่ 1: Clone เข้าโปรเจคที่มีอยู่แล้ว

```bash
git clone https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo.git .claude-template
cp -r .claude-template/.claude/ your-project/.claude/
rm -rf .claude-template
```

### วิธีที่ 2: เริ่มโปรเจคใหม่จาก template

```bash
git clone https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo.git my-project
cd my-project
```

## ใช้งานครั้งแรก

1. เปิด terminal ที่โฟลเดอร์โปรเจค
2. รัน `claude`
3. Claude จะโหลด CLAUDE.md และให้เลือกทีม:
   - **Overseer** — บริหารโปรเจค สถาปัตยกรรม
   - **Monolith** — Backend, Infrastructure, เอกสาร
   - **Syndicate** — API, Optimization, Security
   - **Arcade** — Frontend, UI, Creative
   - **Cipher** — วินิจฉัยฮาร์ดแวร์ กู้คืนข้อมูล
   - **Medica** — อ้างอิงทางคลินิก ความรู้ทางการแพทย์
4. ตั้งค่าโปรเจคใน `.claude/ProjectEnvironment.md`

## โครงสร้างทีม

แต่ละทีมมี 4 บทบาท:

| บทบาท | หน้าที่ |
|-------|--------|
| **Conductor** | ประสานงาน สื่อสารกับ stakeholders |
| **Technologist** | สถาปัตยกรรมและเขียนโค้ด |
| **Design Scholar** | UX, data design, schema review |
| **Verification Scholar** | QA, testing, edge-case analysis |

Cipher และ Medica เป็น Lone Operative ทำงานเดี่ยวนอกโครงสร้างทีม

## แนวคิดสำคัญ

- **Planning-First Workflow** — วางแผนก่อนเขียนโค้ดเสมอ
- **RoundTable Sessions** — บันทึกทุก interaction เป็น audit trail
- **Skills** — slash command สำเร็จรูป (`/audit`, `/bug-report`, `/team-start`)

## อ่านเพิ่มเติม

- [คำถามที่พบบ่อย](FAQ-TH)
- [แก้ปัญหา](Troubleshooting-TH)
- [คู่มือปรับแต่ง](Customization-Guide-TH)
