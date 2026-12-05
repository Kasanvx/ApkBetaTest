# HOCI Housekeeping (APK)

Aplikasi Android untuk inventaris housekeeping Hotel Cianjur. Terhubung ke server `https://khasan.site/api/hk`.

## Isi repo
- `www/index.html`: seluruh tampilan dan logika aplikasi
- `www/config.js`: alamat API server
- `www/img/logo.png`: logo merak
- `assets/`: ikon dan splash untuk APK
- `capacitor.config.json`, `package.json`: pengaturan Capacitor
- `.github/workflows/build-apk.yml`: build APK otomatis di GitHub Actions

## Build
Push ke branch `main`, lalu unduh artifact `hoci-housekeeping-apk` dari tab Actions.
