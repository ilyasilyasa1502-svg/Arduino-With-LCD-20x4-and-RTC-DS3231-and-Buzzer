# Jam Digital Arduino dengan LCD 20x4 dan RTC DS3231

## Deskripsi Proyek

Proyek ini adalah implementasi jam digital berbasis Arduino yang menampilkan waktu dan tanggal secara real-time menggunakan modul RTC DS3231 dan layar LCD 20x4. Sistem ini juga dilengkapi dengan buzzer untuk fungsi alarm atau notifikasi (dapat dikembangkan lebih lanjut).

## Komponen Yang Digunakan

- **Mikrokontroler**: Arduino UNO
- **Display**: LCD 16x4 (20 kolom x 4 baris)
- **RTC (Real Time Clock)**: DS3231
- **Buzzer**: Untuk notifikasi/alarm
- **Kabel Jumper dan Breadboard**: Untuk koneksi antar komponen

## Fitur Utama

✅ Menampilkan jam dalam format digital (HH:MM:SS)  
✅ Menampilkan tanggal lengkap (Hari, Tanggal/Bulan/Tahun) dalam bahasa Indonesia  
✅ Synchronisasi waktu otomatis menggunakan modul RTC DS3231  
✅ Timezone support untuk berbagai wilayah  
✅ Backup baterai otomatis pada RTC (data waktu tetap tersimpan meski Arduino mati)  

## Koneksi Pin Arduino

| Komponen | Pin Arduino | Deskripsi |
|----------|------------|-----------|
| LCD RS | Pin 7 | Register Select |
| LCD EN | Pin 6 | Enable |
| LCD D4 | Pin 5 | Data Bit 4 |
| LCD D5 | Pin 4 | Data Bit 5 |
| LCD D6 | Pin 3 | Data Bit 6 |
| LCD D7 | Pin 2 | Data Bit 7 |
| RTC SDA | A4 | I2C Data Line |
| RTC SCL | A5 | I2C Clock Line |
| Buzzer | Pin 10 | Output untuk Buzzer |

## Library yang Digunakan

- **LiquidCrystal** (fmalpartida v1.5.0) - Untuk mengontrol LCD
- **RTClib** (Adafruit v2.1.4) - Untuk komunikasi dengan RTC DS3231

## Cara Menggunakan

### 1. Setup Environment

Pastikan Anda memiliki:
- PlatformIO terinstall
- Arduino IDE atau VS Code dengan PlatformIO extension

### 2. Clone atau Download Proyek

```bash
git clone <repository-url>
cd "Arduino With LCD 20x4 and RTC DS3231 and Buzzer"
```

### 3. Install Dependencies

Dependencies akan diinstall otomatis melalui PlatformIO saat build pertama kali.

### 4. Upload ke Arduino

```bash
pio run -t upload
```

Atau gunakan VS Code PlatformIO extension untuk upload.

### 5. Verifikasi

Setelah upload berhasil, LCD akan menampilkan:
- Baris pertama: Nama hari dan tanggal (contoh: "Senin, 06/05/2026")
- Baris kedua: Waktu dalam format HH:MM:SS
- Dan informasi tambahan sesuai pengembangan

## Struktur Kode

### main.cpp

- **setup()**: Inisialisasi LCD, RTC, dan pin buzzer
- **loop()**: Update display dengan waktu dan tanggal terkini
- **printAngka()**: Helper function untuk format dua digit
- **nameDay[]**: Array untuk nama hari dalam bahasa Indonesia

## Troubleshooting

### RTC Tidak Menyimpan Waktu

Jika modul RTC tidak menyimpan waktu setelah power off:
- Periksa koneksi pin SDA/SCL dengan benar
- Ganti baterai coin cell CR2032 pada modul RTC
- Pastikan pull-up resistor pada bus I2C sudah terpasang

### LCD Tidak Menampilkan Karakter

- Pastikan contrast/brightness LCD sudah diatur dengan benar (potentiometer pada LCD)
- Cek koneksi pin D4-D7 dan pin EN, RS
- Verifikasi tegangan supply LCD 5V

### Buzzer Tidak Aktif

- Buzzer saat ini belum fully implemented pada loop
- Bisa dikembangkan dengan menambahkan kondisi waktu tertentu untuk trigger buzzer

## Pengembangan Lebih Lanjut

Beberapa ide untuk pengembangan:
- [ ] Implementasi alarm dengan buzzer
- [ ] Tambah tombol untuk setting waktu
- [ ] Implementasi snooze timer
- [ ] Tampilkan suhu dari sensor DS3231
- [ ] Koneksi WiFi untuk sinkronisasi NTP time
- [ ] Web interface untuk kontrol jarak jauh

## Simulasi Wokwi

Proyek ini juga dapat disimulasikan menggunakan Wokwi dengan file konfigurasi `wokwi.toml` dan `diagram.json` yang tersedia di direktori proyek.

Untuk menjalankan simulasi:
1. Buka [Wokwi.com](https://wokwi.com/)
2. Upload atau gunakan file `diagram.json` dari proyek ini
3. Jalankan simulasi

## Resources dan Referensi

- [Arduino Official Documentation](https://www.arduino.cc/)
- [Adafruit RTClib Documentation](https://adafruit-rtclib.readthedocs.io/)
- [DS3231 Datasheet](https://datasheets.maximintegrated.com/en/ds/DS3231.pdf)
- [LiquidCrystal Library](https://www.arduino.cc/en/Reference/LiquidCrystal)
- [PlatformIO Documentation](https://docs.platformio.org/)

## Lisensi

Proyek ini tersedia di bawah lisensi MIT. Silakan gunakan dan modifikasi sesuai kebutuhan.

## Kontributor

Dibuat untuk Lab Robotik

## Catatan

Proyek ini merupakan implementasi dasar dari jam digital Arduino. Untuk fitur-fitur lebih advanced, silakan fork dan lakukan modifikasi sesuai kebutuhan spesifik Anda.

---

**Versi**: 1.0  
**Terakhir diupdate**: Mei 2026  
**Status**: Development
