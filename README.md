# KIPP IKN Digital Twin

Prototipe Digital Twin KIPP IKN berbasis point cloud dan orthophoto (CesiumJS + API lingkungan).
Proyek kelompok mata kuliah Kembaran Digital, Teknik Geodesi UGM.

## Anggota
- Aseanthy Trias N. L.
- Umu Salma
- Nafisah Azzahra

## Struktur Folder
- `data/processed/` : data olahan kecil (footprint, GeoJSON)
- `scripts/` : script pengolahan (PDAL, GDAL)
- `webapp/` : aplikasi web 3D
- `docs/` : laporan dan diagram

## Data
Data besar (point cloud, orthophoto, DTM, DSM)

## Cara Menjalankan
1. `cd webapp`
2. `npm install`
3. Buat file `.env` berisi token Cesium dan API key TomTom (lihat `.env.example`)
4. `npm run dev`
