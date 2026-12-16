# CTF Write-up: DISKO 1
* **Thể loại (Category):** Digital Forensics
* **Độ khó / Điểm số:** Easy / 100 pts
* **Mô tả:** Can you find the flag in this disk image?
Download the disk image
---

## I. Tổng quan 
File .gz chứa một folder .dd
---

## II. Phân tích chi tiết và bằng chứng kỹ thuật
Nhìn sơ qua folder này, có vẻ như không có gì để khai thác. Tiến hành lần mò về dữ liệu raw của folder này.
Sử dụng hint 1 từ đề baif, ta có thể nghĩ đến string để lọc từ chứa flag ra. 
Flag của bài này có dạng academy{...}
Như vậy ta sẽ xem dạng string của folder và grip string "academy"
```text 
strings disko-1.dd | grep -i academy
```
> **Flag:** `academy{1t5_ju5t_4_5tr1n9_19d7626c}'
