# Memetic-Algorithm
Tugas Akhir Komputasi evolusioner — Penyusunan Jadwal Kuliah & Alokasi Ruang dengan **Memetic Algorithm (LTH)**.

## Isi repositori

| Berkas | Keterangan |
| :--- | :--- |
| `Penjadwalan_Kuliah_NSGA2_Memetic_Eksperimen.ipynb` | Notebook implementasi & seluruh eksperimen (sudah dieksekusi, lengkap dengan output & grafik). |
| `LAPORAN_Memetic_Algorithm_LTH.md` | Laporan ringkas: rumusan masalah, arsitektur LTH, hasil eksperimen, kesimpulan. |
| `jadwal_kuliah.json` | Dataset 12 mata kuliah, 8 slot, 4 ruangan, preferensi dosen. |
| `hasil_eksperimen_ipynb/` | Artefak eksperimen: CSV mentah/ringkasan, uji statistik, JSON jadwal optimal, PNG grafik. |

## Metode

Memetic Algorithm berarsitektur **LTH (Low-Level Teamwork Hybrid)**:
- **Heuristic Crossover** di proses crossover (memilih gen berbiaya lokal minimum, memenuhi Aturan Khusus 1 & 2).
- **Repair Heuristic + Guided Local Search** di dalam proses mutasi (perbaikan deterministik aturan khusus, konflik, lalu local search `(slot, ruang)`).

Aturan khusus: mata kuliah **Algoritma** wajib di slot 0; dosen **Budi** (Basis Data & Kecerdasan Buatan) hanya di ruangan bertipe `lab`.

## Menjalankan notebook

```bash
pip install matplotlib   # opsional; tanpa matplotlib notebook tetap jalan dengan fallback tabel
jupyter notebook Penjadwalan_Kuliah_NSGA2_Memetic_Eksperimen.ipynb
```

Jalankan sel dari atas ke bawah. Seluruh logika inti memakai Python Standard Library; matplotlib hanya untuk grafik opsional. Artefak ditulis ke `hasil_eksperimen_ipynb/`.

## Hasil utama

- True Pareto Front eksak: `(0,218), (1,178), (2,138), (3,98), (4,58)`; `HV_max = 0.8173`.
- Memetic LTH Tuned (12 seed independen): HV `0.8173 ± 0.0000`, IGD `0.0000`, PF* Coverage `100%`, Feasibility `100%`, kepatuhan aturan khusus `100%`.
- Uji Mann–Whitney U Tuned vs Baseline: `p = 0.0357`, Cliff's delta `+0.333` (medium).
- Jadwal optimal seluruh titik PF* tersedia di `hasil_eksperimen_ipynb/ringkasan_dan_jadwal_optimal.json`.
