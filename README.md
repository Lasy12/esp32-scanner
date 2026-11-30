# ESP32 HUD Panel & Captive Portal

Firmware ESP32 untuk keperluan edukasi keamanan jaringan (BLE Spam, Captive Portal, Scanner, Repeater). 

⚠️ **Disclaimer:** Proyek ini hanya untuk tujuan edukasi. Penulis tidak bertanggung jawab atas penyalahgunaan.

## ✨ Fitur
- Captive Portal (DNS Redirect)
- BLE Spam (Apple, Samsung, Google, dll)
- Web Server Config (SSID, Pass, CH, TX Power, CPU)
- WiFi & BLE Scanner

## 🚀 Cara Install
1. **Clone / Download** repository ini.
2. Buka folder proyek menggunakan **VSCode** dan ekstensi **PlatformIO**.
3. Sesuaikan konfigurasi board di `platformio.ini` (default: ESP32).
4. Buka terminal PlatformIO, lalu jalankan **Upload Filesystem Image** (untuk mengunggah folder `data` ke LittleFS).
5. Klik **Upload** untuk melakukan flash firmware ke ESP32.
6. Sambungkan HP ke WiFi ESP32, lalu buka browser dan akses `192.168.4.1`.

---
## Arsitektur & Teknis

**Mengapa kode dipisah-pisah (struct & class)?**
> "Kamu tau kenapa rak buku dibuat? Kenapa semua buku tidak ditumpuk pada 1 buku (kebayang tebalnya)? Jika ditumpuk, lebih simple dibawa, tapi pasti pusing membacanya. Maka dari itu saya mengelompokkan kode dan fungsinya. Tapi saklar semua di `main.cpp` karena biar mudah membaca alurnya."

**Fitur Andalan (Scanner WPA2)**
> Scanner ini dirancang untuk menampung hingga 50+ Akses Poin dan MAC Client yang sedang terhubung, tanpa mengalami *memory leak* (RAM penuh).

**Cerita Debugging**
> "Jangan ditanyakan jika soal debugging. Setiap saya memperbaiki kebocoran di sana, terjadi banjir. **Tutup lubang, gali lubang.**"

---
## Simulasi Alur Kerja (Abstrak)

1. **Captive Portal / Rogue AP (Taksi):**
   Bayangkan saya sopir taksi dan anda penumpang. Kemana pun saya melaju, anda pasrah karena telah mempercayai saya. Tergantung kesadaran anda dan kerapian tampilan website. Jika mobilnya mencurigakan, anda pasti berpikir ini jebakan. Bedanya dengan kendaraan yang terlihat rapi, tentunya anda menilai dari tampilan. Realita jaman sekarang, manfaatkanlah kesempatan itu...

2. **BLE Spam (Sales Stiker):**
   Seperti *sales* mobil yang menawarkan unit dan anda tidak tertarik. Karena spam = terus mengulang. Anda tidak merespon ke-2 kalinya, tetapi *sales* itu datang lagi dan menempelkan stiker di jendela anda hingga penuh.
3. **Repeater (Pipa Sambung):**

   Penerus sinyal seperti arus DC yang terus mengalir. Singkatnya, repeater ini pipa. Bila di jarak 15 meter router sumber menjadi titik terakhir, peran ESP ada di sini. Jika titik sinyal terakhir di jarak 15 meter lalu anda menaruh ESP di jarak 14 meter (spek ESP 10 meter), maka jarak sinyal akan menjauh menjadi 14+10 = 24 meter. Lumayan, bisa menambal pipa yang bocor.

---
## Troubleshooting (Masalah Umum)

**ESP32 Mati Nyala (Brownout)?**
> Pastikan terlebih dahulu benar brownout atau bukan. Caranya? Lihat indikator lampu. Bila dia mati per sekian milis, itu brownout. Jika lampu cerah terang, itu WDT (masalah kode). Jika tidak WDT, Guru Mediator / Restart. Tenang aja semua ada solusinya.

> **Solusi:** Jangan colok ESP ke V > 5 (regulator bisa rusak). Coba pakai Elco 200~1k mikro, voltage sweet-nya di 16~25v. Masih bandel? Bisa coba jumper kabel (riskan). Hal ini berkaitan dengan Hardware, tidak bisa di-undo atau di Ctrl+Z. Lebih baik melihat tutorial terlebih dahulu.

**Channel WiFi Mentok di 1?**
> Masalah regulasi negara. Di Indonesia 1~13, di USA 1~11. Kode ini sudah di-bypass, tetapi tetap harus mengikuti aturan negara masing-masing 🙏.
