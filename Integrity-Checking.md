---
title: pannawat
---

# [Pannawat Ningcharoen](https://pannawat1233.github.io/)

# Integrity Checking in Linux

ตรวจสอบความถูกต้องสมบูรณ์ (Integrity) ของไฟล์ โดยเทียบค่า hash แบบ SHA-256 ก่อนและหลังแก้ไขไฟล์

## ขั้นตอนการทดลอง

### 1. สร้างไฟล์

```bash
echo "Hello Linux" > Pannawat.txt
```

### 2. แสดง content ของไฟล์

```bash
cat Pannawat.txt
```

**ผลลัพธ์**

```
Hello Linux
```

### 3. ตรวจสอบค่า hash ก่อนแก้ไข

```bash
sha256sum Pannawat.txt
```

**ผลลัพธ์**

```
e146847ece1962adcf2bf2ef6f68b8e9a8c97195ea7d43f93b5cfe5df4240d58  Pannawat.txt
```

### 4. แก้ไขไฟล์

```bash
echo "Pannawat Ningcharoen" > Pannawat.txt
```

### 5. แสดง content หลังแก้ไข

```bash
cat Pannawat.txt
```

**ผลลัพธ์**

```
Pannawat Ningcharoen
```

### 6. ตรวจสอบค่า hash หลังแก้ไข

```bash
sha256sum Pannawat.txt
```

**ผลลัพธ์**

```
f8c6612bc6c184750bb0afc4388a965dfb9285e82d409be3141f1d30d5c834fa  Pannawat.txt
```

## สรุปผล

ค่า hash ก่อนและหลังแก้ไขไม่ตรงกัน แสดงว่าเนื้อหาของไฟล์ถูกเปลี่ยนแปลงไปจากเดิม

## ภาพหน้าจอการทดลอง

![Integrity Checking](images/Integrity-Checking.png)
