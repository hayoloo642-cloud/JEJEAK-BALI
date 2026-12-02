# Panduan Kontribusi — Jejak Bali

Terima kasih sudah berkontribusi. Dokumen ini menjelaskan alur kerja Git,
standar commit, dan checklist sebelum membuat Pull Request.

## 1. Prasyarat

- PHP 8.3+ dan Composer 2
- MySQL 8 (XAMPP/Laragon/MariaDB)
- Node.js hanya diperlukan bila mengubah aset front-end

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

## 2. Alur Kerja (wajib)

`main` adalah branch rilis dan **dilindungi** — jangan push langsung.

```bash
# 1. Selalu mulai dari main terbaru
git switch main
git pull origin main

# 2. Buat branch baru
git switch -c feat/filter-wilayah

# 3. Kerjakan satu unit pekerjaan, commit berkala
git add .
git commit -m "feat(destinasi): tambah filter wilayah di halaman index"

# 4. Push dan buka Pull Request
git push -u origin feat/filter-wilayah
gh pr create --base main --fill
```

Aturan:
- **Satu branch = satu fitur/perbaikan.** Jangan campur beberapa fitur.
- **Minimal 1 reviewer** sebelum merge (gunakan template PR).
- Merge memakai **Squash and merge** agar history `main` tetap rapi.
- Hapus branch setelah merge.

### Penamaan branch

| Prefix | Kegunaan | Contoh |
| --- | --- | --- |
| `feat/` | Fitur baru | `feat/bookmark-destinasi` |
| `fix/` | Perbaikan bug | `fix/upload-foto-4mb` |
| `docs/` | Dokumentasi | `docs/panduan-deploy` |
| `refactor/` | Perapian kode tanpa ubah perilaku | `refactor/admin-controller` |
| `chore/` | Tooling, dependency, konfigurasi | `chore/git-hygiene` |

## 3. Standar Commit (Conventional Commits)

Format: `tipe(lingkup): deskripsi singkat`

```
feat(admin): tambah moderasi ulasan pending
fix(destinasi): perbaiki tautan Google Maps saat koordinat kosong
docs(readme): lengkapi langkah instalasi
test(ulasan): tambah kasus rating di luar 1-5
chore(ci): jalankan test otomatis di GitHub Actions
```

Tipe yang dipakai: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `perf`, `style`.

Hindari pesan tidak informatif seperti `update`, `backup`, `fix`, atau `wip`.

## 4. Checklist Sebelum PR

- [ ] `php artisan test` lulus (57 test / 1.353 assertion)
- [ ] Tidak meng-commit `.env`, `vendor/`, atau `node_modules/`
- [ ] Tidak ada `dd()` / `dump()` / `console.log` tertinggal
- [ ] UI dicek di lebar desktop (1440px) dan mobile (390px)
- [ ] Screenshot dilampirkan bila ada perubahan tampilan
- [ ] `CHANGELOG.md` diperbarui untuk perubahan yang terlihat pengguna

## 5. Struktur Folder Penting

```
app/Http/Controllers/       # controller publik & admin
app/Http/Middleware/        # EnsureRole (RBAC admin/kontributor)
resources/views/            # Blade: publik, auth, admin
public/assets/css/          # design system v5 (token di :root)
database/migrations/        # 22 migrasi
database/seeders/           # data 96 destinasi, 11 hari suci
tests/Feature/              # test perilaku (PHPUnit)
docs/                       # dokumentasi & materi presentasi
```

## 6. Pelaporan Bug

Buka Issue dengan template **Bug report** dan sertakan:
langkah reproduksi, hasil yang diharapkan, hasil aktual, serta screenshot/log.
