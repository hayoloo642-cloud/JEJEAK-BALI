# Changelog

Semua perubahan penting pada proyek **Jejak Bali** didokumentasikan di file ini.
Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/) dan
[Semantic Versioning](https://semver.org/lang/id/).

## [1.0.0] - 2026-11-26

Rilis pertama: direktori wisata lokal Bali, panduan etika budaya, kalender hari
suci, dan panel admin.

### Added

- **96 destinasi** di 9 kabupaten/kota Bali beserta tarif, jam buka, koordinat,
  pengelola, dan panduan etika (`2de40ee`, `44a4da9`).
- **Foto cover berlisensi bebas** untuk seluruh destinasi + dokumentasi atribusi
  di `docs/foto-attribusi.md` (`2de40ee`).
- **Panel admin CRUD**: destinasi, etika budaya, kalender agama, dan moderasi
  ulasan dengan RBAC `admin`/`kontributor` (`d4dc324`, `65e740d`).
- **Kalender 11 hari suci** Bali beserta makna dan panduan wisatawan (`41db9cd`).
- **Halaman etika budaya** (index + detail) dengan kartu panduan adat (`37b32fe`).
- **Design system v5** "Prestige Destination": token warna, tipografi Sora +
  Manrope, dan komponen UI reusable (`fc8cfc5`, `663d204`).
- **API** destinasi, budaya, kalender, ulasan, bookmark, dan statistik kunjungan
  dengan pembatasan throttle (`0208cbb`, `8afdeb9`).
- **Skema database**: 22 migrasi dan 13 model Eloquent (`38cd838`, `6d84f69`).
- **Seeder lengkap** dan idempoten untuk seluruh data awal (`0208cbb`).

### Changed

- Rebranding aplikasi dari **SARI** menjadi **Jejak Bali** di seluruh tampilan
  dan konfigurasi (`ce7cead`).
- Konfigurasi `.env.example` dan default koneksi MySQL diperjelas (`c451b81`).
- Perbaikan model destinasi dan relasi data (`6f3a0a1`).

### Fixed

- Pencarian destinasi, tautan Google Maps, gambar yang dapat diklik, dan
  kelengkapan data hari raya (`8b4f1e0`).
- Perbaikan skema database dan sinkronisasi seeder (`390914b`).

### Removed

- Dump database dari repositori; pengujian dikembalikan ke MySQL dan skrip
  backup dipulihkan (`ab57fef`).

### Infrastructure

- Berhenti melacak `vendor/` (8.965 file, 71 MB) dan menambahkan
  `.gitattributes` untuk file biner (`fe243c8`).
- Mengarsipkan materi presentasi, bank pertanyaan, dan logbook ke `docs/`
  (`1e08d93`).
- Menambahkan `CONTRIBUTING.md`, template PR/Issue, `CODEOWNERS`, dan CI
  GitHub Actions.

## [0.1.0] - 2026-11-14

### Added

- Inisialisasi proyek Laravel, struktur awal aplikasi, dan push pertama ke
  GitHub (`ee692a7`).

[1.0.0]: https://github.com/hayoloo642-cloud/SARI-Project1/releases/tag/v1.0.0
[0.1.0]: https://github.com/hayoloo642-cloud/SARI-Project1/commits/main
