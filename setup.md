# office-skills — Setup Guide

`office-skills` biến Claude Code hoặc AI agent tương thích thành trợ lý xử lý tài liệu Office. Sau khi cài, người dùng chỉ cần gọi một command:

```text
/office-skills [mô tả bài toán bằng tiếng Việt tự nhiên]
```

Command sẽ tự phân tích yêu cầu, bootstrap project nếu cần, chọn workflow phù hợp, dùng tài nguyên phụ trợ trong repo, tạo output và kiểm tra kết quả.

---

## 1. Repo này gồm những gì?

```text
office-skills/
├── .claude/commands/office-skills.md   # command chính để cài vào Claude Code
├── resources/                          # hướng dẫn kỹ thuật DOCX/XLSX/PPTX/PDF/convert/OOXML
├── standards/                          # quy chuẩn trình bày và palette
├── templates/                          # mẫu văn bản hành chính/report
├── scripts/                            # toolkit Office dùng lại
│   ├── office/                         # unpack/pack/clone/validate OOXML
│   ├── convert/                        # chuyển đổi định dạng
│   └── format/                         # post-process DOCX
├── bridge/                             # quy ước lưu dữ liệu trung gian
├── CLAUDE.md                           # context của repo
├── README.md                           # giới thiệu nhanh
├── requirements.txt                    # Python dependencies
└── LICENSE                             # MIT
```

Vai trò chính:
- `.claude/commands/office-skills.md`: command source.
- `resources/`: agent đọc khi cần biết cách xử lý từng định dạng.
- `standards/`: agent đọc khi cần output đẹp, đúng format.
- `templates/`: agent đọc khi cần mẫu văn bản.
- `scripts/`: agent dùng khi workflow cần automation lặp lại hoặc xử lý OOXML sâu.

---

## 2. Cài dependencies

Từ thư mục repo, nên dùng virtual environment riêng cho từng project:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Nếu dependency lỗi do môi trường máy, agent nên ghi nhận lỗi, sửa script/tài liệu tương ứng nếu nguyên nhân có thể khắc phục trong repo, rồi chạy lại workflow.

Dependencies chính:
- `pandas`, `numpy`, `openpyxl`, `xlsxwriter`, `pyxlsb` cho dữ liệu bảng/Excel.
- `python-docx`, `python-pptx` cho Word/PowerPoint.
- `pdfplumber`, `pypdf`, `pdf2docx` cho PDF.
- `lxml`, `defusedxml` cho validate và xử lý Office XML.
- `plotly`, `reportlab`, `Pillow`, `markitdown[pptx]` cho chart/report/QA.

Công cụ ngoài tùy chọn:
- Pandoc: chuyển Markdown sang DOCX.
- LibreOffice headless: chuyển DOCX/PPTX sang PDF hoặc kiểm tra trực quan.
- Node.js packages `docx`, `pptxgenjs`: tạo DOCX/PPTX phức tạp khi agent chọn workflow Node.js.

---

## 3. Cài command `/office-skills`

### Cách khuyến nghị: personal command

Personal command dùng được trong mọi project.

#### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands"
Copy-Item ".claude\commands\office-skills.md" "$env:USERPROFILE\.claude\commands\office-skills.md" -Force
```

File đích trên Windows có dạng:

```text
%USERPROFILE%\.claude\commands\office-skills.md
```

#### macOS/Linux

```bash
mkdir -p ~/.claude/commands
cp .claude/commands/office-skills.md ~/.claude/commands/office-skills.md
```

### Cách thay thế: project command

Nếu chỉ muốn dùng trong một project cụ thể, copy file vào project đó:

```text
[project]/.claude/commands/office-skills.md
```

---

## 4. Cách sử dụng

Trong Claude Code, mở project cần xử lý tài liệu rồi gọi:

```text
/office-skills tạo dashboard từ file sales.xlsx, có chart theo tháng và top sản phẩm
```

Ví dụ khác:

```text
/office-skills gộp tất cả file CSV trong thư mục data thành một Excel report có summary sheet
```

```text
/office-skills soạn công văn gửi Sở Xây dựng về việc xin gia hạn tiến độ, theo chuẩn NĐ 30
```

```text
/office-skills dùng file mau.docx làm template, thay nội dung theo mapping.xlsx nhưng giữ nguyên format
```

---

## 5. Cơ chế bootstrap project đích

Khi yêu cầu thuộc nhóm cần tạo file hoặc chạy workflow, command sẽ kiểm tra project hiện tại có các mục sau chưa:

```text
[project]/
├── CLAUDE.md
├── INSTRUCT.md
├── LOG.md
├── scripts/
├── bridge/
└── output/
```

Nếu chưa có, command sẽ tạo.

- `CLAUDE.md`: context ngắn cho project đích, bắt buộc agent đọc `INSTRUCT.md` và `LOG.md`.
- `INSTRUCT.md`: yêu cầu đã chốt, kiến trúc project, source/template roles, template profile, field mapping, output rules.
- `LOG.md`: lỗi đã gặp, nguyên nhân, fix đã áp dụng và các điều không được lặp lại.
- `scripts/`: nơi lưu script có giá trị dùng lại.
- `bridge/`: nơi lưu bảng trung gian, chart sources, metadata, validation và evidence.
- `output/`: nơi lưu file kết quả cuối cùng.

Command không overwrite file gốc nếu người dùng chưa yêu cầu rõ.

---

## 6. Cách `/office-skills` dùng tài nguyên phụ trợ

| Workflow | Tài nguyên nên dùng |
|---|---|
| DOCX mới hoặc DOCX report | `resources/docx.md`, `standards/structure/docx-*.md`, `standards/color/docx-*.md` |
| Văn bản hành chính Việt Nam | `standards/nd30.md`, `templates/docx-hanh-chinh-*.md` |
| XLSX report/dashboard | `resources/xlsx.md`, `standards/structure/xlsx-structure.md`, `standards/color/xlsx-palettes.md` |
| PPTX presentation | `resources/pptx.md`, `standards/structure/pptx-structure.md`, `standards/color/pptx-palettes.md` |
| PDF extraction/convert | `resources/pdf.md`, `resources/convert.md` |
| Giữ nguyên format file mẫu | `resources/office-xml.md`, `scripts/office/unpack.py`, `scripts/office/pack.py`, `scripts/office/clone_text.py` |
| Validate Office XML | `scripts/office/validate.py`, `scripts/office/schemas/` |

Các tài nguyên này không thay thế command chính. Chúng là knowledge base và toolkit phụ trợ để `/office-skills` tạo output tốt hơn khi cần.

---

## 7. Intake checklist trước khi chạy workflow

Trước khi chạy workflow tạo file, chart, dashboard, report hoặc điền template, `/office-skills` cần xác định rõ các nhóm thông tin sau:

1. **Mục đích:** người dùng muốn tạo Excel, chart, dashboard, DOCX, PPTX, PDF, hay chỉ chuyển đổi/trích xuất?
2. **Source files:** file nào là dữ liệu nguồn chính, file nào là lookup/mapping, sheet/table/trang/slide nào cần đọc?
3. **Format/template:** có file mẫu cần giữ layout, style, logo, palette hoặc cấu trúc không?
4. **Fields:** cột/trường nào cần lấy, đâu là kỳ báo cáo, định danh chính, nhóm phân loại và giá trị đo lường?
5. **Business rules:** cần filter, group by, aggregate, ranking, top N, làm tròn số hoặc format ngày/tiền tệ/phần trăm thế nào?
6. **Output:** cần định dạng gì, tên file, nơi lưu, ngôn ngữ/tone, chart/KPI bắt buộc và tiêu chí hoàn thành?

Nếu thông tin đã suy ra được từ file hoặc yêu cầu, command nên nêu giả định để người dùng xác nhận. Nếu chưa rõ field mapping, command có thể đọc preview/header trước rồi hỏi lại mapping cần dùng.

---

## 8. Workflow mặc định

Command tự chọn workflow, người dùng không cần nhớ tên.

| Tình huống | Workflow |
|---|---|
| Đọc/kiểm tra file | EXTRACT |
| Gộp nhiều file bảng | EXTRACT → MERGE |
| Làm sạch/tổng hợp dữ liệu | EXTRACT/MERGE → TRANSFORM |
| Xuất Excel đẹp | TRANSFORM → CREATE_EXCEL |
| Tạo chart | TRANSFORM → CREATE_CHART |
| Tạo dashboard | TRANSFORM → CREATE_CHART → CREATE_DASHBOARD |
| Tạo báo cáo hoàn chỉnh | TRANSFORM → CREATE_CHART → CREATE_REPORT |
| Tạo Word | CREATE_DOCX |
| Tạo PowerPoint | CREATE_PPTX |
| Chuyển đổi định dạng | CONVERT |
| Giữ nguyên format template | OFFICE_XML |

---

## 9. Quy tắc chất lượng quan trọng

### Bridge cho raw data → chart/dashboard/report

Khi chuyển raw data thành chart, dashboard hoặc report, command nên tạo `bridge/` trước:
- cleaned data;
- summary/pivot tables;
- chart source tables;
- metadata và business filters;
- validation/evidence khi workflow đủ phức tạp hoặc output dùng để ra quyết định.

Chart/dashboard/report render từ bridge tables đã kiểm tra. Output cuối phải được QA ngược lại với bridge. `output/` chỉ chứa file cuối cùng người dùng cần nhận.

### Metadata report/dashboard

Trước khi render report/dashboard, command phải suy ra metadata từ dữ liệu hiện tại:
- file nguồn;
- sheet nguồn;
- năm/kỳ báo cáo;
- filter nghiệp vụ đã áp dụng;
- số dòng;
- số entity phù hợp.

Không hard-code năm, title, subtitle, sheet hoặc filter nếu có thể suy ra từ dữ liệu.

### Template profile

Nếu người dùng đưa format/template có sẵn, command phải profile template trước khi render và ghi vào `INSTRUCT.md`:
- DOCX: page setup, styles, header/footer, font, table, image/shape nếu có;
- XLSX: sheet, column widths, row heights, merged ranges, formulas, number formats, charts, images;
- PPTX: slide size, layout/master, shape geometry, tables, text boxes, font, color, images, charts, z-order.

### Chạy ngầm Office automation

Nếu dùng Excel/PowerPoint/Word/LibreOffice automation, command phải chạy ngầm/headless khi có thể, không bật cửa sổ trên màn hình người dùng. Với COM automation, ưu tiên instance riêng, `Visible = False`, `DisplayAlerts = False`, `WithWindow=False`, và luôn đóng file/app trong `finally`.

### Visual sanity

Trước khi báo hoàn tất, command phải kiểm tra:
- KPI/value hiển thị đúng;
- title/subtitle đúng file và đúng kỳ;
- font nhất quán;
- text không overlap/cắt vô lý;
- chart phù hợp;
- label dài được wrap/truncate có chủ đích;
- bảng/sheet nguồn đủ truy vết;
- file Office mở/đọc lại được, không cần repair, không blank;
- ảnh/chart copy giữa Office apps không phải blank frame.

### Self-healing scripts và project log

Nếu workflow dùng script trong `scripts/` và script lỗi do môi trường máy, dependency, path, encoding, version thư viện hoặc giả định không portable, agent nên:
- đọc lỗi và xác định nguyên nhân gốc;
- sửa script theo hướng tổng quát, không hard-code path cá nhân hoặc dữ liệu riêng của task;
- chạy lại lệnh tối thiểu để xác nhận script đã hoạt động;
- cập nhật docs hoặc context nếu thay đổi có ích cho các lần chạy sau;
- ghi lỗi output sai/repair/blank và fix vào `LOG.md`;
- báo rõ script nào đã được cải thiện trong phần kết quả.

Mục tiêu là để `office-skills` dần thích nghi với môi trường của từng người dùng mà vẫn giữ repo sạch và tái sử dụng được.

### Font policy

Nếu không có template/format, command chọn font theo ngôn ngữ/quốc gia suy ra từ yêu cầu. Với tiếng Việt, ưu tiên Times New Roman cho văn bản formal/hành chính và Arial/Calibri cho dashboard, PPTX, business report. Nếu có template, giữ font template thay vì suy đoán.

### Office XML

Nếu user muốn giữ nguyên format file mẫu, ưu tiên workflow Office XML:

```bash
python scripts/office/unpack.py input.docx unpacked/
python scripts/office/clone_text.py unpacked/word/document.xml --map mapping.json
python scripts/office/pack.py unpacked/ output.docx
python scripts/office/validate.py output.docx
```

---

## 10. Kiểm tra repo sau setup

Sau khi cài dependencies, có thể chạy smoke tests và kiểm tra syntax:

```bash
python -m compileall -q scripts tests
python -m pytest -q --basetemp .pytest-tmp
```

Nếu dùng `--basetemp .pytest-tmp`, có thể xóa thư mục `.pytest-tmp` sau khi test xong. Các tests hiện tập trung vào những hợp đồng lõi: safe ZIP extraction, Office XML text replacement và PDF page validation.

---

## 11. Troubleshooting

### Claude Code không thấy `/office-skills`

Kiểm tra file đã tồn tại ở đúng chỗ:

```text
~/.claude/commands/office-skills.md
```

Trên Windows:

```text
%USERPROFILE%\.claude\commands\office-skills.md
```

Sau đó mở lại Claude Code session nếu cần.

### Thiếu Python package

Chạy lại:

```bash
pip install -r requirements.txt
```

### Validate OOXML báo thiếu schema

Đảm bảo thư mục này tồn tại sau khi clone/download repo:

```text
scripts/office/schemas/
```

### Convert PDF/DOCX/PPTX sang PDF không chạy

Workflow đó có thể cần LibreOffice headless. Cài LibreOffice và đảm bảo `soffice` nằm trong PATH.

---

## 12. Kết quả mong muốn sau setup

Personal command:

```text
~/.claude/
└── commands/
    └── office-skills.md
```

Project sau lần chạy đầu tiên:

```text
[project]/
├── CLAUDE.md
├── INSTRUCT.md
├── LOG.md
├── scripts/
├── bridge/
└── output/
```

Từ đây, người dùng chỉ cần mô tả bài toán qua `/office-skills`; command sẽ xử lý phần còn lại.
