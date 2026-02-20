## Pengujian Akhir dan Verifikasi Sistem *FlatSat*

Bagian ini menjelaskan langkah pengujian menyeluruh setelah semua board selesai dirakit dan diuji secara terpisah — yaitu **Main Board**, **Battery Board**, dan **Solar Board**. Testing dilakukan dengan bentuk *FlatSat* (susunan papan terbuka) untuk memastikan setiap subsistem terhubung, bekerja dan terkoordinasi secara benar sebelum dilakukan stacking atau demonstrasi operasi.

---

## 9.1 Tujuan Pengujian FlatSat

Pengujian ini bertujuan untuk:

* Memastikan papan dan modul bekerja bersama
* Memastikan sistem dapat berjalan sendiri tanpa USB setelah power dari baterai
* Menguji sensor dan telemetry
* Menguji input daya dari solar panel
* Menguji integrasi perangkat lunak (firmware) dan ground station
* Mengukur respons sistem terhadap berbagai kondisi operasi
* Menyiapkan sistem untuk penggunaan lanjutan atau demonstrasi

---

## 9.2 Perlengkapan yang Dibutuhkan

Sebelum memulai pengujian, pastikan sudah menyiapkan:

✔ FlatSat stack (Main + Solar + Battery)

✔ Raspberry Pi atau mikrokontroler *on-board*

✔ Kamera (opsional, jika mencakup modul kamera)

✔ RBF (Remove Before Flight) pin

✔ Kabel USB (untuk monitor)

✔ Charger USB-C atau power supply

✔ Solar panel + lampu atau cahaya intens

✔ Ground Station software (FoxTelem / SSTV)

[Masukkan Gambar Perlengkapan FlatSat Testing]

---

## 9.3 Uji Battery & Main Boards

Sebelum semuanya dipasang bersama:

1. **Hubungkan Pi Zero ke Battery Board (terbalik)**
   Ini untuk menguji pasokan daya dari baterai.

2. **Pasang Main Board di atas Battery Board**
   Gunakan *stacking GPIO header*.

3. **Sambungkan antar board lewat jumper JST**
   Pastikan power bus dan ground tersambung.

4. **Pasang RBF pin pada Main Board**, kemudian sambungkan charger USB-C ke Battery Board.

5. **Cabut RBF pin → sistem menyala**
   LED baterai menyala, LED power pada Main Board menyala setelah beberapa detik, dan LED *transmit* mulai berkedip setelah ~30 detik menunjukkan firmware berjalan dan telemetri siap. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

6. **Login ke Pi Zero** dan jalankan perintah telemetri/config untuk melihat status battery & sensor. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

   ```
   CubeSatSim/config -v
   ```

7. Jika log menunjukkan tegangan baterai > 4 V dan arus negatif (menarik daya), artinya sistem sudah berjalan dari baterai tanpa USB. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

[Masukkan Gambar Uji Battery Board + Main Board Setup]

---

## 9.4 Uji Interaksi Main + Solar + Battery Boards

Setelah Board Main dan Battery lulus uji:

1. **Lepas RBF pin sementara**, pasang Solar Board di atas Main Board.

2. **Hubungkan jumper power dari Battery Board ke Solar Board** dan dari Solar Board ke Main Board. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

3. **Cabut RBF pin lagi** untuk memulai sistem dari baterai + solar jika ada cahaya hadir. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

4. Jalankan perintah:

   ```
   CubeSatSim/config -v
   ```

   Kamu harus melihat:

   * Tegangan baterai
   * Arus baterai (positif saat sistem menggunakan daya)
   * Tegangan panel solar (mis. +X, +Y, dsb)
   * Arus solar (jika panel diterangi)

   Sistem kemudian bisa berjalan menggunakan campuran energy dari baterai dan solar panel. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

5. **Periksa output telemetry di Ground Station (FoxTelem atau SSTV)** untuk memverifikasi data yang dikirim cocok dengan data sensor board dan input panel solar. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

[Masukkan Gambar FlatSat Full Test – Solar + Battery + Main Combined]

---

## 9.5 Hasil yang Diharapkan

### 🔹 LED Indikator

* LED power menyala setelah sistem boot
* LED *transmit* berkedip sesuai interval telemetri
* LED panel solar seharusnya menyala jika panel menerima cahaya yang cukup

---

### 🔹 Telemetri

Data telemetri yang ideal harus menunjukkan:

✔ Battery voltage
✔ Solar panel voltages untuk setiap sisi (+X, +Y, +Z, -X, -Y, -Z)
✔ Sensor status
✔ No data corruption

Gunakan Ground Station software seperti FoxTelem untuk visualisasi real-time. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

---

### 🔹 Konsistensi Power

Pastikan:

✔ Sistem berjalan selama beberapa menit tanpa USB
✔ Solar panel meningkatkan tegangan pada jalur yang tepat
✔ Tidak ada arus berlebihan yang menyebabkan shutdown

---

## 9.6 Shutdown dan Reset

Setelah pengujian:

1. Jalankan:

   ```
   sudo shutdown now
   ```

   di Pi Zero. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

2. Tunggu 30 detik.

3. **Pasang kembali RBF pin** dan perhatikan semua LED padam — ini menunjukkan sistem mati. ([[GitHub](https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing)][1])

---

## 9.7 Troubleshooting Selama FlatSat Testing

| Masalah                                | Solusi                                   |
| -------------------------------------- | ---------------------------------------- |
| Pi tidak menyala                       | Periksa koneksi baterai & polarity       |
| LED power tidak menyala                | Periksa regulator daya & jumper          |
| Solar panel tidak memengaruhi tegangan | Periksa polaritas panel & proteksi diode |
| Telemetri tidak muncul                 | Periksa Ground Station software setup    |
| Data sensor invalid                    | Cek kabel I2C / SPI dan alamat sensor    |

---

## 9.8 Kriteria Lulus Pengujian FlatSat

FlatSat dinyatakan berhasil jika:

✔ LED power & telemetry bekerja stabil

✔ Sistem dapat berjalan dari baterai tanpa USB

✔ Solar panel menunjukkan output saat terpapar cahaya

✔ Ground Station menerima dan mendecode telemetry

✔ Tidak ada error fatal atau crash firmware

---
[1]: https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing "Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub"