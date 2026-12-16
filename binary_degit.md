# CTF Write-up: Binary Digit
- **Category:** Digital Forensics
- **Difficulty:** Easy
- **Points:** 100

---

## I. Overview

Thử thách cung cấp một tệp văn bản chứa duy nhất hai ký tự `0` và `1`.

## II. Technical Analysis

### 1. Initial Inspection

Sau khi mở tệp được cung cấp, có thể nhận thấy nội dung chỉ bao gồm hai ký tự:

```text
1111111111011000111111111110000000000000000100000100101001000......
```

Tuy nhiên, chỉ nhận diện được Binary vẫn chưa đủ để giải mã chính xác. Cần xác định cách chia chuỗi bit thành từng nhóm phù hợp. Đây là lúc cần sài hint

### 2. Analyzing the Hint

Đề bài cung cấp hint 1:

```text
Total is a multiple of eight
```

Gợi ý này cho biết tổng số bit trong dữ liệu là bội số của 8.


### 3. Decoding with CyberChef

Sử dụng công cụ **CyberChef** để giải mã dữ liệu.
1. Đưa toàn bộ chuỗi nhị phân vào ô Input.
2. Tìm operation `From Binary`.
3. Thiết lập `Length = 8` để chia dữ liệu thành các nhóm 8 bit.
=> sau khi làm đẹp thì ta thu được flag
```text
academy{h1dd3n_1n_th3_b1n4ry_fd12019b}
```

