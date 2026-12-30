# Runbook: เพิ่มหรืออัปเดตข้อมูล Audit ใหม่

เอกสารฉบับนี้ใช้เมื่อได้รับข้อมูล Audit ใหม่เข้าระบบ เช่น workbook ใหม่,
ไฟล์ JSON ใหม่, หรือชุดรูปถ่ายเพิ่ม หลังจากระบบใช้ Supabase เป็นฐานข้อมูลหลัก
ทุกการนำเข้าต้องเป็นการ reconcile ที่ตรวจสอบและอนุมัติอย่างชัดเจน
ห้ามใช้ข้อมูล local เป็น runtime source แทน Supabase
และห้ามลบข้อมูลเก่าโดยอัตโนมัติ


## ลำดับงานสั้นที่สุด

| ขั้น | งาน | ผลลัพธ์ |
|---|---|---|
| 1 | แก้/รับไฟล์ workbook หรือ JSON | มี source snapshot และ timestamp ชุดเดียว |
| 2 | เปรียบเทียบกับ snapshot เก่า | รายงาน added, changed, unchanged |
| 3 | Converter และ reconcile รูป | JSON + source-photo folder + WebP manifest |
| 4 | สร้าง incremental SQL | แบ่ง SQL ถ้ามีขนาดเกิน SQL Editor |
| 5 | Apply SQL | audits, scores, notes, auditor และ attachment rows |
| 6 | Export database mapping | source ID, audit UUID, attachment UUID และ object path |
| 7 | สร้างโฟลเดอร์ upload | มีเฉพาะรูปที่ต้องอัปโหลดจริง |
| 8 | Upload และ verify | object อยู่พาธถูก, ขนาดถูก, แล้วค่อย active |

หากมีแค่รูปเพิ่มใน workbook ให้มาจากการเปรียบเทียบ
source key ไม่ให้อัปโหลดทุก batch โดยอัตโนมัติ

## กำหนด scope รูปก่อนอัปโหลด

ก่อนสร้างโฟลเดอร์รูป ต้องแยก 3 กลุ่ม:

1. รูปเดิมไม่เปลี่ยน: ใช้ source key เดิม ไม่อัปโหลดซ้ำ
2. รูปใหม่หรือรูปเปลี่ยน: เพิ่ม/replace source key เท่านั้น
3. รูปที่มี source key เก่าแต่ยังไม่มี Storage object: อัปโหลดเฉพาะ source key ที่หา object ไม่พบ

ตัวอย่างกรณี 24-29 ธันวาคม ต้องอัปโหลดเฉพาะ subset:

```text
วันที่ใน workbook: 2026-12-24 ถึง 2026-12-29
source key ที่เปลี่ยน/เพิ่มจริง
upload folder ของ subset เท่านั้น
```

ห้ามอัปโหลดโฟลเดอร์ source-audit ใหม่แทนการตรวจ source key
ห้ามอัปโหลด 1976 รูปหรือ folder batch เพียงเพราะไฟล์ batch มี 1976 รูป

## 1. กำหนดชุดข้อมูลและระบุ ID แบบไม่ซ้ำ

รับและเก็บไฟล์ต้นฉบับไว้เป็นชุด โดยตั้งชื่อด้วย timestamp ที่ผู้รับผิดชอบตรวจสอบได้
ตัวอย่าง:

```text
Audit - 30122026_083800.xlsx
data/
  audit-update30122026_083800.json
  audit_photos_update30122026_083800/
  audit_photos_update_webp_staging30122026_083800/
  audit_photos_update_storage_mapping30122026_083800.csv
  audit_photos_update_upload30122026_083800/
supabase/seeds/
  20261230_audit_update.sql
```

วันที่มีรูปแบบ `YYYY-MM-DD` และ source timestamp มีรูปแบบ
`YYYY-MM-DD HH:MM:SS` ห้ามแปลง timezone หรือแปลง timestamp เป็น UTC โดยไม่บันทึก
source เดิมไว้

แต่ละ record ต้องมี:

- `id` หรือ source audit ID ที่ไม่ซ้ำใน batch และยังไม่เคยใช้
- ข้อมูลคะแนน 73 ค่า โดยแต่ละค่าเป็น `0` หรือ `1`
- วันที่, line, auditor, type, notes, photos, และ KPI object
- ประเภท audit เป็น `Self` สำหรับ workflow นี้
- รูปมี topic และลำดับรูปที่ชัดเจน

Source key สำหรับรูปคือ:

```text
audit-update:<source-audit-id>:photo:<topic>:<index>
```

ต้องระวังว่า source audit ID ไม่ใช่ UUID ของ `public.audits.id`

## 2. เลือกวิธีรับข้อมูล

### A. มี workbook จากฟอร์ม

1. วาง workbook ต้นฉบับที่ชื่อ `Audit - update.xlsx`
   หรือระบุไฟล์ผ่าน `--workbook`
2. เลือก timestamp สำหรับระบุ batch ด้วยรูปแบบ `YYYYMMDD_HHMMSS`
3. รัน converter:

```powershell
python convert_audit_update_workbook.py `
  --workbook "Audit - update.xlsx" `
  --timestamp 30122026_083800
```

Converter จะตรวจ workbook, สร้าง JSON, ดาวน์โหลดรูป, อัปเดต photo paths
และสร้าง WebP staging ตาม timestamp ที่ระบุ

ตรวจสอบไฟล์ที่ converter สร้าง:

- `data/audit-update30122026_083800.json`
- `data/audit_photos_update30122026_083800/`
- `data/audit_photos_update30122026_083800/manifest.json`
- `data/audit_photos_update_webp_staging30122026_083800/`
- `data/audit_photos_update_webp_staging30122026_083800/manifest.json`

ห้ามรัน converter ซ้ำทับ batch เดิม
ถ้าต้องแก้ข้อมูล ให้แก้ workbook ที่เป็นต้นฉบับและสร้าง batch ใหม่
จากนั้นตรวจ diff เทียบกับ batch เดิม

### B. มี JSON หรือข้อมูล database ที่สำเร็จแล้ว

ถ้าได้ JSON ที่ไม่มี Google Drive URL ให้ตรวจว่าไฟล์อยู่ในโฟลเดอร์ที่ถูกต้อง
และรูปภายใน JSON ต้องชี้ไปที่ local path แบบ:

```text
data/audit_photos_update30122026_083800/<source-audit-id>/<photo-file>
```

ถ้า JSON ยังชี้ไป Google Drive ให้แก้ด้วย:

```powershell
python download_audit_photos.py `
  --input data/audit-update30122026_083800.json `
  --output-dir data/audit_photos_update30122026_083800 `
  --group-by-audit `
  --update-json data/audit-update30122026_083800.json
```

รันคำสั่งนี้ก่อนสร้าง SQL เท่านั้น
หลัง JSON ถูกแทนด้วย local paths ไม่ต้องรัน download ซ้ำ

## 3. ตรวจ batch ก่อนสร้าง SQL

สร้างรายงาน comparison หรือตรวจ source ที่กำลังนำเข้า

```powershell
python migration_dry_run.py --baseline-ref none --output data/migration-dry-run-30122026_083800.json
```

ตรวจรายงานก่อน:

- ไม่มี `errors`
- จำนวน source ID ใหม่ชัดเจน
- ไม่มี duplicate source ID
- score เป็น binary 73 ค่า
- ไม่มี photo path ที่ unsafe หรือหาไฟล์ไม่พบ
- manifest และ checksum ตรงกับไฟล์จริง
- ไม่มีการแก้ค่าผลคะแนนเก่าโดยไม่อนุมัติ
- มีการบันทึก source/checksum ของ batch

หากต้องเปรียบเทียบกับ source แกนฐาน ให้ระบุ Git ref ที่ถูกต้อง:

```powershell
python migration_dry_run.py --baseline-ref HEAD
```

`HEAD` หมายถึงไฟล์ `data/manifest.json` ใน revision ที่เลือก
ห้ามคิดว่าเป็นผลประเมิน database โดยอัตโนมัติ

สำหรับ batch ที่แก้ชื่อ auditor, วันที่ หรือ timestamp เดิม:

1. เปรียบเทียบ source ID เดิมและค่าที่เปลี่ยนจาก workbook
2. แยก audit ที่เพิ่มและ audit ที่แก้
3. สร้างรายงานแยก:
   `added / changed / unchanged`
4. เพิ่มเฉพาะ field ที่เปลี่ยนจริง
5. ห้ามลบ audit ที่ไม่อยู่ใน workbook
6. หากแก้เฉพาะ timestamp ให้สร้าง targeted SQL update
   ไม่ rerun seed สำหรับทั้ง batch ถ้าไม่จำเป็น

## 4. สร้าง SQL แบบ incremental

ใช้ `--no-test-cleanup` สำหรับข้อมูล production ทุก batch
เพื่อไม่ลบ audit test ชุดเก่าโดยอัตโนมัติ

```powershell
python seed_audit_update.py `
  --input data/audit-update30122026_083800.json `
  --photo-dir data/audit_photos_update30122026_083800 `
  --no-test-cleanup `
  --output supabase/seeds/20261230_audit_update.sql
```

SQL ต้องมี properties เหล่านี้:

- ใช้ `source_system = 'audit-update'`
- ใช้ `(source_system, source_id)` เป็น idempotency key
- เป็น append-only สำหรับข้อมูล batch นี้
- ไม่มีคำสั่ง cleanup audit production เดิม
- ตรวจสอบ source key ของรูปซ้ำได้
- เก็บ audit/attachment เป็น pending จนตรวจว่ารูปอยู่ใน Storage แล้ว

เปิด SQL ตรวจด้วยตาอีกครั้งก่อน apply
ห้ามแก้ SQL production โดยตรงในหน้า Supabase แล้วหายไปจาก source diff

## 5. Apply SQL และตรวจผล

1. เปิด Supabase SQL Editor
2. ใช้ environment และ database ที่ตรงกับ batch
3. รัน SQL ที่สร้างไฟล์เดียวและคาดว่าจะสำเร็จ
4. ตรวจเพิ่มแถวตามจำนวน source ID ที่คาดไว้
5. ตรวจว่าคะแนนและ KPI ของ sample record ตรง workbook
6. หากรัน SQL ซ้ำ ให้ตรวจว่าไม่เพิ่มแถวซ้ำและไม่ overwrite object เดิม

SQL seed เป็นแบบเส้นทางอัปเดต ไม่ใช่ full sync
หากมีแถว source ID ที่อัปเดตแล้ว ระบบไม่ควรลบ record หายไปอัตโนมัติ

### 5.1 หาก SQL Editor ไม่รับไฟล์เดี่ยว

1. ห้ามรันไฟล์ CSV หรือไฟล์ mapping เป็น SQL
2. แบ่ง SQL ตาม transaction boundary:
   audits, roster/auditors, scores, notes, attachments
3. แต่ละไฟล์ต้องมี `BEGIN;` และ `COMMIT;`
4. รันไฟล์ตามลำดับเลข
5. ถ้า statement error ให้หยุด ไม่รันไฟล์ถัดไป
6. หากไฟล์หนึ่งได้ `Success. No rows returned` แปลว่า statement ทำสำเร็จ
   ใช้ verification SELECT ไม่ใช่การขอให้แสดงผล row

ห้ามสร้างไฟล์ split แล้วคง statement ครึ่งบรรทัด
ทุก split ต้องตรวจว่าไม่มี `INSERT` โดยไม่มี `SELECT/VALUES`

## 6. Resolve UUID และสร้าง Storage mapping

Source audit ID ถูกแปลงเป็น database UUID ขณะ insert
ใช้ `source_key` เป็นตัวเชื่อม ไม่อนุมาน UUID หรือสร้างโดยมือ

ส่งออกผลจาก database โดย join `public.audits` และ
`public.audit_attachments` และบันทึก CSV โดยต้องมี columns:

```text
source_id
audit_id
attachment_id
source_key
object_path
file_size_bytes
```

บันทึกเป็น:

```text
data/audit_photos_update_storage_mapping30122026_083800.csv
```

Storage object path ต้องตรงรูปแบบ:

```text
audit-evidence/<audit UUID>/<attachment UUID>.webp
```

ใน mapping CSV ให้ค่า `object_path` เป็น relative path ใต้ bucket:

```text
<audit UUID>/<attachment UUID>.webp
```

### 6.1 Supabase UI จำกัด 100 rows

ถ้า Table Editor หรือ SQL Editor แสดงผลแค่ 100 rows:

1. ห้ามถือว่าไฟล์ 100 rows นั้นครบ
2. รัน SQL แพ็กด้วย `json_agg` เพื่อให้เหลือ 1 row ที่มี JSON ทั้ง batch
3. Export ผล 1 row เป็น CSV
4. แปลง JSON array ในคอลัมน์เป็น CSV โดยมี 6 columns:
   `source_id,audit_id,attachment_id,source_key,object_path,file_size_bytes`
5. ตรวจจำนวน:
   - source key ไม่ซ้ำ
   - mapping row ตรงกับจำนวนรูปที่มี

CSV ที่มีค่า `object_path` แบบเก่าต้อง canonicalize เป็น:

```text
<audit UUID>/<attachment UUID>.webp
```

## 7. สร้างโฟลเดอร์รูปสำหรับอัปโหลด

สร้าง upload-ready folder ด้วย timestamped staging และ mapping:

```powershell
python prepare_audit_update_upload.py `
  --stage-dir data/audit_photos_update_webp_staging30122026_083800 `
  --mapping data/audit_photos_update_storage_mapping30122026_083800.csv `
  --output-dir data/audit_photos_update_upload30122026_083800
```

Script จะตรวจ:

- mapping และ manifest มี source key ครบและไม่ซ้ำ
- audit ID และ attachment ID เป็น canonical UUID
- `object_path` ตรง UUID ทั้งสอง
- staged file เป็น WebP ที่ถูกต้อง
- ขนาดไม่เกิน 5 MiB
- checksum SHA-256 ตรง manifest
- ขนาดตรงกับ database

โครงสร้างผลลัพธ์ต้องเป็น:

```text
<audit UUID>/<attachment UUID>.webp
```

ห้ามอัปโหลด source-audit folders หรือ staging manifest

### 7.1 อัปโหลดเฉพาะรูปที่เปลี่ยนจริง

ห้ามสันนิษฐานว่าทุก local photo ใน batch เป็นรูปใหม่

1. ระบุ `source_key` ที่ต้องอัปโหลดด้วย JSON/manifest เปรียบเทียบ
2. สร้าง mapping subset
3. สร้าง upload folder จาก subset
4. จำนวน folder/ไฟล์ต้องตรง mapping subset
5. ตรวจ checksum, byte size และ WebP manifest ก่อนอัปโหลด

ตัวอย่าง subset:

```text
mapping: audit_photos_update_storage_mapping24122026-29122026.csv
upload: data/audit_photos_update_upload24122026-29122026
จำนวนรูป: 314
```

## 8. อัปโหลดและ activate evidence

1. อัปโหลดเฉพาะโฟลเดอร์ `audit_photos_update_upload<TIMESTAMP>` ไปที่
   Supabase Storage bucket `audit-evidence`
2. ตั้ง local ไม่ให้มีรูปชิ้นใดใช้ชื่อ topic ซ้ำ
3. ตรวจทุก object ว่ามีที่ `object_path` ครบ
4. ตรวจ MIME, byte size, และ checksum metadata
5. รัน SQL ตรวจ post-upload และ activate attachment เฉพาะเมื่อทุก object ผ่าน

ห้ามตั้ง `active` หรือแทนที่ object ด้วยมือก่อนขั้นตอนตรวจเสร็จ
ห้ามอัปโหลดซ้ำทับ object เดิมโดยไม่ผ่านการอนุมัติ

## 9. Validation ปิดงาน

รัน Node/Python tests ที่เกี่ยวกับ batch และ build:

```powershell
python -m unittest tests.test_convert_audit_update_workbook
python -m unittest tests.test_seed_audit_update
python -m unittest tests.test_prepare_audit_update_upload
npm test
npm run build
git diff --check
```

ก่อนจบงานต้องตรวจในระบบที่เปิดใช้งานจริง:

- รายงานแสดงจำนวน audit ใหม่ที่คาดไว้
- KPI/score ในหน้า Daily report ไม่เปลี่ยนผิดคาด
- รูปเปิดได้เฉพาะ user ที่มีสิทธิ์
- pending attachment ไม่มีรูปที่ค้างโดยไม่มี object
- object ที่ upload แล้วไม่เกินขนาด 5 MiB
- workbook, JSON, รูปต้นฉบับ และ SQL batch ถูกเก็บ local-only

## 10. เอกสารบันทึกการนำเข้า

บันทึกใน issue/session หรือ log ด้านนอก source control ด้วยข้อมูลนี้:

- Batch ID และ timestamp
- ผู้อนุมัติต้นฉบับข้อมูล
- SHA-256 ของ workbook และ JSON
- จำนวน audit ที่เพิ่ม/เปลี่ยน/คงเดิม
- จำนวนรูปที่ upload
- ชื่อไฟล์ SQL ที่ apply
- Supabase environment ที่ apply
- ผู้ดำเนินการและเวลาที่ทำ
- ผลตรวจสอบและรายการ rollback ที่ยังจำเป็น

## Rollback

ถ้าผลลัพธ์ไม่ผ่าน:

1. หยุดก่อน upload รูปถัดไป
2. เก็บ snapshot ของ database ที่ก่อน apply
3. ห้ามรัน cleanup SQL เก่า
4. ลบเฉพาะแถวและ object ที่ source batch นี้สร้าง
5. ใช้ `(source_system, source_id)` และ source key เพื่อระบุ scope
6. ตรวจว่าบรรทัด attachment ไม่ถูกเปลี่ยนเป็น active ก่อน rollback
7. ทำใหม่ด้วย batch ID/timestamp ใหม่หลังแก้ source
