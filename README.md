# Mr Great · Model 3D Robot UCIC

**Draft 6 · Universitas Catur Insan Cendekia, Cirebon**

Mr Great adalah robot maskot UCIC dengan kepala dan lengan yang digerakkan servo, layar OLED di dada, serta mikrofon dan speaker di kepala. Repositori ini memuat model Blender, komponen cetak, dan petunjuk perakitan. Kode kendali tersedia di [Mr Great Robot v1.1](https://github.com/hairift/MrGreat-Robot-v1.1-main).

<p align="center">
  <img src="STL%20Draft%206/MRGreat-Depan.png" width="40%" alt="Mr Great tampak depan">
  <img src="STL%20Draft%206/MRGreat-Perspektif.png" width="40%" alt="Mr Great dari sudut tiga perempat">
</p>

> **Hak milik Muhammad Arif Triyana.** Cetak, modifikasi, produksi, dan distribusi memerlukan izin tertulis sesuai [LICENSE](LICENSE). Lihat [NOTICE](NOTICE) untuk atribusi.

## Pilih berkas

| Kebutuhan | Berkas |
| --- | --- |
| Memeriksa rakitan dan posisi komponen | [Model Blender Draft 6](Draft%206%20%28Perbaikan%20Dada%29%20Robot%20UCIC.blend) |
| Mengambil seluruh paket cetak | [STL Draft 6.zip](STL%20Draft%206.zip) |
| Memilih satu komponen | [Folder STL dan gambar](STL%20Draft%206/) |
| Memeriksa ukuran, pemasangan, dan pengecatan | [Panduan teknis](STL%20Draft%206/panduan.txt) |

Buka model dengan Blender 5.3, versi yang digunakan untuk pemeriksaan. Pilih **01 | Mr Great - Utuh** untuk melihat rakitan atau **02 | Mr Great - Bongkar** untuk melihat bagian terpisah. Gunakan Material Preview untuk meninjau warna. Layar dan sekrup dalam render menggambarkan posisi pemasangan.

## Daftar cetak

Gunakan **milimeter, skala 100%**. Cetak satu kali tiap berkas produksi. Ada **12 berkas produksi, 2 sampel uji dan 1 penutup opsional**. Nomor 09 sudah menyatu dengan 06. Kanan dan kiri mengikuti sudut pandang robot.

| Nomor | Komponen | Keterangan |
| --- | --- | --- |
| 01, 02 | Kepala dan tutup belakang | Penahan speaker menyatu dengan kepala. Ceruk mikrofon ada di telinga kanan. |
| 03 | Dudukan horn berbentuk + | Periksa kesesuaian dengan servo dan sampel 14. |
| 04 | [Dada OLED](STL%20Draft%206/04_Dada_OLED.stl) | Jendela tembus, empat titik pemasangan layar, dan empat dudukan baut badan. |
| 05 | Tas belakang | Huruf UCIC menyatu dengan tas. |
| 06 | Rangka dan pelat | Dipasang di antara dada dan tas. |
| 07, 08 | Lengan kanan dan kiri | Tangan dan dudukan baut terintegrasi. |
| 10, 11 | Selendang dan kaki | Bentuk polos dengan panel ujung sepatu sebagai acuan cat. |
| 12, 13 | Bahu servo kiri dan kanan | Pasang bersama lengan yang sesuai. |
| 14 | [Uji soket leher](STL%20Draft%206/14_UJI_soket_leher.stl) | Untuk memeriksa dudukan 03 sebelum mencetak kepala. |
| 15 | [Uji mikrofon](STL%20Draft%206/15_UJI_INMP441.stl) | Untuk memeriksa PCB dan jalur kabel. |
| 16 | [Tutup baut bahu](STL%20Draft%206/16_Tutup_baut_bahu_opsional.stl) | Opsional, empat buah untuk dua bahu. |

## Ukuran acuan

| Perangkat | Ukuran dan pemasangan |
| --- | --- |
| Servo ES08MA | Horn + acuan 31,6 mm, lebar lengan 5,3 mm, tebal 1,95 mm. Gunakan sekrup poros bawaan. |
| Mikrofon INMP441 | PCB bulat Ø14 mm, ceruk Ø14,6 mm, bukaan Ø11,6 mm. Port suara menghadap keluar. |
| OLED I²C 0,96 inci | Jendela 23 × 13 mm. Jarak pusat lubang 23,7 × 23,7 mm, diameter lubang 2,08 mm. Acuan sekrup M1,6. |
| Sambungan badan | Empat baut M2 × 30 mm, kepala maksimal Ø4 mm, mur M2 di belakang. |

Ukur komponen yang tersedia sebelum mencetak. PCB dan horn dari produsen berbeda bisa memiliki dimensi berbeda. Servo, horn, elektronik, kabel, baut, dan mur disediakan terpisah.

## Urutan perakitan

1. **Uji sambungan lebih dulu.** Cetak 03, 14, dan 15. Periksa ukuran 03 sebesar 35,6 × 34 × 8,56 mm. Posisikan servo di tengah dan coba horn dengan ceruk + menghadap bawah. Uji PCB mikrofon tanpa menekan kabel.
2. **Siapkan cetakan.** Periksa orientasi, penyangga yang perlu dilepas, dan jalur lubang pada pratinjau lapisan slicer. Tiap STL dipusatkan secara terpisah. Lihat scene utuh untuk posisi relatifnya.
3. **Pasang layar dan rangka.** Masukkan OLED dari dalam dada. Sejajarkan 04, 06, dan 05. Masukkan baut dari depan lalu kencangkan bertahap secara menyilang.
4. **Pasang bahu dan lengan.** Ikuti [urutan pemasangan bahu](#bahu-dengan-baut-terbenam).
5. **Uji leher.** Coba sampel 14 dengan badan terpasang. Pastikan ujung sekrup tidak menonjol. Pasang kepala, mikrofon, dan speaker. Sisakan kelonggaran kabel saat menoleh. Ulangi uji dari sudut kecil dan hentikan bila terasa gesekan.

## Bahu dengan baut terbenam

Gunakan pasangan **07 + 13 untuk kanan** dan **08 + 12 untuk kiri**. Ganti kedua bagian pada setiap sisi bersama-sama. Tiang lama dan dudukan baru berbeda bentuk. Baut ini mengikat lengan ke pelat bahu. Tetap gunakan sekrup bawaan servo untuk poros horn.

| Detail | Ukuran acuan |
| --- | --- |
| Baut per bahu | 2 buah M2 × 20 mm, panjang diukur dari bawah kepala, kepala silinder Ø4 mm dan tinggi maksimal 2 mm |
| Mur per bahu | 2 mur segi enam M2, lebar sisi sejajar 4 mm, tebal 1,6 mm |
| Jalur baut | Ø2,42 mm, jarak antarsumbu 25 mm, ceruk kepala Ø4,70 mm |
| Dudukan | Tiang Ø7,96 mm, tebal nominal di bawah kepala baut 4,37 mm |
| Penutup 16 | Ø4,35 × 1,65 mm, cetak empat buah jika diperlukan |

![Penampang bahu](STL%20Draft%206/MRGreat-Penampang-Bahu.png)

1. Cetak satu pasangan dahulu. Periksa ukuran baut dan mur aktual. Untuk bahu padat, gunakan pengaturan lokal **100% infill** pada bagian bahu di 07 dan 08 serta tiang baut 12 dan 13. Periksa jalur dinding pada pratinjau slicer dan bersihkan penyangga dari ceruk. Hindari menambah beban seluruh lengan tanpa perlu.
2. Masukkan mur ke ceruk dari sisi yang menghadap badan sebelum memasang pelat pada horn. Tahan mur agar tidak jatuh. Kunci horn di posisi netral dan pastikan kepala sekrup poros tidak mengganjal bahu.
3. Geser bahu lurus ke kedua tiang sampai bidang penopang bertemu. Pasang dua baut dari luar, mulai dengan tangan, lalu kencangkan bergantian. Jika ada celah atau baut seret, lepaskan dan periksa kesesuaian. Jangan menarik kedua bagian secara paksa dengan baut.
4. Uji satu lengan dari sudut kecil. Hentikan jika servo tertahan, panas, berdengung terus, atau lengan turun sendiri. Volume model lengan bertambah sekitar 24 cm³ per sisi. Berat hasil cetak bergantung pada bahan dan pengaturan isian.
5. Setelah uji, pasang tutup putih 16 dengan pita perekat tipis yang bisa dilepas pada kepala baut. Tutup ini tidak mengunci sendiri. Biarkan terbuka jika perekat tidak menahan tutup dengan baik. Untuk servis, angkat tutup sebelum memasukkan obeng.

| Baut terbenam | Dengan tutup opsional |
| --- | --- |
| ![Baut](STL%20Draft%206/MRGreat-Bahu-Baut.png) | ![Tutup](STL%20Draft%206/MRGreat-Bahu.png) |

**Pemeriksaan digital.** Keempat sumbu diperiksa pada empat radius dengan 360 arah per radius. Bidang kontak bertemu pada posisi rakitan. Simulasi pemasangan memakai 10 posisi per sisi pada pergeseran 0 sampai 13 mm. Uji ini belum mengukur kekuatan cetak, beban servo, atau ketahanan sambungan fisik.

## Pemeriksaan dada dan gerak

Dinding dada pada 04 terhubung ke empat dudukan baut. Lingkaran hijau pada penampang menunjukkan sambungan yang diperbaiki. Lubang di tengah tetap terbuka untuk baut.

![Perbandingan penampang dudukan baut atas](STL%20Draft%206/MRGreat-Penampang.png)

Geometri STL dada sudah diperiksa secara digital dan diimpor ulang ke Blender. **Kecocokan fisik revisi ini masih perlu diuji.** [Data jarak gerak](STL%20Draft%206/gerak.csv) berasal dari revisi leher sebelumnya. Rentang −90° hingga +90° adalah rentang simulasi, bukan batas perintah servo. Angka 6 berarti jarak minimal 6 mm. Simulasi tidak mencakup tarikan kabel, kelenturan, toleransi cetak, atau ujung baut.

## Acuan warna

STL menyimpan bentuk. Gunakan Blender dan gambar berikut sebagai acuan pengecatan. Rambut kuning menutupi seluruh belakang kepala. Bidang antara wajah dan telinga tetap putih. Telinga dan antena berwarna biru.

| [Wajah](STL%20Draft%206/MRGreat-Wajah.png) | [Belakang kepala](STL%20Draft%206/MRGreat-Belakang-Lurus.png) | [Telinga kanan](STL%20Draft%206/MRGreat-Mic.png) |
| --- | --- | --- |
| ![Wajah](STL%20Draft%206/MRGreat-Wajah.png) | ![Rambut kuning](STL%20Draft%206/MRGreat-Belakang-Lurus.png) | ![Mikrofon](STL%20Draft%206/MRGreat-Mic.png) |

Lihat juga [dada](STL%20Draft%206/MRGreat-Dada.png), [tas UCIC](STL%20Draft%206/finalTas.png), [sarung](STL%20Draft%206/MRGreat-Sarung.png), dan [sepatu](STL%20Draft%206/MRGreat-Sepatu.png). Lindungi jalur baut, soket servo, port mikrofon, dan kisi speaker saat mengecat.

## Lisensi dan kontak

Hak Cipta © 2026 [Muhammad Arif Triyana](https://github.com/hairift) · Universitas Catur Insan Cendekia, Cirebon, Indonesia.

Untuk izin penggunaan, produksi, atau kerja sama, hubungi pemegang hak melalui profil GitHub di atas. Ketentuan lengkap tersedia di [LICENSE](LICENSE) dan [NOTICE](NOTICE).
