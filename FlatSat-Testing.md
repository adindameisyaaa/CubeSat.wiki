<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Pengujian Akhir dan Verifikasi Sistem <em>FlatSat</em></h2><p>Bagian ini menjelaskan langkah pengujian menyeluruh setelah semua board selesai dirakit dan diuji secara terpisah — yaitu <strong>Main Board</strong>, <strong>Battery Board</strong>, dan <strong>Solar Board</strong>. Testing dilakukan dengan bentuk <em>FlatSat</em> (susunan papan terbuka) untuk memastikan setiap subsistem terhubung, bekerja dan terkoordinasi secara benar sebelum dilakukan stacking atau demonstrasi operasi.</p><hr><h2>9.1 Tujuan Pengujian FlatSat</h2><p>Pengujian ini bertujuan untuk:</p><ul><li><p>Memastikan papan dan modul bekerja bersama</p></li><li><p>Memastikan sistem dapat berjalan sendiri tanpa USB setelah power dari baterai</p></li><li><p>Menguji sensor dan telemetry</p></li><li><p>Menguji input daya dari solar panel</p></li><li><p>Menguji integrasi perangkat lunak (firmware) dan ground station</p></li><li><p>Mengukur respons sistem terhadap berbagai kondisi operasi</p></li><li><p>Menyiapkan sistem untuk penggunaan lanjutan atau demonstrasi</p></li></ul><hr><h2>9.2 Perlengkapan yang Dibutuhkan</h2><p>Sebelum memulai pengujian, pastikan sudah menyiapkan:</p><p>✔ FlatSat stack (Main + Solar + Battery)<br>✔ Raspberry Pi atau mikrokontroler <em>on-board</em><br>✔ Kamera (opsional, jika mencakup modul kamera)<br>✔ RBF (Remove Before Flight) pin<br>✔ Kabel USB (untuk monitor)<br>✔ Charger USB-C atau power supply<br>✔ Solar panel + lampu atau cahaya intens<br>✔ Ground Station software (FoxTelem / SSTV)</p><p>[Masukkan Gambar Perlengkapan FlatSat Testing]</p><hr><h2>9.3 Uji Battery &amp; Main Boards</h2><p>Sebelum semuanya dipasang bersama:</p><ol><li><p><strong>Hubungkan Pi Zero ke Battery Board (terbalik)</strong><br>Ini untuk menguji pasokan daya dari baterai.</p></li><li><p><strong>Pasang Main Board di atas Battery Board</strong><br>Gunakan <em>stacking GPIO header</em>.</p></li><li><p><strong>Sambungkan antar board lewat jumper JST</strong><br>Pastikan power bus dan ground tersambung.</p></li><li><p><strong>Pasang RBF pin pada Main Board</strong>, kemudian sambungkan charger USB-C ke Battery Board.</p></li><li><p><strong>Cabut RBF pin → sistem menyala</strong><br>LED baterai menyala, LED power pada Main Board menyala setelah beberapa detik, dan LED <em>transmit</em> mulai berkedip setelah ~30 detik menunjukkan firmware berjalan dan telemetri siap. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li><li><p><strong>Login ke Pi Zero</strong> dan jalankan perintah telemetri/config untuk melihat status battery &amp; sensor. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p><pre><code>CubeSatSim/config -v
</code></pre></li><li><p>Jika log menunjukkan tegangan baterai &gt; 4 V dan arus negatif (menarik daya), artinya sistem sudah berjalan dari baterai tanpa USB. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li></ol><p>[Masukkan Gambar Uji Battery Board + Main Board Setup]</p><hr><h2>9.4 Uji Interaksi Main + Solar + Battery Boards</h2><p>Setelah Board Main dan Battery lulus uji:</p><ol><li><p><strong>Lepas RBF pin sementara</strong>, pasang Solar Board di atas Main Board.</p></li><li><p><strong>Hubungkan jumper power dari Battery Board ke Solar Board</strong> dan dari Solar Board ke Main Board. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li><li><p><strong>Cabut RBF pin lagi</strong> untuk memulai sistem dari baterai + solar jika ada cahaya hadir. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li><li><p>Jalankan perintah:</p><pre><code>CubeSatSim/config -v
</code></pre><p>Kamu harus melihat:</p><ul><li><p>Tegangan baterai</p></li><li><p>Arus baterai (positif saat sistem menggunakan daya)</p></li><li><p>Tegangan panel solar (mis. +X, +Y, dsb)</p></li><li><p>Arus solar (jika panel diterangi)</p></li></ul><p>Sistem kemudian bisa berjalan menggunakan campuran energy dari baterai dan solar panel. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li><li><p><strong>Periksa output telemetry di Ground Station (FoxTelem atau SSTV)</strong> untuk memverifikasi data yang dikirim cocok dengan data sensor board dan input panel solar. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li></ol><p>[Masukkan Gambar FlatSat Full Test – Solar + Battery + Main Combined]</p><hr><h2>9.5 Hasil yang Diharapkan</h2><h3>🔹 LED Indikator</h3><ul><li><p>LED power menyala setelah sistem boot</p></li><li><p>LED <em>transmit</em> berkedip sesuai interval telemetri</p></li><li><p>LED panel solar seharusnya menyala jika panel menerima cahaya yang cukup</p></li></ul><hr><h3>🔹 Telemetri</h3><p>Data telemetri yang ideal harus menunjukkan:</p><p>✔ Battery voltage<br>✔ Solar panel voltages untuk setiap sisi (+X, +Y, +Z, -X, -Y, -Z)<br>✔ Sensor status<br>✔ No data corruption</p><p>Gunakan Ground Station software seperti FoxTelem untuk visualisasi real-time. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p><hr><h3>🔹 Konsistensi Power</h3><p>Pastikan:</p><p>✔ Sistem berjalan selama beberapa menit tanpa USB<br>✔ Solar panel meningkatkan tegangan pada jalur yang tepat<br>✔ Tidak ada arus berlebihan yang menyebabkan shutdown</p><hr><h2>9.6 Shutdown dan Reset</h2><p>Setelah pengujian:</p><ol><li><p>Jalankan:</p><pre><code>sudo shutdown now
</code></pre><p>di Pi Zero. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li><li><p>Tunggu 30 detik.</p></li><li><p><strong>Pasang kembali RBF pin</strong> dan perhatikan semua LED padam — ini menunjukkan sistem mati. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p></li></ol><hr><h2>9.7 Troubleshooting Selama FlatSat Testing</h2>
Masalah | Solusi
-- | --
Pi tidak menyala | Periksa koneksi baterai & polarity
LED power tidak menyala | Periksa regulator daya & jumper
Solar panel tidak memengaruhi tegangan | Periksa polaritas panel & proteksi diode
Telemetri tidak muncul | Periksa Ground Station software setup
Data sensor invalid | Cek kabel I2C / SPI dan alamat sensor

<hr><h2>9.8 Kriteria Lulus Pengujian FlatSat</h2><p>FlatSat dinyatakan berhasil jika:</p><p>✔ LED power &amp; telemetry bekerja stabil<br>✔ Sistem dapat berjalan dari baterai tanpa USB<br>✔ Solar panel menunjukkan output saat terpapar cahaya<br>✔ Ground Station menerima dan mendecode telemetry<br>✔ Tidak ada error fatal atau crash firmware</p><hr><h2>9.9 Siap Untuk Tahap Selanjutnya</h2><p>Setelah FlatSat Testing selesai:</p><p>➡ <em>FlatSat</em> siap untuk dirakit menjadi bentuk stack fisik (jika ada)<br>➡ Siap untuk demonstrasi ke client<br>➡ Siap dibuat documentation final report<br>➡ Siap dijadikan basis untuk testing lanjutan atau deployment educational kit</p><hr><p>Dokumentasi ini merangkum semua informasi yang relevan dari halaman FlatSat Testing asli di Wiki CubeSatSim, dilengkapi dengan konteks operasional untuk <em>FlatSat</em> kamu. (<a href="https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing" title="Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub">GitHub</a>)</p><hr><p>Kalau kamu mau, Mecha, aku bisa bantu buatkan <strong>template test report resmi</strong> lengkap dengan tabel hasil pengukuran, grafik, dan format PDF siap cetak — mau dibuat juga? 📊📄</p></body></html><!--EndFragment-->
</body>
</html>Berikut adalah versi **bahasa Indonesia lengkap dan terstruktur** untuk halaman **FlatSat Testing** dari proyek *CubeSatSim*, disesuaikan untuk dokumentasi *FlatSat* kamu.

---

# 9. FlatSat Testing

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

## 9.9 Siap Untuk Tahap Selanjutnya

Setelah FlatSat Testing selesai:

➡ *FlatSat* siap untuk dirakit menjadi bentuk stack fisik (jika ada)
➡ Siap untuk demonstrasi ke client
➡ Siap dibuat documentation final report
➡ Siap dijadikan basis untuk testing lanjutan atau deployment educational kit

[1]: https://github.com/alanbjohnston/CubeSatSim/wiki/Flat-Sat-Testing "Flat Sat Testing · alanbjohnston/CubeSatSim Wiki · GitHub"