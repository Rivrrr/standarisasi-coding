# Standarisasi Coding — Pengujian dan Integrasi Kode

## Deskripsi
Project latihan pengujian unit, pipeline CI, dan analisis kasus tim.

## Struktur
- `src/User.js` — source code
- `tests/User.test.js` — unit test (AAA structure)
- `.github/workflows/ci.yml` — pipeline CI
- `ANALISIS.md` — analisis kasus tim

## Cara Menjalankan
```bash
npm install
npm test
npm run test:coverage
npm run lint
npm run format:check