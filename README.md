# office-skills

`office-skills` là repo cài command `/office-skills` cho Claude Code hoặc AI agent tương thích. Mục tiêu của repo này là để agent đọc, cài đặt và dùng như toolkit xử lý tài liệu Office: DOCX, XLSX, PPTX, PDF, dashboard, report và chuyển đổi định dạng.

## Nội dung chính

- `.claude/commands/office-skills.md` — command chính `/office-skills`.
- `setup.md` — hướng dẫn cài đặt đầy đủ.
- `CLAUDE.md` — context của repo cho agent.
- `resources/` — hướng dẫn kỹ thuật theo định dạng Office/PDF/convert/OOXML.
- `standards/` — tiêu chuẩn trình bày, palette, NĐ 30.
- `templates/` — mẫu văn bản/report.
- `scripts/` — toolkit xử lý Office, convert, format, validate.
- `bridge/` — quy ước lưu dữ liệu trung gian, metadata, validation, evidence.
- `tests/` — smoke tests cho các script contract quan trọng.

## Cài đặt nhanh

```bash
git clone <repo-url> office-skills
cd office-skills
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Cài command vào Claude Code personal commands:

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands"
Copy-Item ".claude\commands\office-skills.md" "$env:USERPROFILE\.claude\commands\office-skills.md" -Force
```

### macOS/Linux

```bash
mkdir -p ~/.claude/commands
cp .claude/commands/office-skills.md ~/.claude/commands/office-skills.md
```

Sau đó mở Claude Code trong project cần xử lý tài liệu và gọi:

```text
/office-skills tạo dashboard từ file sales.xlsx, có chart theo tháng và top sản phẩm
```

## Agent workflow

Khi chạy `/office-skills`, agent sẽ:

1. Phân loại yêu cầu và hỏi lại nếu thiếu source/template/fields/business rules/output.
2. Bootstrap project đích nếu cần: `CLAUDE.md`, `INSTRUCT.md`, `LOG.md`, `scripts/`, `bridge/`, `output/`.
3. Dùng `bridge/` cho raw data → chart/dashboard/report để lưu bảng trung gian, metadata, validation và evidence.
4. Dùng `resources/`, `standards/`, `templates/`, `scripts/` khi cần tạo hoặc sửa output chuyên nghiệp.
5. Kiểm tra output trước khi báo hoàn tất: dữ liệu đúng, layout ổn, file Office không cần repair/không blank, ảnh/chart không phải blank frame.
6. Nếu script lỗi do môi trường hoặc giả định không portable, sửa script theo hướng tổng quát rồi chạy lại kiểm tra.

## Kiểm tra nhanh

```bash
python -m compileall -q scripts tests
python -m pytest -q --basetemp .pytest-tmp
```

## Tài liệu thêm

Đọc [setup.md](setup.md) để biết cài đặt chi tiết, cách command dùng tài nguyên phụ trợ và quy tắc workflow.

## License

MIT. Xem [LICENSE](LICENSE).
