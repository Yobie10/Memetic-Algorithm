# Laporan Memetic Algorithm (LTH) untuk Penyusunan Jadwal Kuliah & Alokasi Ruang

Repositori ini berisi solusi Tugas Komputasi Evolusioner: penjadwalan 12 mata kuliah ke 8 slot waktu dan 4 ruangan dengan **Memetic Algorithm berarsitektur LTH (Low-Level Teamwork Hybrid)**. Implementasi murni Python Standard Library ada di `Penjadwalan_Kuliah_NSGA2_Memetic_Eksperimen.ipynb`; artefak eksperimen (CSV, JSON, PNG) ada di `hasil_eksperimen_ipynb/`.

---

## 1. Rumusan Masalah

Data dari `jadwal_kuliah.json`:

| Komponen | Jumlah / Nilai |
| :--- | :--- |
| Mata kuliah | 12 |
| Slot waktu | 8 (`S0`–`S7`; preferensi dosen `[0,1,2,3]`) |
| Ruangan | 4 (`Ruang 101` 40 teori, `Aula` 80 teori, `Lab A` 36 lab, `Lab B` 30 lab) |
| Dosen | 7 (Ari, Budi, Citra, Dedi, Eka, Fajar, Gina) |
| Kelas mahasiswa | 3 (TI-1A, TI-2A, TI-3A) |

Satu kromosom sepanjang 12 gen: `X = [(s_0,r_0), ..., (s_11,r_11)]`, dengan `s_i ∈ {0..7}`, `r_i ∈ {0..3}`. Ruang pencarian `(8 × 4)^12 ≈ 1,15 × 10^18`.

### Hard Constraints

Aturan dasar:

1. Tidak ada bentrok ruang `(slot, ruang)`.
2. Tidak ada bentrok dosen pada slot yang sama.
3. Tidak ada bentrok kelas mahasiswa pada slot yang sama.
4. Kapasitas ruang ≥ jumlah peserta.
5. Tipe ruang sesuai `required_room_type`.

Aturan khusus:

6. **Aturan Khusus 1** — mata kuliah **Algoritma** wajib di **slot 0** (`Senin 08.00–10.00`).
7. **Aturan Khusus 2** — dosen **Budi** (Basis Data & Kecerdasan Buatan) hanya boleh mengajar di ruangan bertipe **`lab`** (Lab A atau Lab B).

Total pelanggaran `CV(X) = v_ruang + v_dosen + v_kelas + v_kapasitas + v_tipe + v_algo + v_budi`. Solusi feasible jika `CV = 0`.

### Fungsi Tujuan (diminimalkan)

- `f1(X)`: penalti preferensi dosen — jumlah mata kuliah yang `s_i` di luar `Pref(dosen_i) = {0,1,2,3}`.
- `f2(X)`: total kursi terbuang — `Σ max(0, kapasitas(r_i) - peserta(i))`.

### True Pareto Front

Dengan analisis backtracking eksak (sel `Bagian 2.4`), `f2` minimum = 58 kursi (semua mata kuliah teori di Ruang 101). Setiap mata kuliah teori yang terpaksa masuk Aula menambah tepat 40 kursi terbuang. Hasilnya 5 titik optimal non-dominated:

| `k` MK di Aula | `f1` | `f2` |
| :---: | :---: | :---: |
| 0 | 4 | 58 |
| 1 | 3 | 98 |
| 2 | 2 | 138 |
| 3 | 1 | 178 |
| 4 | 0 | 218 |

`PF* = {(0,218), (1,178), (2,138), (3,98), (4,58)}`, HV maksimum dengan titik referensi `(12, 500)` adalah `0.8173`.

---

## 2. Solusi: Memetic Algorithm LTH

### 2.1 Arsitektur LTH

```
Populasi awal (acak)
        │
        ▼
Evaluasi (f1, f2, CV) → Deb's Feasibility Rule
Fast Non-Dominated Sort + Crowding Distance
        │
        ▼
Binary Tournament Selection
        │
        ▼
[LTH #1] Heuristic Crossover (p_hc)
  pilih gen dari orang tua berbiaya lokal minimum,
  paksa Algoritma ke slot 0 dan mata kuliah Budi ke lab,
  bobot preferensi acak per anak agar Pareto front melebar
        │
        ▼
Mutasi gen (p_m)
        │
        ▼
[LTH #2] Repair Heuristic + Guided Local Search (p_ls, S_ls)
  1. repair deterministik Aturan Khusus 1 & 2
  2. perbaiki konflik ruang/dosen/kelas/kapasitas/tipe
  3. local search (s, r) terbaik sejumlah S_ls langkah
        │
        ▼
Elitism: P_{t+1} dari P_t ∪ Q_t (sort + crowding distance)
```

### 2.2 Bentuk Hibridisasi

- **Heuristic Crossover** (`heuristic_crossover`): membangun anak gen demi gen; urutan mengacu pada orang tua. Untuk tiap gen diambil kandidat dari kedua orang tua, dan dipilih yang **biaya lokalnya lebih kecil**. Biaya lokal = `1000 × pelanggaran + w_pref × penalti preferensi + 0.05 × kursi terbuang`, dengan `w_pref` diacak per anak. Aturan Khusus 1 & 2 langsung dipaksakan di tahap ini.
- **Repair Heuristic / Local Search di dalam mutasi** (`repair_and_local_search`): setelah mutasi acak, tahap repair memaksa Algoritma ke slot 0 dan mata kuliah Budi ke ruang lab valid, lalu `S_ls` iterasi local search memilih mata kuliah bermasalah (atau acak bila sudah feasible) dan memindahkannya ke `(slot, ruang)` berbiaya terendah.
- **Seleksi & elitism**: Deb's Feasibility Rule (feasible selalu menang atas infeasible; sesama feasible diuji Pareto dominance), fast non-dominated sorting, crowding distance, binary tournament, dan `P_{t+1}` diambil dari gabungan populasi + offspring.

### 2.3 Parameter

Baseline dan hasil tuning OFAT (Bagian 4 notebook):

| Parameter | Baseline | Tuned |
| :--- | :---: | :---: |
| `pop_size` | 40 | 80 |
| `generations` | 30 | 50 |
| `crossover_rate` | 0.90 | 0.70 |
| `mutation_rate` | 0.15 | 0.05 |
| `tournament_size` | 2 | 5 |
| `heuristic_crossover_rate` | 0.80 | 1.00 |
| `local_search_rate` | 0.60 | 1.00 |
| `local_search_steps` | 3 | 8 |

---

## 3. Hasil Eksperimen

### 3.1 Eksperimen 8 Parameter (OFAT, 5 Seed)

Ringkasan temuan (tabel lengkap di output sel Bagian 4):

| Parameter | Kecenderungan |
| :--- | :--- |
| `pop_size` | HV membaik dari 0.7985 (20) ke 0.8079 (80); PF* 92% → 96%. |
| `generations` | 10–20 generasi HV 0.7703; 50–80 generasi HV 0.8079. |
| `crossover_rate` | `0.70` terbaik (HV 0.8079); perbedaan antar level kecil. |
| `mutation_rate` | `0.05` terbaik (HV 0.8173, PF* 100%); > 0.15 menurunkan HV. |
| `tournament_size` | `5` terbaik (HV 0.8173, PF* 100%). |
| `heuristic_crossover_rate` | `1.00` terbaik (HV 0.8079); `0.00` hanya 0.7891. |
| `local_search_rate` | Sangat berpengaruh: `0.00` HV 0.6501 (PF* 36%), `1.00` HV 0.8173 (PF* 100%). |
| `local_search_steps` | `8` terbaik (HV 0.8173). |

### 3.2 Interaksi 2D (`p_ls × S_ls`, 3 Seed)

Mean generasi hingga 100% PF* dan waktu (detik):

| `p_ls \ S_ls` | 1 | 2 | 4 | 6 |
| :---: | :---: | :---: | :---: | :---: |
| 0.20 | 24.7 / 0.141 | 24.0 / 0.145 | 24.3 / 0.174 | 21.3 / 0.178 |
| 0.40 | 25.0 / 0.136 | 27.0 / 0.171 | 21.3 / 0.220 | 28.3 / 0.266 |
| 0.70 | 27.7 / 0.182 | 20.3 / 0.229 | 27.3 / 0.325 | 16.3 / 0.394 |
| 1.00 | 19.7 / 0.211 | 13.0 / 0.294 | 16.3 / 0.398 | 24.7 / 0.481 |

### 3.3 Studi Ablasi LTH (10 Seed)

Populasi 40, generasi 30, 2 aturan khusus aktif, `p_hc = 1.0`, `p_ls = 1.0`, `S_ls = 8`:

| Varian | HV (mean±std) | IGD | PF* Cov | Feas% | Aturan% | GenPF* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| A1: +HeuristicCX | 0.7222 ± 0.0169 | 0.0498 | 62.0% | 100% | 100% | 31.0 |
| A2: +RepairLS | 0.8032 ± 0.0227 | 0.0069 | 94.0% | 100% | 100% | 16.7 |
| A3: Full LTH | 0.8173 ± 0.0000 | 0.0000 | 100.0% | 100% | 100% | 13.3 |

Kedua komponen saling melengkapi: Heuristic Crossover menjaga keragaman dan kepatuhan aturan, Repair Local Search mempercepat konvergensi ke seluruh PF*.

### 3.4 Evaluasi Final (12 Seed Independen, 500–511)

| Model | HV (mean±std) | Median | IGD | PF* Cov | Feas% | GenPF* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Memetic LTH Baseline | 0.8017 ± 0.0231 | 0.8173 | 0.0077 | 93.3% | 100% | 21.1 |
| Memetic LTH Tuned | 0.8173 ± 0.0000 | 0.8173 | 0.0000 | 100.0% | 100% | 9.2 |

Uji Mann–Whitney U (dua sisi) pada HV: `U = 48.0`, `p = 0.0357`, Cliff's delta `+0.333` (effect size medium) — perbedaan Tuned vs Baseline signifikan pada α = 0.05.

### 3.5 Audit Constraint & Jadwal Rekomendasi

Kelima titik PF* (`(0,218)`, `(1,178)`, `(2,138)`, `(3,98)`, `(4,58)`) diaudit dengan `evaluate_detailed`: `CV = 0`, tidak ada bentrok ruang/dosen/kelas, kapasitas dan tipe ruang sesuai, Algoritma di slot 0, dan kedua mata kuliah Budi di lab. Jadwal lengkap ada di `hasil_eksperimen_ipynb/ringkasan_dan_jadwal_optimal.json`, ringkasan 3 skenario:

| Skenario | `f1` | `f2` | Deskripsi |
| :--- | :---: | :---: | :--- |
| A — Prioritas Preferensi Dosen | 0 | 218 | Semua dosen di slot preferensi; 4 MK teori di Aula. |
| B — Kompromi Seimbang (Knee Point) | 2 | 138 | Rekomendasi default. |
| C — Prioritas Efisiensi Ruang | 4 | 58 | Kursi terbuang minimum; 0 MK teori di Aula. |

Contoh Skenario B `(2, 138)`:

| Slot | Ruang 101 | Aula | Lab A | Lab B |
| :--- | :--- | :--- | :--- | :--- |
| S0 Senin 08.00–10.00 | Rekayasa Perangkat Lunak | Algoritma | - | Jaringan Komputer |
| S1 Senin 10.00–12.00 | Matematika Diskrit | - | - | - |
| S2 Selasa 08.00–10.00 | Kewirausahaan | - | Basis Data | Cloud Computing |
| S3 Selasa 10.00–12.00 | Statistika | Bahasa Inggris | - | Kecerdasan Buatan |
| S4 Rabu 08.00–10.00 | - | - | - | - |
| S5 Rabu 10.00–12.00 | Sistem Operasi | - | - | - |
| S6 Kamis 08.00–10.00 | - | - | - | - |
| S7 Kamis 10.00–12.00 | Etika Profesi | - | - | - |

---

## 4. Kesimpulan

1. Memetic Algorithm LTH dengan Heuristic Crossover dan Repair Local Search di proses mutasi berhasil memenuhi kedua aturan khusus sekaligus semua hard constraint.
2. Konfigurasi tuned mencapai **100% PF\* Coverage**, **IGD = 0**, **100% feasibility**, dan **100% kepatuhan aturan khusus** pada 12 seed independen.
3. Local search rate dan local search steps adalah faktor paling berpengaruh; Heuristic Crossover meningkatkan kualitas dan menjaga keragaman front.
4. Tiga skenario jadwal dapat dipilih sesuai prioritas manajerial; Skenario B `(2, 138)` direkomendasikan sebagai kompromi.

## 5. Keterbatasan

- Dataset kecil (12 MK, 8 slot, 4 ruang); skala kampus nyata memerlukan evaluasi inkremental/graf konflik.
- Preferensi dosen seragam `[0,1,2,3]`.
- Aturan khusus masih hard-coded, belum berupa konfigurasi JSON.

## 6. Pembagian Video Penjelasan

| Anggota | Materi | Referensi notebook |
| :--- | :--- | :--- |
| Anggota 1 | Latar belakang, data, constraints, 2 fungsi tujuan, True PF* | Bagian 1–2 |
| Anggota 2 | Arsitektur Memetic LTH (dominance, sorting, crowding, Heuristic Crossover & Repair LS) + eksperimen 8 parameter | Bagian 3–4 |
| Anggota 3 | Interaksi parameter 2D + studi ablasi LTH | Bagian 5–6 |
| Anggota 4 | Evaluasi multi-seed, uji Mann–Whitney U, audit constraint, 3 skenario jadwal, kesimpulan | Bagian 7–10 |
