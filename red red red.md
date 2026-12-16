# CTF Write-up: RED RED RED
* **Thể loại (Category):** Digital Forensics
* **Độ khó / Điểm số:** Easy / 100 pts
* **Mô tả:** RED RED RED Dowloand 
---

## I. Tổng quan 
Ảnh có màu đỏ, thế thôi 
---

## II. Phân tích chi tiết và bằng chứng kỹ thuật
## 1. Dùng exif tool để phân tích, tìm thấy bài thơ: 
```text 
Crimson heart, vibrant and bold,
Hearts flutter at your sight.
Evenings glow softly red,
Cherries burst with sweet life.
Kisses linger with your warmth.
Love deep as merlot.
Scarlet leaves falling softly,
Bold in every stroke.
```
Chú ý các chữ cái đầu tiên, C-H-E-C-K-L-S-B 
Ta có thể hiểu rằng đề bài muốn chúng ta kiểm tra LSB của hình ảnh này. 
## 2. Phân tích LSB 
Sử dụng tool zsteg để phân tích nhiều hơn về các thuộc tính của tấm ảnh này trên Linux. 
```text
zsteg -a red.png
```
![Ảnh minh họa cấu trúc thư mục](red_hash.png)
> **Flag:** `academy{r3d_1s_th3_ult1m4t3_cur3_f0r_54dn355_}`
