# BHT-Nexus Software Requirements Specification

Repository ini menyimpan dokumen kebutuhan resmi BHT-Nexus, yaitu sistem yang disiapkan untuk membantu CoE BHT mengelola anggota, aktivitas, publikasi, dokumen, KPI, pelaporan, serta proses otomatisasi scraper dan RAG.

## Mulai membaca

- [SRS BHT-Nexus v1.2.1](bht-nexus-srs.md) — sumber utama yang digunakan dalam proses review.
- [PDF SRS BHT-Nexus v1.2.1](output/pdf/bht-nexus-srs-v1.2.1.pdf) — versi siap baca dan siap dibagikan.
- [Panduan kontribusi](CONTRIBUTING.md) — cara mengusulkan perubahan tanpa menimpa pekerjaan tim.

Versi 1.2.1 adalah spesifikasi pada Juli 2026. Aplikasi telah berubah sejak saat itu dan dokumen ini tidak diperbarui mengikuti kodenya; misalnya pencarian vektor tidak lagi menjadi bagian dari sistem. Kondisi aplikasi saat ini ada di repositori kode dan dokumentasinya.

## Isi SRS

SRS menjelaskan:

- tujuan, ruang lingkup, dan batas BHT-Nexus;
- pihak yang menggunakan sistem serta kebutuhan organisasinya;
- fungsi pengelolaan data, scraper, dokumen, RAG, KPI, audit, dan pelaporan;
- kebutuhan keamanan, keandalan, ketersediaan, deployment, dan operasi;
- kriteria penerimaan untuk setiap kebutuhan; dan
- matriks verifikasi yang menghubungkan kebutuhan dengan bukti pengujian.

## Prinsip utama

```text
Data masuk
    ↓
Diproses sebagai kandidat
    ↓
Diperiksa pengguna berwenang
    ↓
Baru menjadi data resmi
```

Hasil scraper, impor, ekstraksi dokumen, maupun proses otomatis lainnya tidak boleh langsung mengubah data resmi tanpa pemeriksaan manusia.

## Repository terkait

- [bht-nexus-server](https://github.com/TelU-CoE-BHT-Command-Center-Internship/bht-nexus-server): backend
- [bht-nexus-web](https://github.com/TelU-CoE-BHT-Command-Center-Internship/bht-nexus-web): antarmuka web
- [bht-nexus-worker](https://github.com/TelU-CoE-BHT-Command-Center-Internship/bht-nexus-worker): worker RAG dan scraper
- [bht-nexus-deployment](https://github.com/TelU-CoE-BHT-Command-Center-Internship/bht-nexus-deployment): deployment lokal dengan Podman
- [bht-nexus-docs](https://github.com/TelU-CoE-BHT-Command-Center-Internship/bht-nexus-docs): dokumentasi

## Memberikan masukan

Masukan dapat diberikan melalui issue atau komentar pada pull request yang sedang aktif. Jelaskan bagian yang dibahas, alasan perubahan, dan hasil yang diharapkan agar keputusan dapat ditelusuri oleh seluruh tim.
