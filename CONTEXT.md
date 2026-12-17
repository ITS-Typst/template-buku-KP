# CONTEXT.md — template-buku-KP

> Baseline context untuk AI/agent yang bekerja di folder ini. README.md ditujukan untuk manusia (cara pakai singkat); file ini ditujukan untuk AI — peta struktur, aturan edit, dan checklist tugas yang sering diminta, supaya tidak perlu menebak-nebak ulang tiap sesi.

## 1. Apa ini

Template [Typst](https://typst.app) untuk **Laporan Kerja Praktik** (kode MK `EF234603`, 4 SKS) — Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember (ITS).

- Format mengacu ke berkas resmi `reference/Template-KP-Fixed.docx`.
- Kertas **A5 (148 × 210 mm)**, margin atas/bawah/kiri 2,5 cm, kanan 2 cm, huruf Times New Roman 12 pt.
- Tidak bilingual — satu bahasa (Indonesia) saja.

## 2. Aturan paling penting (baca ini dulu)

1. **`data.yaml` adalah satu-satunya sumber data identitas.** Nama mahasiswa, NRP, dosen pembimbing, instansi, periode, tahun — semua diambil dari sana. Jangan pernah hardcode data ini langsung di `content/*.typ`.
2. **Jangan ubah `main.typ` dan isi folder `template/`** kecuali memang diminta eksplisit menambah/mengurangi bab atau mengubah tata letak. Baris `// AUTO` di kepala file adalah penanda "mesin", bukan tempat menulis isi laporan.
3. File dengan `// WAJIB EDIT` di baris atas **harus** diisi penulis — jangan dibiarkan placeholder saat finalisasi.
4. Path gambar di dalam `content/chapters/*.typ` dihitung relatif dari folder `template/`, jadi selalu diawali `../assets/...` meski file-nya ada di `content/chapters/`.

## 3. Struktur direktori beranotasi

```
main.typ                    AUTO  — perakit dokumen, jangan diubah
data.yaml                   WAJIB EDIT — semua identitas (nama, NRP, pembimbing, instansi, periode)
daftar-pustaka.bib          sumber sitasi BibTeX
typst.toml                  metadata paket Typst

content/
  00-cover.typ              AUTO  — sampul luar, isi dari data.yaml
  01-halaman-judul.typ      AUTO  — halaman judul dalam (putih)
  02-daftar-isi.typ         AUTO  — daftar isi otomatis dari heading
  03-daftar-gambar.typ      AUTO  — otomatis dari setiap #gambar()
  04-daftar-tabel.typ       AUTO  — otomatis dari setiap #figure(kind: table)
  05-daftar-kode-sumber.typ AUTO  — otomatis dari setiap #kode-sumber()
  06-lembar-pengesahan.typ  AUTO  — nama & NIP dari data.yaml
  07-abstrak.typ            WAJIB EDIT — abstrak (150–250 kata) + kata kunci
  08-kata-pengantar.typ     WAJIB EDIT — ucapan terima kasih
  09-daftar-pustaka.typ     AUTO  — otomatis dari daftar-pustaka.bib
  10-biodata-penulis.typ    WAJIB EDIT — biodata penulis
  chapters/
    01-bab1.typ             WAJIB EDIT — BAB I PENDAHULUAN
    02-bab2.typ             WAJIB EDIT — BAB II PROFIL PERUSAHAAN
    03-bab3.typ             WAJIB EDIT — BAB III TINJAUAN PUSTAKA
    04-bab4.typ             WAJIB EDIT — BAB IV ANALISIS DAN PERANCANGAN SISTEM
    05-bab5.typ             WAJIB EDIT — BAB V IMPLEMENTASI SISTEM
    06-bab6.typ             WAJIB EDIT — BAB VI PENGUJIAN DAN EVALUASI
    07-bab7.typ             WAJIB EDIT — BAB VII KESIMPULAN DAN SARAN

template/                   AUTO — engine tata letak & fungsi bantu, jangan diubah
  template.typ, lib.typ, helpers.typ, gambar.typ, kode-sumber.typ, kode-semu.typ,
  timeline-table.typ, allow-table-break.typ, halaman-kosong.typ, headz.typ,
  entry-fields.typ, toc-entry-fn.typ

assets/
  brand/                    logo ITS (jangan diganti kecuali rebranding resmi)
  figures/                  taruh semua gambar penulis di sini

reference/
  Template-KP-Fixed.docx    acuan resmi format — cek ke sini kalau ragu soal layout
```

## 4. Skema `data.yaml`

Struktur **flat**, satu bahasa (tidak ada pemisahan id/en):

```yaml
tipe: "KERJA PRAKTIK"
kode-mk: "EF234603"
sks: 4
judul: "..."                     # HURUF BESAR, tanpa titik di akhir

mahasiswa:
  nama / nrp / tempat-lahir / tanggal-lahir / jenis-kelamin /
  telepon / email / angkatan / semester

pembimbing-departemen: { nama, nip }
pembimbing-lapangan:   { nama, nip }

instansi: { nama, alamat }       # tempat KP dilaksanakan
periode:  { mulai, selesai }

institusi: { departemen, fakultas, nama, kota }   # biasanya tidak perlu diubah

tahun: "..."
tanggal-laporan: "..."           # untuk Lembar Pengesahan & Kata Pengantar
```

Placeholder di file asli ditulis dengan kurung siku `[...]` — kalau diminta "isi identitas", ganti semua `[...]` dengan data asli, jangan hapus key-nya.

## 5. Konvensi penulisan konten (helper functions, auto-import di tiap bab)

| Fungsi | Kegunaan |
|---|---|
| `#gambar(...)` | Sisipkan gambar + caption + label otomatis, otomatis masuk Daftar Gambar |
| `#kode-sumber(...)` | Blok kode sumber dengan syntax highlight, otomatis masuk Daftar Kode Sumber |
| `#kode-semu(...)` | Blok pseudocode / algoritma |
| `#timeline-table(...)` | Tabel jadwal kegiatan (Gantt-style) |
| `#allow-table-break[...]` | Tabel panjang yang boleh terpotong antar halaman |
| `@kunci-sitasi` | Sitasi pustaka — kuncinya dari `daftar-pustaka.bib` |
| `#figure(caption:..., table(...))` | Tabel biasa, otomatis masuk Daftar Tabel |

Lihat contoh pemakaian nyata langsung di `content/chapters/*.typ` yang sudah ada sebelum menulis pola baru.

## 6. Urutan halaman & penomoran

Sampul → Halaman Judul → Daftar Isi → Daftar Gambar → Daftar Tabel → Daftar Kode Sumber → Lembar Pengesahan → Abstrak → Kata Pengantar → BAB I–VII → Daftar Pustaka → Biodata Penulis.

Nomor halaman: romawi kecil (i, ii, iii…) untuk bagian awal, Arab (1, 2, 3…) mulai BAB I. Setiap transisi bagian disisipi halaman "Halaman ini sengaja dikosongkan" via `#halaman-kosong()`, sesuai aturan berkas resmi A5.

## 7. Alur kerja standar

1. Edit `data.yaml` → ganti semua `[...]`.
2. Tulis isi `content/chapters/01-bab1.typ` s.d. `07-bab7.typ`.
3. Tulis `content/07-abstrak.typ`, `content/08-kata-pengantar.typ`, `content/10-biodata-penulis.typ`.
4. Taruh gambar di `assets/figures/`, referensi via `#gambar("../assets/figures/nama.png", ...)`.
5. Tambah entri BibTeX di `daftar-pustaka.bib`, sitasi dengan `@kunci`.
6. Compile:
   ```bash
   typst compile main.typ                              # → main.pdf
   typst compile main.typ NamaLengkap-NRP-KP.pdf        # nama output kustom
   typst watch main.typ                                 # auto-compile tiap save
   ```

## 8. Checklist tugas umum yang sering diminta ke AI

- **"Isi Bab N"** → edit `content/chapters/0N-babN.typ` saja. Jangan sentuh `main.typ`.
- **"Tambah bab baru"** → buat `content/chapters/08-bab8.typ`, lalu tambahkan `#include "content/chapters/08-bab8.typ"` di `main.typ` setelah bab terakhir. Nomor bab/gambar/tabel menyesuaikan otomatis.
- **"Ganti nama/NRP/dosen pembimbing/instansi"** → edit field terkait di `data.yaml`, jangan cari-cari string itu di `content/`.
- **"Compile ke PDF"** → jalankan `typst compile main.typ`, laporkan error compile Typst apa adanya (biasanya menunjuk baris & file persis).
- **"Tambah gambar/tabel/kode"** → pakai helper di tabel §5, taruh file gambar fisik di `assets/figures/`.
- **"Rapikan tata letak / margin / font"** → itu ranah `template/` (AUTO) — konfirmasi dulu ke user sebelum mengubah, karena berisiko menyimpang dari `reference/Template-KP-Fixed.docx`.

## 9. Batasan untuk AI

- Jangan ubah file bertanda `// AUTO` (termasuk seluruh isi `template/` dan `main.typ`) kecuali user eksplisit minta ubah layout/menambah bab.
- Jangan hardcode data yang semestinya berasal dari `data.yaml`.
- Jangan commit/push tanpa diminta — ini repo git sendiri (`git status` dulu sebelum operasi destructive).
- Jika ragu soal format resmi (margin, ukuran font, urutan halaman), cek `reference/Template-KP-Fixed.docx` dulu — itu acuan resmi, Typst di sini hanya implementasi mengikutinya.
