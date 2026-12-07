# AI Windows Studio — Updates

Kho công khai này chỉ phân phối bộ cài đặt Windows (.exe), checksum SHA-256 và ghi chú phiên bản.

Mã nguồn ứng dụng được lưu trong repository riêng tư và không được xuất bản tại đây.

## Tải và kiểm tra bộ cài

1. Mở [Releases](https://github.com/infiniti-money/AI-Studio/releases). Trong **Assets** của cùng một bản phát hành, tải bộ cài `.exe` và tệp `.exe.sha256` tương ứng. Đặt hai tệp trong cùng một thư mục.
2. Mở PowerShell tại thư mục vừa tải. Thay tên tệp trong dòng đầu bằng đúng tên bộ cài vừa tải rồi chạy:

```powershell
& {
    $installer = '.\AIWindowsStudio-Setup-v0.2.1-win-x64.exe'
    $checksum = Get-Content -LiteralPath "$installer.sha256" -Raw -ErrorAction Stop
    $expected = ($checksum.Trim() -split '\s+')[0]
    if ($expected -notmatch '^[0-9a-f]{64}$') {
        throw 'Tep SHA-256 khong hop le. Khong chay bo cai.'
    }
    $actual = (Get-FileHash -LiteralPath $installer -Algorithm SHA256 -ErrorAction Stop).Hash
    if ($actual -ne $expected) {
        throw 'SHA-256 khong khop. Khong chay bo cai.'
    }
    'SHA-256 khop.'
}
```

Nếu báo lỗi hoặc không khớp, đừng chạy bộ cài. Tải lại cả hai tệp từ cùng một bản phát hành rồi kiểm tra lại. SHA-256 giúp đối chiếu nội dung tệp, không thay thế chữ ký xác thực nhà phát hành.

Tham khảo: [Lệnh Get-FileHash của Microsoft](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash).
