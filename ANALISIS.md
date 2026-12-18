# Analisis Kasus: Tim dengan 15 Developer

## 1. Identifikasi Masalah

Berdasarkan skenario:
- 15 developer, semua commit langsung ke `main`
- Tidak ada CI/CD
- Test coverage 25%
- Bug production setiap minggu

### Masalah Utama:

| # | Masalah | Dampak |
|---|---|---|
| 1 | Tidak ada branch strategy | Konflik merge, `main` sering rusak |
| 2 | Semua commit langsung ke `main` | Tidak ada review, perubahan tidak teruji |
| 3 | Tidak ada CI/CD | Bug lolos ke production |
| 4 | Test coverage hanya 25% | Sebagian besar kode tidak teruji |
| 5 | Bug production setiap minggu | Kepercayaan menurun, biaya perbaikan tinggi |
| 6 | Tidak ada standar commit/branch | Riwayat sulit dilacak |

## 2. Analisis Akar Masalah

- **Tidak ada branch strategy** → developer saling menimpa perubahan di `main`, konflik sering terjadi, dan `main` tidak stabil.
- **Commit langsung ke `main`** → tidak ada gate review/CI, perubahan berisiko langsung masuk.
- **Tidak ada CI/CD** → error sintaks, lint, dan test gagal tidak terdeteksi sebelum merge.
- **Coverage 25%** → 75% kode tidak terlindungi test; regresi mudah lolos.
- **Bug mingguan** → gejala dari tidak adanya otomasi dan budaya pengujian.

## 3. Roadmap Perbaikan

### Fase 1 — Minggu 1–2: Fondasi (Quick Wins)
1. Terapkan **branch strategy** (GitHub Flow / trunk-based dengan short-lived branch):
   - `main` dilindungi (protected branch)
   - Fitur di `feature/<tiket>-<deskripsi>`
   - Bug di `fix/<deskripsi>`
2. Terapkan **Conventional Commits** + commitlint.
3. Buat `CONTRIBUTING.md` berisi standar branch, commit, PR, review.
4. Wajibkan **Pull Request** + minimal 1 reviewer approval sebelum merge ke `main`.

### Fase 2 — Minggu 3–4: Otomasi CI
1. Pasang **GitHub Actions** untuk `lint`, `test`, `coverage`.
2. Enforce **coverage threshold** (minimal 70–80%) di CI.
3. Wajibkan CI hijau sebelum PR bisa di-merge (branch protection).
4. Tambahkan **Prettier** untuk konsistensi format.

### Fase 3 — Minggu 5–8: Peningkatan Kualitas
1. Tingkatkan coverage bertahap: 25% → 50% → 70% → 80%.
2. Terapkan **TDD** untuk fitur baru.
3. Tambahkan **integration test** untuk alur kritis.
4. Code review checklist + label (`blocking:`, `nit:`, `question:`).

### Fase 4 — Minggu 9–12: Keberlanjutan
1. Monitoring & alerting untuk production.
2. Retrospective berkala tentang kualitas.
3. Audit kepatuhan standar.
4. Onboarding dokumen untuk developer baru.

## 4. Indikator Keberhasilan (KPI)

| Metrik | Sebelum | Target 3 bulan |
|---|---|---|
| Bug production/minggu | 5–10 | < 2 |
| Test coverage | 25% | ≥ 80% |
| Waktu review PR | — | < 24 jam |
| `main` gagal build | Sering | 0 |
| Konflik merge | Tinggi | Rendah |

## 5. Kesimpulan

Masalah utama bukan sekadar "tidak ada CI", melainkan **tidak adanya standar kolaborasi dan otomasi** yang saling menguatkan. Perbaikan harus dilakukan bertahap: mulai dari branch strategy + PR review (manusia), lalu CI/CD (otomasi), lalu peningkatan coverage dan budaya pengujian (keberlanjutan).