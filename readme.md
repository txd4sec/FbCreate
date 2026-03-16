Requirements

Pastikan perangkat sudah memiliki:

- Python 3
- Git
- Internet connection

Python modules yang dibutuhkan:

- requests
- beautifulsoup4
- faker
- rich

---

Installation (Termux)

Update paket terlebih dahulu:

pkg update && pkg upgrade

Install paket yang dibutuhkan:

pkg install python git clang libxml2 libxslt

Upgrade pip:

pip install --upgrade pip

Install module Python:

pip install requests beautifulsoup4 faker rich

---

Clone Repository

Clone repository dari GitHub:

git clone https://github.com/txd4sec/FbCreate
cd FbCreate

---

Run Program

Jalankan program dengan:

python FbCaadmin
.py

---

First Run

Saat pertama kali dijalankan:

1. Script akan membuat device token

2. Token akan disimpan di file

token.key

3. Token harus diaktivasi oleh admin

4. kirim token anda ke admin untuk aktivasi 
