# Keputusan Desain — Class Diagram SIA (P08)

Written for: asisten praktikum dan mahasiswa yang meninjau class diagram SIA P08.

| Metadata | Keterangan |
| :--- | :--- |
| Mata kuliah | Praktikum Analisis dan Desain Berorientasi Objek |
| Pertemuan | 8 — Class Diagram Desain |
| Nama / NIM | Muhammad Iqbal Syarief / 2406114 |
| Berkas | `P08_2406114_SIA_class_v01.drawio` |
| Versi | v01 |

## 1. Ringkasan

Diagram SIA memuat dua class dalam package `Akademik`: **Mahasiswa** dan
**Nilai Mata Kuliah**, serta enumeration `StatusPublikasi`.

## 2. Keputusan

| No | Keputusan | Pilihan | Alasan | Status |
| :--- | :--- | :--- | :--- | :--- |
| K1 | Jumlah class | Dua class (Mahasiswa, Nilai Mata Kuliah) | Jobsheet P08 Bagian C.3 mewajibkan dua class | Final |
| K2 | KHS | Bukan class; dicatat sebagai catatan desain | KHS adalah dokumen keluaran hasil baca Mahasiswa dan Nilai Mata Kuliah (SIA-UC09) | Final |
| K3 | Kalender Akademik | Keputusan terbuka; tidak dibuat sebagai class | SIA-R07 dan UC07 tidak menentukan atribut atau method; sesuai jobsheet P07 dan P08 | **Terbuka** |
| K4 | Relasi Nilai Mata Kuliah – Mahasiswa | Association biasa, label "nilai milik mahasiswa" | Nilai tetap bermakna tanpa penyusunan bagian; tidak ada keseluruhan–bagian | Final |
| K5 | Multiplicity | Mahasiswa `1`; Nilai Mata Kuliah `0..*` | Setiap nilai milik tepat satu mahasiswa; mahasiswa dapat memiliki nol atau banyak nilai | Final |
| K6 | Atribut `nim` dan `nama` pada Mahasiswa | `nim: String` dan `nama: String` | `nim` tersurat pada UC11 langkah 4. `nama` hanya tercantum di draft class P07 | `nama` **perlu konfirmasi asisten** |
| K7 | Atribut `nilai` | `int` | Jobsheet Tabel 8.3; validasi rentang pada UC08 | Final |
| K8 | Enumeration `StatusPublikasi` | Dua nilai: Belum Terpublikasi, Terpublikasi | Jobsheet Tabel 8.3 | Final |
| K9 | Draft P07 yang tidak dibawa | `lihatKHS()`, `semester`, `status: String`, `memeriksaRentangNilai()`, `Integer` | Jobsheet P08 menetapkan atribut dan method secara spesifik | Final |
| K10 | Mata kuliah | Tidak dibuat sebagai class | Jobsheet hanya memuat dua class SIA | Final |

## 3. Pertanyaan terbuka untuk asisten

1. Apakah atribut `nama` pada Mahasiswa diterima, karena skenario P05 tidak menyebutnya?
2. Apakah Kalender Akademik perlu class pada tugas berikutnya, atau cukup keputusan terbuka?
3. Apakah `nilai: int` sudah tepat tanpa batas rentang angka, karena jobsheet dan skenario tidak menetapkan rentang?
