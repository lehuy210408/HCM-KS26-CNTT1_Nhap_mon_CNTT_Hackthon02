# BÀI LÀM – HACKATHON 02

- **Mã đề:** 02
- **Họ tên:** Vũ Lê Huy
- **Lớp:** CNTT1
- **Link repository:**
- **Hệ điều hành (Windows/macOS):** Windown

## 4.2. Thao tác máy tính cơ bản bằng CLI

### Các lệnh đã chạy

```shell
# Ghi lần lượt các lệnh đã chạy, mỗi lệnh một dòng
cd
pwd
mv
ls -Force
cp
mkdir


```

### Kết quả liệt kê toàn bộ dự án (Windows: Get-ChildItem -Recurse -Force; macOS: ls -aR)

```text
  Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        12/19/2026   9:12 AM                backup
d-----        12/19/2026   9:06 AM                data
d-----        12/19/2026   9:11 AM                docs
d-----        12/19/2026   9:04 AM                evidence
d-----        12/19/2026   9:06 AM                logs
d-----        12/19/2026   9:00 AM                web
------         11/3/2026   7:06 AM             73 .env
-a----        12/19/2026   9:16 AM           2468 bai_lam.md


    Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website\backup


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           6132 luot_gui_xe_tha
                                                  ng 2.xlsx


    Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website\data


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           6132 luot_gui_xe_tha
                                                  ng 2.xlsx


    Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website\docs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM            155 huong_dan_van_h
                                                  anh.txt


    Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website\logs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM            977 gate.log


    Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website\web


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        12/19/2026   9:00 AM                images
------         11/3/2026   7:06 AM            600 app.js
------         11/3/2026   7:06 AM            533 index.html
------         11/3/2026   7:06 AM            460 style.css


    Directory: C:\Users\SWIF\Downloads\starter-kit\starter-kit\ba
    i-xe-website\web\images


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
------         11/3/2026   7:06 AM           3089 logo-parkeasy.p
                                                  ng

```

## 4.3. Lọc log truy cập website

### a) Lệnh lọc các dòng status=500

```shell
 Get-Content .\logs\gate.log | Select-String "status=500" > .\logs\loi_500.txt

```

### 2 dòng đầu tiên trong logs/loi_500.txt

```text
2026-02-28 08:08:39 POST /api/cho-trong status=500
2026-02-28 08:23:23 POST /api/cho-trong status=500
)

```

### b) Lệnh đếm số dòng status=404 và kết quả

```shell
 (Get-Content .\logs\gate.log | Select-String "status=404").Count

```

```text
4

```

## 4.4. Chạy script tong_hop (.ps1 hoặc .sh)

### Lệnh chạy (Windows: nếu dùng Phụ lục 2 thì ghi cả 2 lệnh)

```shell
 S C:\Users\SWIF\Downloads\starter-kit\starter-kit\bai-xe-website> '@
>> # Scrip: tong_hop.sh
>> # Tác giả: Vũ Lê Huy
>> # Ngày tạo: 19/12/2026
>> echo "Dang tao bao cao..."
>> echo "=== BAO CAO SU CO WEBSITE ===" > logs/tong_hop.txt
>> Get-Conten logs/gate.log | Selec-String "status=404" >> logs/tong_hop.txt
>> Get-Conten logs/gate.log | Selec-String "status=500" >> logs/tong_hop.txt
>> @'

```

### Nội dung file logs/tong_hop.txt

```text
# Scrip: tong_hop.sh
# Tác giả: Vũ Lê Huy
# Ngày tạo: 19/12/2026
echo "Dang tao bao cao..."
echo "=== BAO CAO SU CO WEBSITE ===" > logs/tong_hop.txt
Get-Conten logs/gate.log | Selec-String "status=404" >> logs/tong_hop.txt
Get-Conten logs/gate.log | Selec-String "status=500" >> logs/tong_hop.txt

```

## 4.5. README.md và bảo vệ thông tin bí mật

> README.md, .gitignore và .env.example được chấm trực tiếp trên file ở gốc dự án. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] README.md: Heading 1, mô tả có **in đậm** và *in nghiêng*, bảng, code block, task list, blockquote
- [x] .gitignore có dòng `.env` (tên file đúng, không có đuôi .txt)
- [x] .env.example có đủ tên biến, giá trị để trống (tên file đúng, không có đuôi .txt)

## 4.6. Kiểm tra trang web bằng DevTools (F12) và báo cáo lỗi

### Bảng lỗi

| STT | Tab DevTools phát hiện lỗi | Tên file hoặc thông báo lỗi | Cách khắc phục |
| --- | --- | --- | --- |
| 1 | Console| Uncaught ReferenceError: hienThiGiaGui is not defined at app.js:18:1 |  |
| 2 | 	Console| Uncaught ReferenceError: hienThiGiaGui is not defined at app.js:18:1 |đổi tên file trong images thành logo.jpg  |

> Ảnh chụp màn hình lưu trong thư mục `evidence/` (network.png, console.png).

### Báo cáo lỗi gửi trưởng nhóm

- **Context:**  Hiện tại website đang bị lỗi logo và không hiển thị giá gửi 
- **Expected:** 
- **Actual:** 
- **Log:** 

### Câu tìm kiếm Google

```text
(Ghi câu tìm kiếm vào đây – xoá dòng này)

```

## 4.7. Excel

> Phần Excel được chấm trực tiếp trên file `data/luot_gui_xe_thang_2.xlsx`, không cần ghi vào đây.
