# CTF Write-up: Hidden in Plain Sight

- **Category:** Digital Forensics
- **Difficulty:** Easy
- **Points:** 100
- **Challenge Description:** Hidden in plain sight

---

## I. Overview

Thử thách cung cấp một tệp hình ảnh có vẻ bình thường. 

## II. Technical Analysis

### 1. Inspecting Image Metadata

Đầu tiên, sử dụng **ExifTool** để kiểm tra metadata của tệp hình ảnh.

Trong quá trình phân tích, ta phát hiện trường `Comment` chứa một chuỗi dữ liệu đáng chú ý:

```text
c3RlZ2hpZGU6Y0VGNmVuZHZjbVE9
```

Đây không phải nội dung văn bản thông thường. Chuỗi có đặc điểm của dữ liệu được mã hóa Base64.

### 2. Decoding Base64 – First Layer

Sử dụng công cụ [Hashes.com](https://hashes.com/en/tools/hash_identifier) để kiểm tra định dạng chuỗi, kết quả cho thấy:

```text
c3RlZ2hpZGU6Y0VGNmVuZHZjbVE9
- Possible algorithms: Base64 Encoded String
```

Tiến hành giải mã Base64, thu được:

```text
steghide:cEF6endvcmQ=
```

Kết quả này cung cấp hai thông tin quan trọng:

- `steghide`: Tên một công cụ thường được sử dụng trong Steganography để nhúng và trích xuất dữ liệu ẩn trong các tệp đa phương tiện.
- `cEF6endvcmQ=`: Một chuỗi có cấu trúc tương tự Base64, cho thấy dữ liệu vẫn còn một lớp mã hóa khác.

### 3. Decoding Base64 – Second Layer

Tiếp tục giải mã chuỗi Base64 còn lại:

```text
cEF6endvcmQ=
```

Kết quả thu được:

```text
pAzzword
```

Đây là mật khẩu được cung cấp để phục vụ bước trích xuất dữ liệu ẩn bằng Steghide.

Như vậy, quá trình phân tích đã xác định được công cụ cần sử dụng và mật khẩu tương ứng.

### 4. Extracting Hidden Data

Sử dụng **Steghide** cùng mật khẩu vừa tìm được để kiểm tra và trích xuất dữ liệu được nhúng trong hình ảnh.

Sau khi trích xuất, thu được flag của thử thách.

![Extracted evidence](hiden.png)

## III. Flag

```text
academy{h1dd3n_1n_1m4g3_71ae1957}
```

