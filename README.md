# BRUTEXMLRPC

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-XML--RPC-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Security](https://img.shields.io/badge/Security-Research-red?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20Termux-lightgrey?style=for-the-badge)
![License](https://img.shields.io/badge/License-Educational-blue?style=for-the-badge)

**WordPress XML-RPC Security Research Tool**

BRUTEXMLRPC adalah tools berbasis Python yang dirancang untuk membantu pemeriksaan keamanan endpoint XML-RPC pada website WordPress. Tools ini menggunakan HTTP Request untuk memeriksa ketersediaan endpoint XML-RPC dan mengidentifikasi konfigurasi yang perlu diperhatikan oleh administrator website. Fitur utamanya ditujukan untuk kebutuhan audit keamanan dan pengujian pada website yang dimiliki atau telah mendapatkan izin pengujian.

</div>

---

## 1. Tentang BRUTEXMLRPC

**BRUTEXMLRPC** adalah tools berbasis Python untuk pemeriksaan keamanan endpoint XML-RPC WordPress.

### Fitur

- Pemeriksaan endpoint XML-RPC WordPress.
- Pengecekan respons HTTP.
- Pemrosesan daftar target.
- Pengaturan timeout koneksi.
- Pemrosesan secara paralel.
- Penanganan koneksi yang gagal.
- Pelaporan hasil pemeriksaan.

## 2. Persyaratan

Sebelum menjalankan program, pastikan perangkat sudah memiliki:

- Python 3.9 atau versi lebih baru.
- Pip.
- Koneksi internet.
- Library Python yang diperlukan.

---

## 3. Instalasi Linux

Jalankan perintah berikut pada Terminal.

**Update package**

```bash
sudo apt update && sudo apt upgrade -y
```

**Install Python dan Git**

```bash
sudo apt install python3 python3-pip git -y
```

**Clone repository**

```bash
git clone https://github.com/RidXploit/BRUTAL.git
```

**Masuk ke direktori**

```bash
cd BRUTAL
```

**Install dependencies**

```bash
pip3 install -r requirements.txt
```

**Jalankan program**

```bash
python3 BRUTEFORCE.py
```

---

## 4. Instalasi Windows

Pastikan Python 3 sudah terinstal di perangkat Windows.

**Langkah 1 — Download repository**

Download repository BRUTEXMLRPC kemudian ekstrak file ZIP.

**Langkah 2 — Buka CMD atau PowerShell**

Masuk ke direktori program:

```powershell
cd BRUTAL
```

**Langkah 3 — Install dependencies**

```powershell
py -m pip install -r requirements.txt
```

**Langkah 4 — Jalankan program**

```powershell
py BRUTEFORCE.py
```

---

## 5. Instalasi Termux

**Update package**

```bash
pkg update && pkg upgrade -y
```

**Install Python dan Git**

```bash
pkg install python git -y
```

**Clone repository**

```bash
git clone https://github.com/RidXploit/BRUTAL.git
```

**Masuk ke direktori**

```bash
cd BRUTAL
```

**Install dependencies**

```bash
pip install -r requirements.txt
```

**Jalankan program**

```bash
python BRUTEFORCE.py
```

---

## 6. Struktur File

Contoh struktur direktori proyek:

```text
BRUTEXMLRPC/
│
├── BRUTEFORCE.py
│
├── requirements.txt
│
├── README.md
│
├── targets.txt
│
├── Rid-LoginSukses.txt
│
├── Rid-LoginGagal.txt
│
└── LICENSE
```

### Penjelasan File

| File | Fungsi |
|---|---|
| main.py | Program utama |
| requirements.txt | Daftar library Python |
| README.md | Dokumentasi program |
| targets.txt | Daftar website yang diizinkan untuk diaudit |
| LoginSucces.txt | File hasil login, jika terdapat pada implementasi terkait |
| LoginFailed.txt | File pencatatan percobaan login, jika terdapat pada implementasi terkait |
| LICENSE | Informasi lisensi |

---

**PENTING:**

- Gunakan hanya pada website milik sendiri atau yang telah memberikan izin tertulis.
- Jangan melakukan pengujian terhadap website pihak lain tanpa izin.
- Hormati kebijakan keamanan dan privasi pemilik website.
- Jangan menyalahgunakan hasil pemeriksaan untuk mendapatkan akses tanpa izin.

---

## 8. Contact & Community

<p align="center">
  <a href="https://t.me/+fcIoDX1T7OtiZGI1">
    <img src="https://cdn.simpleicons.org/telegram/26A5E4" width="16" height="16" alt="Telegram"> <b>TELEGRAM CHANNEL</b>
  </a>
  &nbsp; | &nbsp;
  <a href="https://whatsapp.com/channel/XXXXXXXX">
    <img src="https://cdn.simpleicons.org/whatsapp/25D366" width="16" height="16" alt="WhatsApp"> <b>WHATSAPP CHANNEL</b>
  </a>
  &nbsp; | &nbsp;
  <a href="https://t.me/CEO_KOPDES">
    <img src="https://cdn.simpleicons.org/telegram/26A5E4" width="16" height="16" alt="Developer"> <b>DEVELOPER CONTACT</b>
  </a>
</p>

<p align="center">
  <b>INDRAMAYU CHAOS SYSTEM</b>
</p>
