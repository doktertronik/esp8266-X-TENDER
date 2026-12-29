# X-TENDER — ESP8266 Wi-Fi Repeater / NAPT Extender

> Firmware berbasis ESP8266 untuk menghubungkan perangkat ke jaringan Wi-Fi upstream (STA), lalu membagikan koneksi melalui SoftAP. Dilengkapi Web UI, captive-network probe handling, monitor klien pada OLED, dan opsi administrasi sesuai edisi firmware.

**Project:** X-TENDER  
**Author:** doktertronik  
**Support / project updates:** https://t.me/dokter_tronik

---

X-TENDER menggunakan ESP8266 dalam mode **WIFI_AP_STA**. ESP8266 dapat tersambung ke Wi-Fi upstream sebagai Station (STA), sekaligus menyediakan jaringan Access Point (SoftAP) untuk perangkat klien. Fitur NAPT pada lwIP digunakan untuk meneruskan koneksi IP dari SoftAP ke jaringan upstream.

Firmware menyediakan dashboard Web UI untuk pemindaian jaringan, koneksi ke Wi-Fi upstream, pemantauan status, pengaturan jaringan, serta kontrol repeater. OLED I2C dapat menampilkan status dan perangkat yang tersambung.

> **Penting:** X-TENDER bukan penguat RF. Jangkauan dan kestabilan tetap bergantung pada kemampuan radio ESP8266, kualitas sinyal upstream, catu daya, interferensi, dan jumlah klien.

## Fitur

- **Wi-Fi AP + STA:** ESP8266 dapat menjadi klien jaringan upstream dan menyediakan SoftAP.
- **NAPT:** penerusan koneksi IP dari SoftAP ke jaringan upstream menggunakan lwIP NAPT.
- **Web UI:** dashboard dan halaman pengaturan melalui browser.
- **Wi-Fi scan:** mencari SSID yang terdeteksi; pemindaian SSID tersembunyi.
- **Connect / Stop:** menghubungkan ke jaringan upstream dan menghentikan koneksi repeater dari dashboard.
- **Status jaringan:** menampilkan status STA, SSID upstream, IP STA, SSID AP, dan RSSI melalui endpoint status.
- **Daftar klien:** menampilkan alamat IP dan MAC perangkat yang terhubung ke SoftAP.
- **Pengaturan SoftAP:** SSID, password, autentikasi AP, dan batas klien.
- **Dukungan bahasa:** Indonesia (default) dan Inggris.
- **OLED I2C:** dukungan driver SSD1306 dan SH1106 128×64 melalui U8g2.
- **OLED dashboard:** menampilkan SSID/status, indikator jumlah klien, daftar sebagian IP klien, serta marquee daftar perangkat yang diblokir.
- **LED status:** pola kedip berubah berdasarkan status koneksi STA dan jumlah klien.
- **Firmware update melalui browser:** endpoint `/update` disediakan oleh ESP8266HTTPUpdateServer.
- **Device blocking:** daftar blokir berbasis MAC, dengan kapasitas hingga 16 alamat MAC pada konfigurasi saat ini.
- **blocked portal:** klien yang diblokir diarahkan ke halaman pemberitahuan blokir.
- **Penyimpanan konfigurasi:** pengaturan disimpan di EEPROM emulation.
- **Restart dan Factory Reset:** tersedia melalui Web UI; reset fisik memakai tombol GPIO0.

Fitur yang memerlukan koneksi upstream tidak akan menyediakan akses internet jika ESP8266 belum berhasil tersambung ke jaringan upstream.

| Fitur | FREE EDITION | PRO EDITION |
|---|---:|---:|
| SoftAP X-TENDER | ✓ | ✓ |
| Koneksi Wi-Fi upstream (STA) | ✓ | ✓ |
| NAPT / repeater | ✓ | ✓ |
| Web UI dan login | ✓ | ✓ |
| Scan jaringan Wi-Fi biasa | ✓ | ✓ |
| Pengaturan SSID AP | ✓ | ✓ |
| Pengaturan password AP | ✓ | ✓ |
| Pengaturan batas klien (max 10) | ✓ | ✓ |
| Pilihan bahasa Indonesia / Inggris | ✓ | ✓ |
| OLED SSD1306 / SH1106 | ✓ | ✓ |
| Monitor klien pada OLED | ✓ | ✓ |
| Melihat SSID tersembunyi | — | ✓ |
| Mengubah kredensial login Web UI dari Settings | — | ✓ |
| Mengatur autentikasi/password AP melalui kontrol | — | ✓ |
| Melihat dan memblokir perangkat berdasarkan MAC | — | ✓ |
| Blocked / ROGUE portal untuk klien terblokir | — | ✓ |
| Upload firmware dari dashboard | ✓ | — |
| Factory Reset dari Web UI | ✓ | ✓ |
| Factory Reset melalui tombol fisik GPIO0 | ✓* | ✓* |

### Komponen utama

| Komponen | Jumlah | Keterangan |
|---|---:|---|
| Wemos D1 mini / ESP8266 yang kompatibel | 1 | Board utama |
| OLED I2C SSD1306/S1106 | 1 | Opsional |
| Push button momentary | 1 | Tombol Factory Reset |
| Catu daya | 1 | Disarankan 5 V |


### Diagram koneksi

<img width="829" height="510" alt="X-TENDER" src="https://github.com/user-attachments/assets/1949220c-f02f-487a-b7b8-8d712d1f3232" />

### Pemetaan Pin

| Fungsi | Pin Wemos D1 mini | GPIO ESP8266 | Sambungan |
|---|---|---:|---|
| OLED SDA | D2 | GPIO4 | SDA OLED |
| OLED SCL | D1 | GPIO5 | SCL OLED |
| OLED VCC | 3V3 | — | VCC OLED |
| OLED GND | G | — | GND OLED |
| Factory Reset | D3 | GPIO0 | Satu kaki tombol |
| Ground tombol | G | — | Kaki tombol lainnya |

**Catatan listrik dan boot:**

- Pastikan modul OLED yang digunakan kompatibel dengan logika I2C 3,3 V ESP8266. Sambungkan VCC ke 3V3 jika modul mendukungnya.
- GPIO0 adalah pin boot-strap ESP8266. GPIO0 harus berada pada kondisi HIGH saat reset/power-on normal untuk menjalankan sketch dari flash.
- Menahan tombol yang menghubungkan GPIO0 ke GND ketika board dinyalakan atau di-reset dapat membuat ESP8266 masuk ke mode pemrograman (bootloader), sehingga sketch tidak berjalan.
- Karena kode memeriksa tombol pada awal `setup()`, lakukan pengujian tombol dengan hati-hati. Jangan menahan tombol ketika melakukan power-cycle/reset board.

---

## Penggunaan Web UI

1. Nyalakan ESP8266.
2. Cari jaringan SoftAP `X-TENDER`.
3. Hubungkan ponsel/komputer ke AP tersebut.
4. Buka `http://4.4.4.4`.
5.Username: doktertronik Password: admin123
6. Gunakan **SCAN WIFI** untuk mencari jaringan upstream.
7. Pilih SSID dan masukkan password yang benar, lalu jalankan koneksi.
8. Setelah STA berhasil tersambung dan NAPT aktif, klien dapat menggunakan SSID AP yang dikonfigurasi.
9. Gunakan **STOP REPEATER** dari dashboard untuk memutus koneksi upstream dan menghentikan NAPT.


tombol FACTORY RESET menggunakan **D3/GPIO0** dan harus terdeteksi LOW selama sekitar **3 detik** pada pemeriksaan awal startup. Saat ambang tercapai, firmware menghapus area EEPROM konfigurasi, lalu melakukan restart.


## Ulasan

X-TENDER menggabungkan fungsi repeater AP+STA, NAPT, Web UI, dan OLED monitor dalam satu firmware ESP8266. Kelebihan pendekatannya adalah konfigurasi dapat dilakukan melalui browser tanpa perlu mengubah parameter setiap kali ingin memilih jaringan upstream. OLED juga memberi ringkasan status dan klien secara lokal.

