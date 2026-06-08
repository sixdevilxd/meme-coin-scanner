# 📱 PANDUAN SETUP DI HP - STEP BY STEP UNTUK PEMULA

Panduan lengkap untuk menjalankan Meme Coin Scanner di HP menggunakan Termux.

---

## 🎯 TUJUAN

Di panduan ini, kamu akan belajar:
- ✅ Install Termux di HP
- ✅ Install Python
- ✅ Download project dari GitHub
- ✅ Jalankan scanner
- ✅ Analisis meme coin pertamamu

**Waktu yang dibutuhkan: ~15 menit**

---

## 📋 PERSYARATAN

- HP Android (iOS tidak support Termux)
- Koneksi internet
- Storage kosong minimal 500MB
- Tidak perlu root

---

## 🚀 LANGKAH 1: INSTALL TERMUX

### Apa itu Termux?

Termux adalah terminal emulator untuk Android yang memungkinkan kamu menjalankan command Linux di HP.

### Cara Install:

1. **Buka Google Play Store**
2. **Ketik "Termux"** di kolom pencarian
3. **Cari aplikasi dari Fredrik Fornwall** (official)
4. **Tap "Install"**
5. **Tunggu sampai selesai**

### Verifikasi:

- Buka Termux
- Seharusnya muncul terminal dengan format: `$ ` atau `# `

✅ Jika muncul, Termux sudah siap!

---

## 🐍 LANGKAH 2: INSTALL PYTHON

Copy-paste command ini satu persatu di Termux:

### 2.1 Update Package Manager

```bash
pkg update
```

### 2.2 Install Python

```bash
pkg install python -y
```

### 2.3 Verifikasi Python Terinstall

```bash
python --version
```

**Output yang diharapkan:**
```
Python 3.11.x (atau versi terbaru)
```

✅ Jika muncul version, Python sudah berhasil!

---

## 📥 LANGKAH 3: DOWNLOAD PROJECT

### 3.1 Install Git

```bash
pkg install git -y
```

### 3.2 Clone Repository

```bash
cd ~
git clone https://github.com/sixdevilxd/meme-coin-scanner.git
```

### 3.3 Masuk ke Folder

```bash
cd meme-coin-scanner
```

### 3.4 Lihat File yang Ada

```bash
ls -la
```

✅ Project sudah berhasil didownload!

---

## 📦 LANGKAH 4: INSTALL DEPENDENCIES

### 4.1 Install Requirements

```bash
pip install -r requirements.txt
```

Atau install hanya requests:

```bash
pip install requests
```

### 4.2 Verifikasi Instalasi

```bash
python -c "import requests; print('OK')"
```

**Output:** `OK`

✅ Dependencies sudah siap!

---

## ▶️ LANGKAH 5: JALANKAN SCANNER

### 5.1 Jalankan Demo (RECOMMENDED UNTUK PEMULA)

```bash
python demo.py
```

**Yang akan terjadi:**
1. Scanner menampilkan 3 contoh token (safe, medium, risky)
2. Setiap contoh dianalisis dengan penjelasan
3. Di akhir, kamu bisa coba scan token sendiri

### 5.2 Jalankan App Menu Utama

```bash
python app.py
```

**Yang akan terjadi:**
1. Menu akan muncul dengan opsi:
   - 1. Scan Token
   - 2. Contoh Analisis
   - 3. Keluar

---

## 📊 LANGKAH 6: CARA MENGGUNAKAN

### Dapatkan Token Address:

1. **Buka Solscan.io** (untuk Solana) atau **Etherscan.io** (untuk Ethereum)
2. **Cari coin yang ingin dianalisis**
3. **Copy contract address**
4. **Paste ke Termux** (long press, paste)

**Contoh token address Solana:**
```
EPjFWaLb3oDHZB8hZ8M7rrFXZVBnZF8VkzHkPwJ6V7T2
```

---

## 🎯 LANGKAH 7: MEMBACA HASIL

### Score Breakdown:

```
🟢 SAFE (80-100)           → Investasi aman
✅ LOW RISK (60-79)        → Cukup aman untuk entry kecil
⚡ MEDIUM (40-59)          → HATI-HATI! Ada risiko
⚠️ HIGH RISK (20-39)       → JANGAN MASUK!
❌ CRITICAL (<20)          → HINDARI SEPENUHNYA!
```

### Contoh Output:

```
==================================================
                HASIL ANALISIS
==================================================

TOKEN INFO:
  Nama: Meme Token (MEME)
  Price: $0.00001234
  Market Cap: $1,234,567
  Umur: 48.5 jam
  Holders: 15,234

SAFETY SCORE:
  ✅ LOW RISK - 68.5/100

✓ POSITIF:
  • Liquidity tinggi: $2,500,000
  • Holder seimbang: Top 10 punya 28.3%
  • Sudah lama launch: 48 jam

✗ RISIKO:
  • Kenaikan price 320% dalam 24 jam

REKOMENDASI:
  Cukup aman untuk entry kecil. Pantau komunitas.
```

---

## 💡 TRADING TIPS BERDASARKAN SCORE

### 🟢 Score 80+ (SAFE)
```
Entry: 1-2% portfolio
Stop Loss: -20%
Target: +100%
```

### ✅ Score 60-79 (LOW RISK)
```
Entry: 0.5-1% portfolio
Stop Loss: -15%
Target: +50%
```

### ⚡ Score 40-59 (MEDIUM)
```
Entry: 0.2-0.5% portfolio
Stop Loss: -10%
Target: +25%
```

### ⚠️ Score <40 (HIGH RISK)
```
JANGAN MASUK!
Cari token lain yang lebih aman
```

---

## 🔧 TROUBLESHOOTING

### Error: "Python not found"
```bash
pkg install python -y
```

### Error: "ModuleNotFoundError: No module named 'requests'"
```bash
pip install requests
```

### Error: "git: command not found"
```bash
pkg install git -y
```

### File tidak ditemukan
```bash
cd ~/meme-coin-scanner
ls -la
python demo.py
```

---

## ⚠️ DISCLAIMER

```
⚠️ INI BUKAN FINANCIAL ADVICE ⚠️

Investasi di crypto SANGAT BERISIKO!
- Bisa total loss
- Rugpull bisa terjadi kapan saja
- Hanya invest yang mampu hilang
- DYOR (Do Your Own Research)

"Invest with head, not emotion!"
```

---

## ✅ SELESAI!

Selamat! Kamu sudah berhasil setup Meme Coin Scanner di HP! 🎉

**Happy Trading! 🚀**
