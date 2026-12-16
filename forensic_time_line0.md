
# CTF Write-up: Forensic Git 0

- **Thể loại (Category):** Digital Forensics
- **Độ khó / Điểm số:** Medium / *150*
- **Mô tả:** 
---
## I. Tổng quan

Sau khi truy cập và kiểm tra ổ đĩa của bài làm, cấu trúc thư mục hiển thị ban đầu khá bình thường, rất nhiều file. Khá là lạc đường nên em sử dụng Hint 1, nội dung như sau: 
  ```text
  Nothing about the planted file's name, its directory or its contents sets it apart from the thousands of ordinary files around it. Its metadata does. Walk the whole tree, collect the timestamps of every entry, and read them as one list ordered by time rather than browsing the filesystem as a directory tree.
 ```
---
## II. Phân tích chi tiết và bằng chứng kỹ thuật
Dựa vào gợi ý **LIST ORDERED BY TIME**, có thể nghĩ đến mactime -> chuyển thành file để xem dễ dàng hơn. 
   ```text 
    & "C:\Users\ADMIN\Desktop\CTF\Tool\sleuthkit-4.14.0-win32\sleuthkit-4.14.0-win32\bin\fls.exe" -r -m / C:\Users\ADMIN\Downloads\partition4.img\partition4.img > body.txt
  ```
Lệnh này gọi **`fls.exe`** (The Sleuth Kit) để quét đệ quy (`-r`) ảnh đĩa `partition4.img`, xuất dữ liệu dạng *bodyfile* với gốc `/` (`-m /`) và ghi vào **`body.txt`** (`> body.txt`).
* **`fls.exe -r -m /`**: Liệt kê file/thư mục (kể cả mục đã xóa) và gắn prefix `/` để làm đầu vào dựng timeline.

Tiếp đó, xuất thành file .**csv**
  ```text 
  perl "C:\Users\ADMIN\Desktop\CTF\Tool\sleuthkit-4.14.0-win32\sleuthkit-4.14.0-win32\bin\mactime.pl" -b "C:\Users\ADMIN\Desktop\CTF\Tool\body.txt" > "C:\Users\ADMIN\Desktop\CTF\Tool\timeline.csv"
  ```
Sau đó, sắp xếp theo thời gian (Mtime)
![Ảnh minh họa cấu trúc thư mục](timeline-1.png)
Chú ý, có 2 dòng đến từ năm 1970 và 1985. Tuy nhiên **`/$OrphanFiles`** là một thư mục ảo (virtual directory) do FTK Imager tạo ra để gom nhóm các tệp tin bị mất liên kết với thư mục cha trong hệ thống tệp. Như vậy, phạm vi điều tra thu hẹp còn /bin/bcab, inode 4945. 
   ```text 
"C:\Users\ADMIN\Desktop\CTF\Tool\sleuthkit-4.14.0-win32\sleuthkit-4.14.0-win32\bin\icat.exe" "C:\Users\ADMIN\Downloads\partition4.img\partition4.img" 4945
   ```
tìm được nội dung ```71m311n3_0u7113r_h3r_43a2e7af```
> **Flag:** `academy{71m311n3_0u7113r_h3r_43a2e7af}`


