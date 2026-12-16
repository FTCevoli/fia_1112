# CTF Write-up: Riddle Registry
* **Thể loại (Category):** Digital Forensics
* **Độ khó / Điểm số:** Easy / 100 pts
* **Mô tả:** Hi, intrepid investigator! 📄🔍 You've stumbled upon a peculiar PDF filled with what seems like nothing more than garbled nonsense. But beware! Not everything is as it appears. Amidst the chaos lies a hidden treasure—an elusive flag waiting to be uncovered. Find the PDF file here and uncover the flag within the metadata.
---

## I. Tổng quan 
File pdf có nhiều chỗ bị bôi đen
---

## II. Phân tích chi tiết và bằng chứng kỹ thuật
## 1. Dùng (https://pics.io/pdf-metadata-viewer) để phân tích
Có dòng ghi chú (Author):
```text
YWNhZGVteXtwdXp6bDNkX20zdGFkYXRhX2YwdW5kIV80NzcwZDRlY30=
```
Đây là đoạn base64 ->
> **Flag:** `academy{puzzl3d_m3tadata_f0und!_4770d4ec}`
