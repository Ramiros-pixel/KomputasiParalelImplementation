## Analisis Performa dan Bedah Arsitektur Eksekusi

Saat aplikasi dijalankan, sistem mampu menyentuh performa hingga rata-rata 98 FPS (Frames Per Second). Angka ini menjadi bukti konkret bahwa pembagian tugas di dalam kode berhasil mengeksploitasi hardware secara maksimal.

---

### 1. Letak Eksplisit Komputasi Paralel saat Runtime

Komputasi paralel pada aplikasi ini tidak hanya terjadi pada baris kode, tetapi aktif di dua level hardware sekaligus saat program berjalan:

#### A. Level Arsitektur Aplikasi (Asynchronous Multi-threading)
Program memecah beban kerja (workload) menjadi dua jalur eksekusi bebas yang berjalan di atas inti (core) prosesor yang berbeda:
* **Core Prosesor 1 (Main Thread):** Berfokus penuh menjaga stabilitas antarmuka pengguna. Tugasnya menggambar komponen tombol "Keluar Aplikasi", memperbarui visual teks metrik FPS, dan memastikan jendela OS tidak mengalami gejala Not Responding saat digeser atau diinteraksi.
* **Core Prosesor 2 (Worker Thread):** Di saat yang bersamaan (concurrently), core ini melakukan siklus polling data dari hardware webcam dan mengeksekusi manipulasi matriks gambar tanpa interupsi pada Main Thread.

#### B. Level Pemrosesan Data (Algoritma Canny Edge Detection)
Garis-garis putih yang membentuk siluet objek pada layar merupakan hasil kalkulasi matematis dari fungsi cv2.Canny(). 
* Data video mentah yang ditangkap sejatinya berupa susunan jutaan piksel atau matriks dua dimensi.
* Melalui komputasi paralel, algoritma OpenCV memotong-motong matriks besar tersebut menjadi klaster matriks kecil, lalu menghitung perubahan gradien warna (mencari tepi objek) pada ribuan piksel secara serentak memanfaatkan arsitektur instruksi SIMD (Single Instruction, Multiple Data) pada CPU/GPU.

Kesimpulan Analisis: Jika pemrosesan jutaan piksel ini dipaksa berjalan secara berurutan (sequential/single-thread), performa sistem akan jatuh drastis di bawah 15 FPS karena CPU harus mengantrekan proses pembacaan data, proses kalkulasi piksel, dan rendering GUI secara bergantian.

---

### 2. Batasan Proyek dan Transformasi ke Distributed Computing

Penting untuk dicatat bahwa status proyek saat ini belum mengimplementasikan Distributed Computing (Komputasi Terdistribusi). Seluruh rangkaian proses (Input Sensor, Pemrosesan Paralel, dan Rendering GUI) masih terjadi di dalam satu mesin fisik tunggal (Shared Memory Architecture).

Berikut adalah matriks komparasi fundamental untuk membedakannya:

| Parameter | Komputasi Paralel (Sistem Saat Ini) | Komputasi Terdistribusi (Distributed) |
| :--- | :--- | :--- |
| **Lokasi Hardware** | Terpusat di dalam 1 Komputer / 1 Chip SoC. | Terbagi di beberapa komputer fisik terpisah. |
| **Arsitektur Memori** | Shared Memory (Berbagi RAM yang sama). | Distributed Memory (Tiap node punya RAM sendiri). |
| **Media Komunikasi** | Bus Internal / Jalur sirkuit lokal (Inter-thread). | Jaringan Jarak Jauh (LAN / Protokol TCP/IP / Internet). |

#### Cetak Biru (Blueprint) Pengembangan ke Arah Komputasi Terdistribusi
Jika arsitektur proyek ini ingin ditingkatkan ke skala industri (misalnya: Smart City Traffic Monitoring), maka ekosistem satu file/satu komputer ini harus dipecah menjadi model Edge-to-Cloud: