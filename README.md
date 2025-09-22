# 🎓 Absensi Otomatis USK | Automatic Attendance USK

**Bahasa Indonesia** | [English](#english)

Sistem absensi otomatis untuk mahasiswa Universitas Syiah Kuala menggunakan Python dan Selenium WebDriver.

## ✨ Fitur

- ✅ Absensi otomatis sesuai jadwal kuliah (Senin-Jumat, jam 08:00-21:00 WIB)
- 🔄 Berjalan otomatis menggunakan GitHub Actions
- 🛡️ Keamanan data dengan GitHub Secrets
- 📱 Notifikasi desktop saat absensi berhasil
- 🖼️ Screenshot otomatis untuk verifikasi
- ⏰ Zona waktu Asia/Jakarta

## 🚀 Cara Penggunaan

### Prerequisites

- Akun GitHub
- NPM (Nomor Pokok Mahasiswa) dan password SIMKULIAH USK
- Python 3.12+ (untuk menjalankan secara lokal)

### Setup GitHub Actions (Direkomendasikan)

1. **Fork repository ini** ke akun GitHub Anda

2. **Setup Secrets**
   - Pergi ke Settings → Secrets and variables → Actions
   - Tambahkan secrets berikut:
     - `NPM`: Nomor Pokok Mahasiswa Anda
     - `PASSWORD`: Password akun SIMKULIAH Anda

3. **Aktifkan Workflow**
   - Pergi ke tab Actions
   - Enable workflows jika diminta
   - Workflow akan berjalan otomatis sesuai jadwal

### Setup Lokal (Opsional)

```bash
# Clone repository
git clone <repository-url>
cd absensi-otomatis-usk

# Buat virtual environment
python -m venv myenv
source myenv/bin/activate  # Linux/Mac
# atau
myenv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirement.txt

# Buat file .env
echo "NPM=your_npm_here" > .env
echo "PASSWORD=your_password_here" >> .env

# Jalankan script
python absen.py
```

## ⚙️ Konfigurasi

### Jadwal Default
- **Hari**: Senin - Jumat
- **Jam**: 01:00 - 13:00 UTC (08:00 - 20:00 WIB)
- **Cron**: `'0 1-13 * * 1-5'`

### Mengubah Jadwal
Edit file `.github/workflows/absen.yml` pada bagian cron:
```yaml
schedule:
  - cron: '0 1-13 * * 1-5'  # Ubah sesuai kebutuhan
```

## 📁 Struktur Project

```
├── .github/workflows/
│   └── absen.yml          # GitHub Actions workflow
├── absen.py               # Script utama absensi
├── requirement.txt        # Dependencies Python
├── run_absen.sh          # Script untuk menjalankan lokal
├── .gitignore            # File yang diabaikan git
└── README.md             # Dokumentasi ini
```

## 🔧 Troubleshooting

### Login Gagal
- ✅ Pastikan NPM dan password benar
- ✅ Cek apakah ada CAPTCHA yang menghalangi
- ✅ Lihat screenshot `login_failed.png` untuk debugging

### Tombol Absen Tidak Ditemukan
- ✅ Cek apakah sedang dalam jam kuliah
- ✅ Pastikan ada jadwal kuliah pada hari tersebut
- ✅ Lihat screenshot `after_click.png` untuk verifikasi

### Error Lainnya
- ✅ Cek logs di GitHub Actions
- ✅ Lihat screenshot `error.png`
- ✅ Pastikan semua dependencies terinstall dengan benar

## 🔒 Keamanan

- Credentials disimpan aman menggunakan GitHub Secrets
- File `.env` sudah ada di `.gitignore` untuk mencegah commit credentials
- Script berjalan di environment terisolasi GitHub Actions

## 📈 Rencana Pengembangan

- [ ] **Multi-account support**: Eksekusi beberapa akun mahasiswa sekaligus
- [ ] **GUI Desktop**: Interface grafis untuk memudahkan penggunaan
- [ ] **Mobile app**: Aplikasi mobile untuk kontrol lebih mudah
- [ ] **Dashboard**: Web dashboard untuk monitoring absensi
- [ ] **Telegram bot**: Notifikasi via Telegram

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:

1. Fork repository ini
2. Buat branch fitur baru (`git checkout -b feature/amazing-feature`)
3. Commit perubahan (`git commit -m 'Add some amazing feature'`)
4. Push ke branch (`git push origin feature/amazing-feature`)
5. Buka Pull Request

## ⚠️ Disclaimer

- **Gunakan dengan bijak**: Tool ini dibuat untuk membantu mahasiswa, bukan untuk menggantikan kehadiran fisik
- **Tanggung jawab pengguna**: Pengguna bertanggung jawab penuh atas penggunaan tool ini
- **Tidak ada jaminan**: Developer tidak bertanggung jawab atas kegagalan absensi atau konsekuensi yang timbul

---

# English

Automatic attendance system for Syiah Kuala University students using Python and Selenium WebDriver.

## ✨ Features

- ✅ Automatic attendance according to class schedule (Monday-Friday, 08:00-21:00 WIB)
- 🔄 Runs automatically using GitHub Actions
- 🛡️ Data security with GitHub Secrets
- 📱 Desktop notifications when attendance is successful
- 🖼️ Automatic screenshots for verification
- ⏰ Asia/Jakarta timezone

## 🚀 How to Use

### Prerequisites

- GitHub account
- NPM (Student ID Number) and SIMKULIAH USK password
- Python 3.12+ (for local execution)

### GitHub Actions Setup (Recommended)

1. **Fork this repository** to your GitHub account

2. **Setup Secrets**
   - Go to Settings → Secrets and variables → Actions
   - Add the following secrets:
     - `NPM`: Your Student ID Number
     - `PASSWORD`: Your SIMKULIAH account password

3. **Activate Workflow**
   - Go to Actions tab
   - Enable workflows if prompted
   - Workflow will run automatically according to schedule

### Local Setup (Optional)

```bash
# Clone repository
git clone <repository-url>
cd absensi-otomatis-usk

# Create virtual environment
python -m venv myenv
source myenv/bin/activate  # Linux/Mac
# or
myenv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirement.txt

# Create .env file
echo "NPM=your_npm_here" > .env
echo "PASSWORD=your_password_here" >> .env

# Run script
python absen.py
```

## ⚙️ Configuration

### Default Schedule
- **Days**: Monday - Friday
- **Time**: 01:00 - 13:00 UTC (08:00 - 20:00 WIB)
- **Cron**: `'0 1-13 * * 1-5'`

### Changing Schedule
Edit `.github/workflows/absen.yml` file in the cron section:
```yaml
schedule:
  - cron: '0 1-13 * * 1-5'  # Change as needed
```

## 📁 Project Structure

```
├── .github/workflows/
│   └── absen.yml          # GitHub Actions workflow
├── absen.py               # Main attendance script
├── requirement.txt        # Python dependencies
├── run_absen.sh          # Local execution script
├── .gitignore            # Git ignored files
└── README.md             # This documentation
```

## 🔧 Troubleshooting

### Login Failed
- ✅ Make sure NPM and password are correct
- ✅ Check if there's a CAPTCHA blocking
- ✅ Check screenshot `login_failed.png` for debugging

### Attendance Button Not Found
- ✅ Check if it's during class hours
- ✅ Make sure there's a class schedule for that day
- ✅ Check screenshot `after_click.png` for verification

### Other Errors
- ✅ Check logs in GitHub Actions
- ✅ Check screenshot `error.png`
- ✅ Make sure all dependencies are installed correctly

## 🔒 Security

- Credentials stored securely using GitHub Secrets
- `.env` file is in `.gitignore` to prevent committing credentials
- Script runs in isolated GitHub Actions environment

## 📈 Development Plans

- [ ] **Multi-account support**: Execute multiple student accounts simultaneously
- [ ] **Desktop GUI**: Graphical interface for easier use
- [ ] **Mobile app**: Mobile application for easier control
- [ ] **Dashboard**: Web dashboard for attendance monitoring
- [ ] **Telegram bot**: Telegram notifications

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## ⚠️ Disclaimer

- **Use wisely**: This tool is made to help students, not to replace physical attendance
- **User responsibility**: Users are fully responsible for using this tool
- **No guarantee**: Developer is not responsible for attendance failures or resulting consequences

---

⭐ If this project helps you, don't forget to give it a star!

**Happy coding! 🚀**