# Dashboard PGK Uronefrologi · SATUSEHAT (Revisi PRD)

Dashboard interaktif Registry Uronefrologi (data simulasi), satu file `index.html` tanpa dependensi.

Buka versi online melalui GitHub Pages:
`https://megatrisnaa.github.io/dashboard-uronefrologi/`

## Isi dashboard
- **Ringkasan Utama**: total kunjungan dan pasien uronefrologi, kunjungan dan pasien PGK, pasien baru PGK, mortalitas pada terapi.
- **Gambaran Kunjungan Uronefrologi**: peta sebaran per provinsi, tren kunjungan bulanan, kunjungan per penyakit (kunjungan baru/lama), demografi (jenis kelamin × kelompok usia Kemenkes).
- **Penyakit Ginjal Kronis (PGK)**: distribusi stadium, penyakit dasar penyebab PGK (per pasien).
- **Terapi Pengganti Ginjal**: proporsi pasien menjalani terapi, pergerakan jenis terapi per bulan (HD, dialisis peritoneal, transplantasi), sebaran per provinsi, terapi per kelompok usia dan jenis kelamin.
- **Luaran Klinis**: in-hospital mortality, mortalitas per jenis terapi, lost to follow up (LTFU) per bulan dan per jenis terapi.
- Tab **Perhitungan** menjelaskan definisi, rumus, dan angka setiap metrik.

## Catatan
- Semua angka adalah **data simulasi**, bukan data pasien sebenarnya.
- Kelompok usia mengikuti Kemenkes: anak <10, remaja 10–19 (WHO), dewasa 20–44, pra-lansia 45–59, lansia ≥60 tahun.
- Beberapa elemen disembunyikan sementara dan bisa ditampilkan lagi lewat pengaturan di kode: `SHOW_LTFU` (KPI dan kolom LTFU di Ringkasan/tabel) dan `SHOW_FAC_FILTER` (filter Fasyankes).
