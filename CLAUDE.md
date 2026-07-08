# QC Tools — CLAUDE.md

## โปรเจกต์คืออะไร
Single-file HTML app (`โปรแกรมแปลงไฟล์ Excel.html`) สำหรับงาน QC lab ที่ CPAC Kabinburi Laboratory
ทุกอย่างรันในเบราว์เซอร์ — ไม่มี server, ไม่มี build step, เปิดไฟล์ตรงได้เลย

## Libraries (โหลดจาก CDN ใน `<head>`)
- **pdf.js 3.11.174** — อ่าน PDF / parse ตำแหน่งข้อความ
- **ExcelJS 4.4.0** — สร้างไฟล์ Excel
- **pdf-lib 1.17.1** — สร้าง/embed image ใน PDF ขาออก

## โครงสร้างโค้ด

### Tab 1 — QC02 → Excel (`#tab-convert`) ⛔ ห้ามแตะ
- `QC02Parser` IIFE — parse PDF รายงานทดสอบก้อนปูน → records[]
- UI ควบคุมโดย event listeners ใต้ `/* QC02 UI — Tab 1 */`
- `downloadBtn` → สร้าง Excel ด้วย ExcelJS

### Tab 2 — CPAC Certificate Editor (`#tab-editor`) ✅ แก้ได้
- `ed` object — state หลัก (`file`, `pdfBytes`, `pdfjsDoc`, `pdfjsPages`, `cells[]`)
- `edBuildForm()` → วนทุกหน้า PDF เรียก `buildPageSection()`
- `buildPageSection()` → parse ตำแหน่ง text items, สร้าง form inputs + ตาราง, push ลง `ed.cells[]`
- `edExport()` → render PDF เป็น canvas (pdfjs), วาดค่าใหม่ทับ (Canvas 2D), export JPEG → pdf-lib

### Helper functions
| Function | หน้าที่ |
|----------|---------|
| `toHTMLDate(dmy)` | DD/MM/YYYY → YYYY-MM-DD สำหรับ `input[type=date]` |
| `fromHTMLDate(ymd, isBE)` | YYYY-MM-DD → DD/MM/YYYY (บวก 543 ถ้า isBE) |
| `calcAge(castEl, testEl)` | คำนวณอายุ (วัน) จาก cast/test date |
| `calcStress(loadVal)` | `round((kN/17.66)*10.19)` สำหรับ cylinder 150×300mm |
| `showToast(msg, type)` | แสดง toast notification |
| `edKeyNav(e)` | Arrow key navigation ระหว่าง inputs |

## ed.cells[] schema
แต่ละ cell object ที่ push เข้า `ed.cells`:
```js
{
  key,          // string: `${pPfx}_fieldName` หรือ `r_${dpKey}_${col.key}`
  el,           // HTMLInputElement
  xPdf, yPdf,  // ตำแหน่งใน PDF coordinate (origin bottom-left)
  wPdf, hPdf,  // ขนาด
  sPdf,         // font size จาก PDF
  origVal,      // ค่าต้นฉบับ (ใช้เปรียบเทียบใน export)
  alignCenter,  // boolean
  isDate,       // boolean — ถ้าใช่ value เป็น YYYY-MM-DD
  isBE,         // boolean — ถ้าปีใน PDF เป็น พ.ศ.
  _pageIdx,     // 0-based page index
  // optional erase/text offsets:
  eraseXShift, eraseWExt, eraseWTrim, eraseTopExt, eraseBotExt,
  textXShift, eraseXPdf, eraseWPdf, eraseWFixed,
  eraseColor, textColor,   // specimen dark: '#000000' / '#ffffff'
  lineSpacingPdf,          // recipient field เท่านั้น
}
```

## กฎสำคัญ
1. **Tab 1 ห้ามแตะ** — `QC02Parser` และ UI Tab 1 ทำงานถูกต้องแล้ว อย่า refactor หรือ "ทำความสะอาด"
2. **ทำงานในไฟล์เดียว** — ไม่สร้างไฟล์ใหม่ ไม่แยก module
3. **ทดสอบในเบราว์เซอร์** — เปิดไฟล์ HTML แล้วลองกับ PDF จริงก่อนรายงานว่าเสร็จ
4. **font ใน export** — canvas ใช้ `'Cordia New',Tahoma,Arial`; ถ้าเปลี่ยนเป็น html2canvas ให้ใช้ Tahoma ทุก element

## งานค้างอยู่
- `edExport()` ยังใช้ canvas-overlay → font ไม่สม่ำเสมอ
- แผน fix: `buildPrintLayout()` HTML → html2canvas → pdf-lib (ดูรายละเอียดใน `cpac_export_fix_prompt.md`)
