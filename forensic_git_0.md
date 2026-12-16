# CTF Write-up: Forensic Git 0

- **Thể loại (Category):** Digital Forensics
- **Độ khó / Điểm số:** Easy / *100*
- **Mô tả:** 
---

## I. Tổng quan

Sau khi truy cập và kiểm tra ổ đĩa của bài làm, cấu trúc thư mục hiển thị ban đầu khá bình thường. Tuy nhiên, dựa trên gợi ý trực tiếp từ tên thử thách **"Forensic Git 0"**, mục tiêu cốt lõi của quá trình điều tra là truy tìm các thư mục hoặc tệp tin ẩn của hệ thống quản lý phiên bản Git (`.git`) còn lưu lại trên ổ đĩa.

![Ảnh minh họa cấu trúc thư mục](fogit1.png)

---

## II. Phân tích chi tiết và bằng chứng kỹ thuật

### 1. Khai thác thư mục `Code/secret` (Xác định định dạng Flag)

Tiến hành kiểm tra bên trong thư mục người dùng `/home/ctf-player`, phát hiện một thư mục có tên khá đáng nghi là `secret`.

- **Phân tích tệp tin:** Truy cập vào thư mục `secret`, tìm thấy một tệp văn bản (`.txt`). Đọc nội dung tệp này thu được thông tin hướng dẫn về định dạng flag chuẩn của hệ thống:
  ```text
  The CyLab Academy flag format is 'academy{}' where there is some leetspeak phrase in between the curly braces
  ```

---

### 2. Truy vết dữ liệu trong thư mục `.git`

Tiếp tục mở rộng tìm kiếm sang các thư mục ẩn và truy cập vào thư mục `.git`, phát hiện tệp `COMMIT_EDITMSG` (tệp hệ thống dùng để lưu trữ thông điệp của lần commit gần nhất).

- **Trích xuất dữ liệu:** Kiểm tra nội dung bên trong tệp `COMMIT_EDITMSG`, thu được một chuỗi ký tự: 
  ```text
  g17_1n_7h3_d15k_041217d8
  ```

---

## III. Kết quả (Flag)

Ghép nối định dạng chuẩn flag, ta được: 

```text
academy{g17_1n_7h3_d15k_041217d8}
```