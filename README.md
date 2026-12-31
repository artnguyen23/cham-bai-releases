# Chấm phiếu trắc nghiệm

Bộ cài cho Windows. Tải ở mục [Releases](https://github.com/artnguyen23/cham-bai-releases/releases/latest).

## Yêu cầu

- Windows 10 (từ bản 1809) hoặc Windows 11, loại 64-bit
- Bluetooth, để nhận ảnh từ máy quét

## Cài đặt

1. Tải `ChamBai-Setup-1.0.0.exe` rồi mở.
2. Bộ cài chưa có chữ ký số nên Windows có thể hiện "Windows protected your PC". Chọn **More info**, rồi **Run anyway**.
3. Làm theo hướng dẫn. Không cần quyền quản trị.

Cài bản mới đè lên bản cũ thì dữ liệu vẫn còn.

## Kiểm tra tệp tải về

Mở PowerShell trong thư mục chứa tệp, chạy `Get-FileHash ChamBai-Setup-1.0.0.exe`. Kết quả phải là:

```
f344f6f351f481301c6488b727f323188075d39ac382d547a30ce9a60cf26e59
```

## Giấy phép thư viện

Phần mềm dùng Qt và PySide6 theo GNU LGPL v3, cùng một số thư viện mã mở khác. Toàn văn giấy phép và nơi lấy mã nguồn nằm trong thư mục `giay-phep` sau khi cài.
