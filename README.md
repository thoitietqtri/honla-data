# honla-data

Kho dữ liệu công khai cho web app **Dự báo, cảnh báo thời tiết – hải văn khu vực cảng Hòn La**
(Đài Khí tượng Thủy văn tỉnh Quảng Trị). Repo này **không kết nối Netlify**; nó được phục vụ qua
GitHub Pages, nên mỗi lần đăng bản tin **không tốn credit Netlify**.

- Trang dữ liệu: `https://thoitietqtri.github.io/honla-data/`
- Danh mục bản tin: `bulletins/index.json`
- File bản tin: `bulletins/<năm>/<tháng>/<tên file>.pdf` (kèm `.docx` nếu có)

Không sửa tay `index.json`; dùng công cụ **honla-publisher** để đăng hoặc gỡ bản tin.

## Cấu trúc một mục trong `index.json`

| Trường | Ý nghĩa |
|---|---|
| `id` | Mã duy nhất, ví dụ `20270101_1630_dinhky` |
| `loai` | `dinhky` (bản tin 16h30) hoặc `canhbao` (cảnh báo đột xuất) |
| `so` | Số hiệu bản tin, ví dụ `01/DB-NĐQTRA` |
| `tieu_de` | Tiêu đề hiển thị |
| `hien_tuong` | (cảnh báo) bão/ATNĐ, sương mù, gió mạnh, mưa lớn, … |
| `tom_tat` | Tóm tắt ngắn hiển thị trên web |
| `phat_hanh` | Thời điểm phát hành, ISO 8601, giờ Việt Nam |
| `hieu_luc_den` | Hết hiệu lực (cảnh báo còn hiệu lực sẽ hiện băng đỏ trên web) |
| `pdf` / `docx` | Đường dẫn tương đối tới file |
