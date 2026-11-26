# Tamsfinity Game Catalog

Katalog dinamis untuk **Game Center**, **Trigger Game Eksklusif**, dan **1-Click Stream Preset** di aplikasi Tamsfinity Desktop tanpa perlu update installer `.exe`.

## Cara Menambahkan Game / Mod Baru (Gratis, Tanpa Update Aplikasi)

1. **Siapkan Command List** di `commands/<slug>.json` (array `[{ "value": "spawn_x", "label": "...", "color": "#..." }]`).
2. *(Opsional)* Tambahkan file **Preset Profile** di `presets/<slug>.json` dan ikon/banner di `assets/`.
3. **Tambahkan entry game** di `catalog.json`:
   - Atur `slug`, `actionGameId`, `name`, `version`, `downloadUrl` (HTTPS), `webhook` (`defaultHost` wajib `http://127.0.0.1:<port>`), `commandsUrl`, serta blok `license` (`mode: "gamedev"` atau `"free"`).
4. **Commit & Push ke branch `main`**.
   Aplikasi Tamsfinity user akan otomatis membaca pembaruan saat dibuka atau saat klik tombol **Segarkan Lisensi**.
