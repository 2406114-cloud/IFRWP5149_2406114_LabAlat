# Logbook Perbaikan Sequence Diagram — Pertemuan 7

| Metadata | Keterangan |
| :--- | :--- |
| **Mata Kuliah** | Praktikum Analisis dan Desain Berorientasi Objek |
| **Pertemuan** | 7 — Sequence Diagram |
| **Nama / NIM** | Muhammad Iqbal Syarief / 2406114 |
| **Tanggal** | 28 November 2026 |
| **Versi** | v01 |

Dokumen ini memuat catatan perbaikan dan hasil pemeriksaan mandiri (checklist) untuk tiga sequence diagram studi kasus LAB dan satu sequence diagram tugas akademik (SIA), sesuai dengan instruksi Jobsheet Pertemuan 7.

---

## 1. Perbaikan Sequence Diagram LAB-UC03 (Ajukan Peminjaman)

Diagram ini digambar berdasarkan Tabel 5.1 dan disesuaikan dengan standar notasi OMG UML 2.5.1.

| No | Bagian / Elemen | Kondisi Sebelum Perbaikan | Perbaikan yang Dilakukan (Sesudah) | Alasan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Fragmen Include | Langkah ke-2 hanya digambar sebagai pesan biasa ke `:Peralatan`. | Mengubah pesan menjadi fragmen `ref` dengan label **Periksa Ketersediaan (LAB-UC04)**. | Sesuai kaidah pemetaan relasi `include` di Jobsheet. |
| 2 | Fragmen Alternative | Cabang peralatan tidak tersedia langsung ditarik panah lurus. | Membungkus dengan kotak `alt` operand `[peralatan tidak tersedia]` dan `[peralatan tersedia]` (kosong). | Menunjukkan alur alternatif yang saling meniadakan. |
| 3 | Fragmen Extend | Langkah cetak bukti tidak ada blok pembungkusnya. | Menambahkan fragmen `opt` dengan *guard* `[mahasiswa memilih cetak]` dan *extension point* Bukti pengajuan tersedia. | Memetakan relasi `extend` ke LAB-UC05. |
| 4 | Activation Bar | Garis hidup lifeline hanya lurus tanpa kotak aktivasi. | Menambahkan *activation bar* (kotak tipis) pada `:Sistem Hasil Studi`, `:Peminjaman`, dan `:Peralatan`. | Menunjukkan objek sedang aktif mengerjakan panggilan. |
| 5 | Method | Label pesan ke `:Peminjaman` ditulis `simpan()`. | Mengubah label menjadi `ajukan()`. | Menyesuaikan dengan kompartemen *method* pada class `:Peminjaman` (Indikator 6.3). |

---

## 2. Perbaikan Sequence Diagram LAB-UC11 (Catat Pengembalian Peralatan)

| No | Bagian / Elemen | Kondisi Sebelum Perbaikan | Perbaikan yang Dilakukan (Sesudah) | Alasan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Fragmen Include | Pengecekan kondisi alat digambar manual satu per satu. | Menggunakan fragmen `ref` **Periksa Kondisi Peralatan (LAB-UC12)**. | Langkah include wajib merujuk ke sequence use case yang disertakan. |
| 2 | Fragmen Alternative | Belum ada penanganan untuk status peminjaman yang salah. | Menambahkan `alt` dengan *guard* `[status bukan Dipinjam]` yang mengarah ke pesan penolakan. | Memenuhi alur Skenario Alternative (Tabel 5.12). |
| 3 | Pesan Balasan | Panah pengembalian tidak ada garis putus-putus (*return message*). | Menambahkan panah putus-putus berpanah terbuka dari `:Pengembalian` ke `:Sistem Peminjaman`. | Menandakan hasil kembalian dari method `catatPengembalian()`. |
| 4 | Kondisi Rusak | Kondisi rusak berat/ringan tidak memicu perubahan status alat. | Menambahkan pesan `menandai kondisi pada data peralatan` di dalam blok `alt` kondisi rusak. | Sesuai instruksi wajib pada Jobsheet Langkah 6. |

---

## 3. Perbaikan Tugas Mandiri: LAB-UC06 (Proses Keputusan Peminjaman)

*Catatan: Diagram ini digambar mandiri tanpa melihat berkas pembanding, lalu diperbaiki setelah membandingkannya.*

| No | Bagian / Elemen | Kondisi Sebelum Perbaikan | Perbaikan yang Dilakukan (Sesudah) | Alasan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Lifeline | Hanya ada `Petugas` dan `:Sistem Peminjaman`. | Menambahkan lifeline objek domain `:Peminjaman` di sebelah kanan. | Objek domain diperlukan untuk memanggil method `prosesKeputusan()`. |
| 2 | Fragmen Alt | Hanya ada satu `alt` untuk setuju/tolak. | Memisahkan menjadi dua `alt`:<br>1. `alt` untuk pengecekan status (pengajuan tidak ditemukan).<br>2. `alt` untuk keputusan `[petugas menyetujui]` vs `[petugas menolak]`. | Sesuai instruksi Langkah 7 yang mewajibkan dua fragmen `alt` terpisah. |
| 3 | Method | Label pesan keputusan hanya ditulis "mengubah status". | Menambahkan method eksplisit `prosesKeputusan(setuju)` dan `prosesKeputusan(tolak)`. | Menyesuaikan dengan kompartemen method class `:Peminjaman` (Indikator 6.3). |

---

## 4. Hasil Pemeriksaan Sequence Diagram SIA (SIA-UC08 & SIA-UC09)

Diagram ini menggabungkan alur input nilai hingga lihat KHS sesuai dengan Tabel 5.15, 5.16, dan Activity Diagram SIA.

| No | Butir Checklist (Bagian C.4) | Status | Keterangan / Bukti |
| :--- | :--- | :--- | :--- |
| 1 | Satu diagram untuk satu use case (atau gabungan alur linear). | ✅ Terpenuhi | Judul diagram mencakup SIA-UC08 dan SIA-UC09. |
| 2 | Urutan pesan atas ke bawah sesuai nomor langkah skenario. | ✅ Terpenuhi | Alur berjalan dari Dosen input → Admin sahkan → Mahasiswa lihat KHS. |
| 3 | Nama lifeline objek sesuai dengan kandidat class (pakai titik dua). | ✅ Terpenuhi | Menggunakan `:Sistem Hasil Studi` dan `:Nilai Mata Kuliah`. |
| 4 | Aktor persis sama dengan tabel skenario. | ✅ Terpenuhi | `Dosen`, `Admin Akademik`, dan `Mahasiswa`. |
| 5 | **Method ada di class tujuan (Indikator 6.3).** | ✅ Terpenuhi | Memakai `inputNilai()` dan `publikasikan()` pada `:Nilai Mata Kuliah`. |
| 6 | **Larangan: KHS tidak digambar sebagai lifeline.** | ✅ Terpenuhi | KHS hanya digambar sebagai pesan balik (panah putus-putus) ke Mahasiswa. |
| 7 | Fragmen `alt` untuk nilai di luar rentang. | ✅ Terpenuhi | Diletakkan pada fase input nilai (setelah pesan `memeriksa rentang nilai()`). |
| 8 | Fragmen `alt` untuk semester belum dipublikasikan. | ✅ Terpenuhi | Diletakkan pada fase Lihat KHS (setelah pesan `memilih semester`). |
| 9 | Pesan balasan (*return message*) putus-putus pada titik pengembalian. | ✅ Terpenuhi | Terdapat 4 *return message* dari `:Nilai Mata Kuliah` ke `:Sistem Hasil Studi`. |

---

## 5. Kesimpulan

Seluruh sequence diagram untuk Pertemuan 7 (3 diagram LAB dan 1 diagram SIA) telah selesai digambar, diperiksa menggunakan checklist Bagian C.4, dan diperbaiki sesuai dengan kaidah OMG UML 2.5.1. Tidak ada pelanggaran Indikator 6.1, 6.2, dan 6.3 yang tersisa.