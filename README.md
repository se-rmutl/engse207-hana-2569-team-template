# ENGSE207 · S3-T?? · ชื่อทีม

> repo ของทีม **SEC 3 (เรียนเสาร์–อาทิตย์ 6 วัน)** รายวิชา ENGSE207 สถาปัตยกรรมซอฟต์แวร์ ภาคการศึกษาที่ 2/2569
> หลังได้รหัสทีม แก้บรรทัดแรกเป็นรหัสทีมและชื่อทีม เช่น `# ENGSE207 · S3-T01 · linecheck` แล้วเติมตารางข้อมูลทีม ระบบตรวจว่า README มีรหัสทีม

## ข้อมูลทีม

| | |
|---|---|
| รหัสทีม | S3-T?? · ดูจากอีเมลแชร์ไฟล์ "ENGSE207 2/2569 · สถานะทีม S3-Txx" ที่ทุกคนได้รับหลังลงทะเบียน |
| ชื่อทีม | ชื่อภาษาอังกฤษเดียวกับในชื่อ repo |
| ระบบโรงงานที่ใช้เป็นโจทย์ | _ชื่อระบบจำลอง เช่น ระบบรายงานของเสียประจำกะ (ไม่ใช่ชื่อระบบจริงของบริษัท และไม่ใช่ระบบเบิกอะไหล่ที่ใช้ฝึกในแล็บ)_ |
| ไฟล์สถานะทีม | _วางลิงก์ไฟล์จากอีเมลแชร์ไฟล์_ (กำหนดส่ง สถานะการส่ง คะแนนทีม) |
| แก้ไขคำตอบแบบลงทะเบียน | _วางลิงก์ "แก้ไขคำตอบ" จากหน้าหลังส่งฟอร์ม_ ใช้เมื่อต้องแก้ข้อมูลทีม ไม่ต้องกรอกใหม่ |
| สมาชิก บทบาท และกติกาทีม | [docs/team-charter.md](docs/team-charter.md) |
| หน้าวิชา SEC 3 (ตารางเรียน กำหนดส่ง สื่อ) | <https://se-rmutl.github.io/engse207-hana-2569/> |

> repo นี้เป็น private ลิงก์ไฟล์สถานะทีมและลิงก์แก้ไขคำตอบเห็นเฉพาะคนในทีมกับผู้สอน อย่าคัดลอกไปไว้ที่สาธารณะ

---

## เรียนอะไร ทำอะไร ใน 6 วัน

ใช้ **ระบบเบิกอะไหล่** (ระบบตัวอย่างที่รันได้จริง) เป็นสนามฝึกมือ แล้วนำวิธีคิดเดียวกันไปเขียน **Architecture Brief ของระบบในโรงงาน** ที่ทีมเลือก (ARCH-01 ถึง ARCH-06)
วันเรียนจริงและกำหนดส่งล่าสุดดูที่[หน้าวิชา SEC 3](https://se-rmutl.github.io/engse207-hana-2569/#schedule) เป็นหลัก

| วัน | เรื่อง | ระบบเบิกอะไหล่ (แล็บ) | Architecture Brief ของระบบโรงงาน |
|---|---|---|---|
| วันที่ 1 · ส. 19 ธ.ค. | มองระบบเป็นสถาปัตยกรรม | v1 Monolith · ลงมือเอง (ที่ราก repo) | เลือกระบบ · ARCH-01 ร่าง |
| วันที่ 2 · อา. 20 ธ.ค. | คุณภาพของระบบ และการแบ่งชั้น | v1 → v2 Layered · ลงมือเอง | ARCH-01 ฉบับเต็ม (QS 3 ข้อ) |
| วันที่ 3 · ส. 26 ธ.ค. | แยก tier และเขียนแบบด้วย C4 | v3 N-Tier · ลงมือเอง | เริ่ม ARCH-02 แผนภาพ |
| วันที่ 4 · อา. 27 ธ.ค. | สอบกลางภาค · ตัดสินใจด้วย ADR · Cloud | v4 · ผู้สอนสาธิต | ARCH-02 ร่าง · ADR-001 · tag `d4-a5a` |
| วันที่ 5 · ส. 2 ม.ค. | แยกบริการ และ Event-Driven | v5 → v6 · ผู้สอนสาธิต | ADR-002 |
| วันที่ 6 · อา. 3 ม.ค. | ประเมินจากสถานการณ์ · นำเสนอ · สอบปลายภาค | วัดก่อน–หลังปรับหนึ่งจุด · ผู้สอนสาธิต | ARCH-05 · สไลด์ · ARCH-06 |

เล่มรวม (ARCH-06 · A9 reflection · tag `final-submit`) ส่งภายใน **อา. 10 ม.ค. 2570 เวลา 23:59** (7 วันหลังวันที่ 6)

## วันที่ 1 · เริ่มต้น

### ตัวแทนทีมทำ (ช่วงเช้า)

ขั้นตอนเต็มพร้อมภาพอยู่ที่ <https://se-rmutl.github.io/engse207-hana-2569/#register>

1. **ตั้งชื่อ repo** `engse207-2569-s3-<ชื่อทีม>` ตัวพิมพ์เล็ก เช่น `engse207-2569-s3-linecheck` เลือก **Private**
2. **เพิ่มผู้มีสิทธิ์** Settings > Collaborators > Add people เพิ่ม `tkeatkaew` และเพื่อนในทีมทุกคน (เพื่อนต้องกดรับคำเชิญในอีเมล)
3. **กรอกแบบลงทะเบียนทีม** วางลิงก์ของ repo นี้ แล้วเก็บลิงก์ "แก้ไขคำตอบ" ในหน้าหลังส่ง
4. **แก้ README นี้** บรรทัดแรกเป็นรหัสทีมและชื่อทีม เติมตารางข้อมูลทีม แล้ว commit

### ทั้งทีม (ช่วงบ่าย) · นำโค้ดระบบเบิกอะไหล่ v1 เข้า repo (P01)

clone repo ทีมลงเครื่อง เปิด Docker Desktop แล้วพิมพ์ที่โฟลเดอร์ repo (Windows ใช้เทอร์มินัล Ubuntu/WSL 2 · macOS ใช้ Terminal)

```bash
curl -fsSL https://github.com/se-rmutl/engse207-taskboard-bootcamp/archive/refs/tags/v1-monolith.tar.gz \
  | tar -xz --strip-components=1 --exclude='*/README.md' --exclude='*/.gitignore'
docker compose up -d --build       # ครั้งแรกใช้เวลา 2–5 นาที
docker compose ps                  # ต้องเห็น app และ db สถานะ running
```

เปิด <http://localhost:3000> ต้องเห็นบอร์ดใบเบิก 3 คอลัมน์และตารางคลังอะไหล่ แล้ว commit **ก่อนแก้โค้ดใด ๆ** (ระบบตรวจว่าไฟล์บน `main` ตรงกับต้นฉบับ v1 · วันที่ 1 ลองแก้ได้ใน branch ทิ้ง แต่ไม่ commit)

```bash
git add docker-compose.yml .env.example .taskboard .gitattributes RUN.md app db
git commit -m "d1: นำระบบเบิกอะไหล่ v1 จาก repo กลาง (ยังไม่แก้โค้ด)"
git push
```

`RUN.md` ที่มากับโค้ดบอกวิธีรันและแผนที่โค้ดของ v1

### ทุกคน ก่อนจบวันที่ 1

- คัดลอก [`templates/team-charter.md`](templates/team-charter.md) เป็น `docs/team-charter.md` เติมร่วมกัน (ส่งก่อนเริ่มวันที่ 2)
- แต่ละคนสร้าง `individual/A9-log-<รหัส>.md` จาก [`templates/A9-log.md`](templates/A9-log.md) แล้วเพิ่มแถวของวันที่ 1

## repo กลาง กับ repo ทีม

| | repo กลาง [`se-rmutl/engse207-taskboard-bootcamp`](https://github.com/se-rmutl/engse207-taskboard-bootcamp) | repo ทีม (repo นี้) |
|---|---|---|
| เป็นของ | ผู้สอน (public · อ่านอย่างเดียว) | ทีม (private) |
| มีอะไร | starter ของระบบเบิกอะไหล่ หนึ่ง branch ต่อหนึ่งวันเรียน (`d1` `d2` `d3` …) | โค้ดระบบเบิกอะไหล่ของทีม v1–v3 · Architecture Brief ของระบบโรงงาน · บันทึกแล็บ · งานรายคน |
| ใช้ทำอะไร | อ่านตัวอย่าง และทดลองเองบนเครื่อง (ไม่ต้องส่ง) | ทำงานกลุ่ม และส่งงานทุกชิ้น |

**ทดลองเองบนเครื่อง** (ไม่ต้องส่ง)

```bash
git clone https://github.com/se-rmutl/engse207-taskboard-bootcamp.git
cd engse207-taskboard-bootcamp
git switch d2                      # เลือกวันที่ต้องการ
docker compose up -d --build
```

แก้หรือทำพังได้ตามสบาย คืนสภาพด้วย `git restore .` · ถ้าระบบใน repo ทีมรันอยู่ ให้ `docker compose down` ฝั่งนั้นก่อน (port ชนกัน)
**ห้ามคัดลอกทั้ง repo กลางมาทับ repo ทีม** เพราะจะทับ README และไฟล์ของทีม

## โค้ดระบบเบิกอะไหล่ของทีม (ARCH-04)

เก็บ **หนึ่งโฟลเดอร์ต่อหนึ่งสถาปัตยกรรม** ของเดิมไม่ถูกทับ ทีมจึงเปิดเทียบ v1 v2 v3 กันได้

| โฟลเดอร์ | วัน | สถาปัตยกรรม | starter |
|---|---|---|---|
| ราก repo → `v1-monolith/` | วันที่ 1 (ที่ราก) · ย้ายเข้าโฟลเดอร์ในวันที่ 2 | Monolith (app + db) | `d1` |
| `v2-layered/` | วันที่ 2 | Layered (route → service → repository) | `d2` |
| `v3-ntier/` | วันที่ 3 | Client–Server / N-Tier (web + api + db) | `d3` |
| ไม่มีใน repo ทีม | วันที่ 4–6 | Cloud · แยกบริการ · Event-Driven | `d4` `d5-split` `d5-event` `d6` ผู้สอนสาธิต ทุกคนทายผลก่อนแล้วดูผลจริงด้วยกัน |

รับรุ่นใหม่ด้วยคำสั่ง `take.sh` (commit งานที่ค้างก่อน) คำสั่งของวันที่ 2 ย้ายของ v1 ที่รากเข้า `v1-monolith/` ให้เอง ประวัติ commit ไม่หาย ไม่ต้องย้ายเอง แล้ว commit ให้ ทีมแค่ `git push`

```bash
B=https://raw.githubusercontent.com/se-rmutl/engse207-taskboard-bootcamp/main/tools/take.sh
curl -fsSL $B | bash -s d2               # วันที่ 2: ย้าย v1 เข้า v1-monolith/ แล้วสร้าง v2-layered/
curl -fsSL $B | bash -s d3               # วันที่ 3: สร้าง v3-ntier/
curl -fsSL $B | bash -s -- --reset d2    # กู้คืน: เขียนทับ v2-layered/ ด้วย starter (ถามยืนยันก่อน)
```

แต่ละโฟลเดอร์รันแยกกัน และมี `RUN.md` บอก port กับคำสั่งของรุ่นนั้น รันทีละรุ่น (`docker compose down` รุ่นเก่าก่อน)

```bash
cd v2-layered
docker compose up -d --build
```

**ติด tag ทุกวันที่จบแล็บ** (แนะนำ) ย้อนดูหรือเทียบได้ภายหลัง

```bash
git tag d2 && git push origin d2
git diff d1 d2 --stat              # วันนี้ทีมเปลี่ยนอะไรไป
```

## ส่งงานอย่างไร

ส่งโดย **push ไฟล์ตาม path ด้านล่างเข้า branch `main`** ระบบอ่าน repo ทุกชั่วโมง แล้วบอกในไฟล์สถานะทีมว่าไฟล์ของแต่ละงานอยู่ถูกที่หรือยัง ระบบไม่ได้ตรวจคุณภาพของเนื้อหา ผู้สอนให้คะแนนแยก

- ชื่อไฟล์และโฟลเดอร์ต้องตรงทุกตัวอักษร ไฟล์ที่อยู่ใน branch อื่นยังไม่นับจนกว่าจะ merge
- แม่แบบอยู่ใน [`templates/`](templates/) **คัดลอก**ไปไว้ตาม path แล้วแก้ ไม่ต้องแก้ในโฟลเดอร์ templates
- `<รหัส>` คือรหัสนักศึกษาเต็มแบบมีขีดของเจ้าของไฟล์ เช่น `individual/A1a-68543210000-0.md`
- งานที่ใช้ tag ต้อง push tag ขึ้น GitHub ด้วย เช่น `git tag d4-a5a && git push origin d4-a5a`

| ส่ง | ไฟล์หรือ tag ใน repo | งาน |
|---|---|---|
| ภายในวันที่ 1 เวลา 20:00 | `README.md` บรรทัดแรกมีรหัสทีม | REG |
| ภายในวันที่ 1 เวลา 20:00 | `docker-compose.yml` · `app/` · `db/` ที่ราก ตรงกับต้นฉบับ v1 (ไม่ commit การแก้) | P01 |
| ก่อนเริ่มวันที่ 2 | `docs/team-charter.md` | D02 |
| ก่อนเริ่มวันที่ 2 | `docs/labs/d1.md` | L1 |
| ก่อนเริ่มวันที่ 2 | `docs/arch-01-context.md` ร่าง | D03 |
| ในห้องวันที่ 2 | `individual/A1a-<รหัส>.md` | A1a |
| ก่อนเริ่มวันที่ 3 | `docs/labs/d2.md` | L2 |
| ก่อนเริ่มวันที่ 3 | `docs/arch-01-context.md` ฉบับเต็ม (QS 3 ข้อ) | D04 |
| ก่อนเริ่มวันที่ 3 | `individual/practice-<รหัส>.md` (ไม่คิดคะแนน) | IP1 |
| ในห้องวันที่ 3 | `individual/A1b-<รหัส>.md` | A1b |
| ก่อนเริ่มวันที่ 4 | `docs/labs/d3.md` | L3 |
| ในห้องวันที่ 4 | `individual/A2a-<รหัส>.md` | A2a |
| ภายในวันที่ 4 เวลา 23:59 | `docs/arch-02-diagrams/` ร่าง (.drawio และภาพ) | D05 |
| ภายในวันที่ 4 เวลา 23:59 | `docs/arch-03-adr/ADR-001-….md` | D06 |
| ภายในวันที่ 4 เวลา 23:59 | tag `d4-a5a` (ARCH-01 ถึง 03 รอบแรก) | A5a |
| ก่อนเริ่มวันที่ 5 | ARCH-02 และ ADR-001 ปรับเฉพาะจุดที่ได้รับคำแนะนำ | D07 |
| ภายในวันที่ 5 เวลา 23:59 | `docs/arch-03-adr/ADR-002-….md` (เขียนในห้องวันที่ 5) | D08 |
| วันที่ 6 ก่อน 13:00 | `docs/presentation/slides.pdf` | A8 |
| ในห้องวันที่ 6 | `individual/A2b-<รหัส>.md` | A2b |
| ภายในวันที่ 6 เวลา 20:00 | `docs/arch-05-evaluation.md` | A7 |
| ภายใน 10 ม.ค. 2570 เวลา 23:59 | `docs/arch-06-handover.md` | H06 |
| ภายใน 10 ม.ค. 2570 เวลา 23:59 | `individual/A9-reflection-<รหัส>.md` | A9 |
| ภายใน 10 ม.ค. 2570 เวลา 23:59 | tag `final-submit` (เล่มรวม ARCH-02 ARCH-03 และบันทึกแล็บ d1–d3) | A5b · A6 |
| เพิ่มทุกวันเรียน ตั้งแต่วันที่ 1 | `individual/A9-log-<รหัส>.md` | A9L |

ทุกแม่แบบตั้งใจให้สั้น เติมเป็นข้อความสั้นหรือตารางได้ ไม่ต้องเขียนยาว ช่องที่มีคำว่า "ถ้ามี" ข้ามได้

| แม่แบบ | คัดลอกไปเป็น | เริ่มเมื่อไร |
|---|---|---|
| [team-charter.md](templates/team-charter.md) | `docs/team-charter.md` | วันที่ 1 |
| [lab-note.md](templates/lab-note.md) | `docs/labs/d1.md` · `d2.md` · `d3.md` | วันที่ 1–3 |
| [arch-01-context.md](templates/arch-01-context.md) | `docs/arch-01-context.md` | วันที่ 1 |
| [arch-02-diagrams.md](templates/arch-02-diagrams.md) | `docs/arch-02-diagrams/README.md` (คู่กับไฟล์ .drawio และภาพ) | วันที่ 3 |
| [adr.md](templates/adr.md) | `docs/arch-03-adr/ADR-001-….md` · `ADR-002-….md` | วันที่ 4 · วันที่ 5 |
| [arch-05-evaluation.md](templates/arch-05-evaluation.md) | `docs/arch-05-evaluation.md` | วันที่ 6 |
| [presentation.md](templates/presentation.md) | โครงสไลด์ แล้ว export เป็น `docs/presentation/slides.pdf` | หลังวันที่ 5 |
| [arch-06-handover.md](templates/arch-06-handover.md) | `docs/arch-06-handover.md` | วันที่ 6 |
| [A1a-flow.md](templates/A1a-flow.md) | `individual/A1a-<รหัส>.md` | ในห้องวันที่ 2 |
| [practice.md](templates/practice.md) | `individual/practice-<รหัส>.md` | หลังวันที่ 2 |
| [A1b-c4.md](templates/A1b-c4.md) | `individual/A1b-<รหัส>.md` | ในห้องวันที่ 3 |
| [A2a-rationale.md](templates/A2a-rationale.md) | `individual/A2a-<รหัส>.md` | ในห้องวันที่ 4 |
| [A2b-reading.md](templates/A2b-reading.md) | `individual/A2b-<รหัส>.md` | ในห้องวันที่ 6 |
| [A9-log.md](templates/A9-log.md) | `individual/A9-log-<รหัส>.md` | วันที่ 1 |
| [A9-reflection.md](templates/A9-reflection.md) | `individual/A9-reflection-<รหัส>.md` | วันที่ 6 |

## ข้อมูลของบริษัท

ใช้ระบบในโรงงานเป็นโจทย์ได้ แต่**เขียนเป็นระบบจำลองที่คล้ายงานจริง**

- ไม่ใส่ชื่อลูกค้า ชื่อสินค้าหรือรุ่นของลูกค้า ตัวเลขการผลิตจริง รหัสผ่าน ที่อยู่เครื่อง (IP, hostname, ชื่อเครื่อง) หรือภาพหน้าจอระบบจริง
- ตัวเลขใน quality scenario เป็นค่าเป้าหมายที่ทีมตั้งขึ้นหรือประมาณ บอกว่าเป็นค่าประมาณ ไม่ต้องใช้ตัวเลขจริงของบริษัท
- ชื่อระบบภายนอกใช้ชื่อกลาง ๆ เช่น "ระบบ ERP" "เครื่องสแกนบาร์โค้ด" "ระบบวางแผนการผลิต"
- ถ้าไม่แน่ใจว่าเรื่องใดเปิดเผยได้ ถามผู้สอน หรือใช้ระบบตัวอย่างที่ผู้สอนเตรียมไว้แทน

## กติกา Git ของทีม

- `main` ต้องรันได้เสมอ งานใหม่ทำใน branch แล้วเปิด Pull Request ให้เพื่อนอีกคนรีวิวก่อน merge
- ทีม 2 คน: คนหนึ่งเปิด PR อีกคนรีวิวและ merge สลับกัน
- อย่าเปลี่ยนชื่อโฟลเดอร์ `v1-monolith/` `v2-layered/` `v3-ntier/` และ path ในตารางส่งงาน ระบบตรวจอ่านตาม path นี้
- งานแต่ละชิ้นผูกกับ issue และมีผู้รับผิดชอบ
- ห้าม commit `.env` หรือ secrets ใช้ `.env.example` แทน
- ไฟล์งานรายคนใน `individual/` เจ้าของไฟล์เป็นคน commit เอง

## การใช้ AI

- **ไม่ใช้ Generative AI** ใน A1 (จุดตรวจรายคน) สอบกลางภาค (A3) และสอบปลายภาค (A4)
- งานอื่นใช้ AI ได้ โดยระบุว่าใช้กับส่วนไหน และตรวจผลกับระบบจริง เอกสาร หรือผลทดลองก่อนใช้ (บันทึกใน A9 log และท้ายเอกสารแต่ละชิ้น)
- อย่าวางข้อมูลของบริษัทลงในเครื่องมือ AI

## ประวัติการปรับแม่แบบ

- 17 ธ.ค. 2569 · P01 ลองแก้ได้ใน branch ทิ้ง แต่โค้ดบน main ต้องตรงกับต้นฉบับ v1
- 17 ธ.ค. 2569 · ฉบับแรกของ SEC 3 (ปรับจากแม่แบบ SEC 1–2 ให้เป็นวันที่ 1–6 และ Architecture Brief ของระบบโรงงาน)

---

ENGSE207 สถาปัตยกรรมซอฟต์แวร์ · SEC 3 · ภาค 2/2569 · มทร.ล้านนา · หน้าวิชา <https://se-rmutl.github.io/engse207-hana-2569/>
