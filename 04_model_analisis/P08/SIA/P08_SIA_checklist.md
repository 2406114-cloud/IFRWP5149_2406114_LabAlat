# Checklist Penilaian Mandiri — Class Diagram SIA (P08)

Written for: mahasiswa yang memeriksa ulang class diagram SIA sebelum dikumpulkan.

| Metadata | Keterangan |
| :--- | :--- |
| Nama / NIM | Muhammad Iqbal Syarief / 2406114 |
| Berkas | `P08_2406114_SIA_class_v01.drawio` |
| Versi | v01 |

Status: `[x]` terpenuhi, `[ ]` belum, `[~]` terpenuhi sebagian atau perlu konfirmasi.

## A. Class dan atribut

- [x] Class `Mahasiswa` tersedia.
- [x] Class `Nilai Mata Kuliah` tersedia.
- [x] Atribut `Mahasiswa`: `- nim: String`, `- nama: String`.
- [~] Atribut `nama` hanya bersumber dari draft class P07; perlu konfirmasi asisten.
- [x] Atribut `Nilai Mata Kuliah`: `- nilai: int`, `- statusPublikasi: StatusPublikasi`.
- [x] Seluruh atribut bervisibilitas private (`-`).

## B. Method

- [x] `Mahasiswa`: `+ tambah(): void`, `+ ubah(): void`, `+ hapus(): void`.
- [x] `Nilai Mata Kuliah`: `+ inputNilai(nilai: int): void`, `+ publikasikan(): void`.
- [x] `inputNilai` memakai parameter `int`.
- [x] Seluruh method bervisibilitas public (`+`).
- [x] Nama method sama dengan label pesan sequence P07 (`inputNilai()`, `publikasikan()`).

## C. Enumeration

- [x] `<<enumeration>> StatusPublikasi` tersedia.
- [x] Enumeration memiliki tepat dua nilai: Belum Terpublikasi, Terpublikasi.

## D. Relasi dan multiplicity

- [x] Relasi antara Nilai Mata Kuliah dan Mahasiswa berjenis association biasa.
- [x] Tidak ada aggregation, composition, atau generalization.
- [x] Label relasi: "nilai milik mahasiswa".
- [x] Multiplicity ujung Mahasiswa: `1`.
- [x] Multiplicity ujung Nilai Mata Kuliah: `0..*`.
- [x] Alasan multiplicity tertulis (logbook S8, keputusan K5).

## E. Package dan responsibility

- [x] Kedua class berada dalam package `Akademik`.
- [x] Responsibility `Mahasiswa` tertulis (satu baris).
- [x] Responsibility `Nilai Mata Kuliah` tertulis (satu baris).

## F. Keputusan desain

- [x] KHS tidak digambar sebagai class; dicatat sebagai catatan desain.
- [x] Kalender Akademik dicatat sebagai keputusan terbuka dan tidak dibuat sebagai class.

## G. Berkas dan validasi

- [x] Nama berkas `.drawio` sesuai pola `P08_2406114_SIA_class_v01.drawio`.
- [x] Berkas `.drawio` adalah XML valid (diparse tanpa error).
- [ ] Diagram dibuka dan diedit di diagrams.net (belum diverifikasi).
- [ ] PNG `P08_2406114_SIA_class_v01.png` diekspor dari diagram Draw.io final (**belum dibuat**).
- [ ] Visual diagram dicek: teks tidak bertumpuk, garis association dan multiplicity terlihat (belum dirender).
- [x] Logbook LAB (Bagian 1–9) tidak diubah; bagian SIA ditambahkan.
- [x] Berkas P01–P07 tidak diubah.

## H. Sebelum dikumpulkan

1. Buka `P08_2406114_SIA_class_v01.drawio` di diagrams.net.
2. Periksa visual: teks tidak bertumpuk dan multiplicity `1` serta `0..*` terbaca.
3. Ekspor PNG dari diagrams.net dengan nama `P08_2406114_SIA_class_v01.png` ke folder `04_model_analisis/P08/SIA/`.
4. Centang butir yang belum terpenuhi di atas, lalu perbarui logbook S12.
