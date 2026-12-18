# Cập nhật tài liệu

## Sửa trên GitHub

Mở file trong `docs/`, chọn Edit, sửa Markdown và commit vào `main`. GitHub Actions kiểm tra và xuất bản website. Nếu build thất bại, bản website đã xuất bản vẫn giữ nguyên.

## Chạy tại máy cá nhân

Tạo môi trường riêng và cài các thư viện đã khóa phiên bản.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Trên Windows, kích hoạt bằng `.venv\Scripts\Activate.ps1`.

## Mẫu bài

```markdown
# Tên bài

Phiên bản áp dụng: điền phiên bản đã kiểm tra.
Ngày cập nhật: YYYY-MM-DD.
Trạng thái: ghi chú / đã kiểm thử lab / đã xác minh thực tế.

## Mục tiêu
## Điều kiện trước khi thực hiện
## Các bước
## Kiểm tra kết quả
## Khôi phục khi có lỗi
## Nguồn tham khảo
```

Thêm bài vào `nav` trong `mkdocs.yml`. Đặt ảnh đã rà soát vào `docs/assets/`; dùng liên kết Markdown tương đối. Không đưa mật khẩu, token, khóa hoặc thông tin nội bộ vào commit.

## Khôi phục

Revert commit gây lỗi trên GitHub rồi chờ workflow hoàn tất. Không cần xóa lịch sử Git.
