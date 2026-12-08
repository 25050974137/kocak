# LaporCak frontend

Frontend React + Vite untuk platform pelaporan infrastruktur Kota Surabaya.
Panduan setup Supabase, OAuth Google, dan skenario uji ada di [`../README.md`](../README.md) dan [`../PANDUAN-UJI.md`](../PANDUAN-UJI.md).

## Menjalankan lokal

```bash
npm ci
npm run dev
```

Salin `.env.example` menjadi `.env` dan isi URL serta anon key Supabase. File `.env` berisi konfigurasi lokal dan jangan di-commit. Jangan pernah memakai service-role key di frontend.

## Pemeriksaan

```bash
npm run lint
npm run build
```
