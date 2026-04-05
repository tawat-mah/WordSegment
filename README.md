# WordSegment
5 Domains Hackathon
# Thai Word Segmentation — Typhoon API
**Super AI Engineer Season 6 — Word Segmentation Task**

**ผู้จัดทำ:** ธวัช มหิทธิ (Tawat Mah) — รหัส 607745  
**GitHub:** [tawat-mah](https://github.com/tawat-mah)

---

## 📌 รายละเอียดโปรเจกต์

ระบบตัดคำภาษาไทยอัตโนมัติ โดยใช้ **Typhoon LLM API** (Thai LLM) ร่วมกับ **PyThaiNLP** เป็น fallback  
ผลลัพธ์อยู่ในรูปแบบ **BIEO Tagging** สำหรับส่ง submission

---

## 🗂️ โครงสร้างโปรเจกต์

| Section | หัวข้อ | รายละเอียด |
|---------|--------|------------|
| Section 1 | Setup & Install | ติดตั้ง Libraries และ Config Typhoon API |
| Section 2 | Load Data | โหลดข้อมูลจาก Google Drive |
| Section 3 | Typhoon Word Segmentation | ส่ง Text ให้ Typhoon API ตัดคำ |
| Section 4 | Process All Chunks | ประมวลผลข้อมูลทั้งหมดแบบ Batch |
| Section 5 | Validate & Save Submission | ตรวจสอบและบันทึกไฟล์ผลลัพธ์ |

---

## 🛠️ เครื่องมือที่ใช้

```
Python 3
requests
tqdm
pythainlp
Google Colab (GPU: T4)
Typhoon API (Thai LLM)
```

---

## 🔐 การตั้งค่า API Key

ใช้ **Colab Secrets** เพื่อความปลอดภัย:
1. กดไอคอน 🔑 ด้านซ้ายใน Colab
2. Add new secret → Name: `ThaiLLM`
3. Value: ใส่ API Key ของคุณ

---

## 📂 ไฟล์ที่เกี่ยวข้อง

| ไฟล์ | คำอธิบาย |
|------|----------|
| `607745_ธวัช.ipynb` | Jupyter Notebook หลัก |
| `ws_test.txt` | ข้อมูล Input สำหรับตัดคำ |
| `ws_sample_submission.csv` | ตัวอย่าง format การ submit |
| `ws_submission_typhoon.csv` | ผลลัพธ์ที่ใช้ส่ง (Output) |

---

## ✅ ผลลัพธ์

```
Total chars      : 37,248
Expected tags    : 35,182
Tagged           : 35,182
Missing          : 0
Invalid tags     : 0
Whitespace tagged: 0

✅ Validation PASSED!
```

---

## 📋 รูปแบบ Output (BIEO Tagging)

```csv
Id,Predicted
1,B_WORD
2,I_WORD
3,E_WORD
4,B_WORD
...
```

| Tag | ความหมาย |
|-----|----------|
| `B_WORD` | Beginning — อักขระแรกของคำ |
| `I_WORD` | Inside — อักขระกลางคำ |
| `E_WORD` | End — อักขระสุดท้ายของคำ |
| `O_WORD` | One — คำที่มีอักขระเดียว |

---

## 🚀 วิธีรัน

1. เปิดไฟล์ใน [Google Colab](https://colab.research.google.com/)
2. ตั้งค่า Secret `ThaiLLM` ด้วย Typhoon API Key
3. Mount Google Drive และวางไฟล์ `ws_test.txt` ในโฟลเดอร์ที่กำหนด
4. รัน Cell ตามลำดับจาก Section 1 ถึง Section 5
5. ดาวน์โหลด `ws_submission_typhoon.csv` จาก Cell 5.4

