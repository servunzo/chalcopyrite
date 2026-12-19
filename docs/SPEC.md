# Spesifikasi produk — Chalcopyrite

## Ringkas
Pemantau pemakaian data seluler per paket kuota dengan perkiraan tanggal habis dan peringatan.

## Fitur MVP (1.0)
| ID | Fitur |
|---|---|
| F1 | Onboarding: izin Usage access, penjelasan |
| F2 | Pemakaian per app per hari (seluler vs Wi-Fi) |
| F3 | Ember kuota: nama, besar GB, jam berlaku, app yang dihitung, tanggal habis |
| F4 | Proyeksi tanggal habis + peringatan 80% dan 95% |
| F5 | Widget sisa kuota |

## Di luar MVP
Template paket operator (v1.1, diisi tim, tanpa scraping), dual SIM penuh (v1.1), baca sisa kuota via USSD/SMS (ditunda, izin sensitif).

## Non-fungsional
minSdk 26, targetSdk 37; RAM < 80 MB; APK < 8 MB; tes di HP 3 GB RAM.

## Izin
PACKAGE_USAGE_STATS (diaktifkan user di Settings), POST_NOTIFICATIONS, READ_PHONE_STATE **tidak** dipakai di MVP (dual SIM via subscriptionId dari NetworkStats template bila memungkinkan; jika butuh, putuskan di 0.3.2 dan catat ADR).
