# CTF Write-up: Flag in Flame
- **Thể loại (Category):** Digital Forensics
- **Độ khó / Điểm số:** Easy / *100*
- **Mô tả:** The SOC team discovered a suspiciously large log file after a recent breach. When they opened it, they found an enormous block of encoded text instead of typical logs. Could there be something hidden within? Your mission is to inspect the resulting file and reveal the real purpose of it. The team is relying on your skills to uncover any concealed information within this unusual log. Download the encoded data here. Be prepared—the file is large, and examining it thoroughly is crucial.
---
## I. Tổng quan
Sau khi truy cập và kiểm tra file bài làm, nội dung gồm nhiều kí tự rối mắt. 
## II. Phân tích chi tiết và bằng chứng kỹ thuật
![Ảnh minh họa cấu trúc thư mục](flame.png), 
Có thể suy đoạn dựa vào kí tự đệm ```=``` ở cuối file, có thể đây là kiểu mã hóa  
```text
 certutil -decode "C:\Users\ADMIN\Downloads\logs.txt" "C:\Users\ADMIN\Downloads\outputbase.txt"
 ```
 hoặc linux 
```base64 -d logs.txt > outputbase.txt``` 
Khi kiểm tra file ở dạng HEX, thấy ```IDHR ```, thử chuyển thành file **.png**

![Ảnh minh họa cấu trúc thư mục](flame2.png)

> **Flag:** `academy{forensics_analysis_is_amazing_1c6b929d}`
