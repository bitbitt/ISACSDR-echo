# CONTEXT TRANSFER v7 — ISAC Bistatic OFDM (Phase 1)

> Dokumen pindah-konteks untuk melanjutkan project di chat baru.
> Menggantikan CONTEXT_TRANSFER v6. Berisi: status, lesson learned,
> proof, apa yang dilampirkan di chat baru, dan work plan.
>
> **PERUBAHAN BESAR v7:** Phase 1E (run target bergerak) SUDAH dilakukan.
> Hasil: range estimation kuantitatif TERBUKTI GAGAL (target tenggelam di
> skirt direct path). KEPUTUSAN FINAL: pivot sensing dari "ukur jarak" ke
> "deteksi gerakan device-free via perturbasi kanal" (jalur C). Lihat §5-8.

---

## 1. RINGKASAN PROJECT

ISAC (Integrated Sensing and Communication) bistatic, OFDM-based, V2I.
Satu waveform OFDM dipakai serentak untuk komunikasi ("STEI" text payload)
dan sensing.

**ARAH SENSING (direvisi v7):** BUKAN range estimation kuantitatif (terbukti
gagal — §5). Sensing = **deteksi gerakan kualitatif** dari perturbasi estimasi
kanal `H_est` antar-frame (device-free / CSI-based motion detection).

**Hardware:**
- TX: USRP B210 (serial 000000037)
- RX: LibreSDR (serial HQHGTFH)
- fc = 5.9 GHz, FS = 40 MS/s
- Setup: dual omni-antenna, bistatic, jarak TX-RX ~55 cm
- Ruangan lab: 4x4 m, BANYAK rack server (multipath logam berat)
- TIDAK ada shared clock TX-RX (tanpa 10 MHz ref) → ada drift CFO/SCO

**KEPUTUSAN HARDWARE — PERMANEN, jangan diusulkan lagi:**
- TIDAK akan pakai shared 10 MHz clock (drift SCO diterima apa adanya).
- TIDAK akan pindah ke monostatik.
- TIDAK akan ganti SDR.
Semua solusi harus bekerja DALAM batasan hardware ini.

**OFDM:**
- NSC=64, NCP=16, NSYM=26, frame=2320 sample
- 50 subcarrier aktif, BW efektif 31.25 MHz
- Range resolution teoretis ~4.8 m
- CIR: IFFT 256-bin (oversample 4x), bin_to_meter = 1.875 m/bin

**Software:** `ofdm_isac_bistatic.py` — single file Python, ~2000 baris.

---

## 2. STATUS TERKINI

| Phase | Status |
|---|---|
| 1A — FS sweep | DONE, fs_winner = 40 MHz |
| 1B — V2I comm "STEI" QPSK | DONE, PRR ~96% |
| 1C — Range estimation | SELESAI sebagai DIAGNOSIS. Verdict: GAGAL untuk ranging kuantitatif (§5). Tidak dilanjutkan. |
| 1D — Live plot matplotlib | ADA (--plot flag) |
| 1E — Lab validation (moving target) | **DONE** — run gerakan 24-05-2026 (`playground_test_gerak_24-05.csv`, 20541 frame). Membuktikan target tidak terdeteksi sebagai echo. |
| 1F — Motion sensing (BARU) | **BELUM — ini tugas utama chat baru.** Pivot ke deteksi gerakan via delta-`H_est`. Lihat §8. |

**Versi kode:** `ofdm_isac_bistatic.py` = **v1.4** (final untuk jalur range; tidak
diubah lagi). Pengembangan berikutnya = jalur motion sensing, butuh kode baru.

### Baseline metrik FAKTUAL
- PRR comm: **~96%** (dari counter-gap continuity, BUKAN dari crc_ok — Lesson #10)
- OVF: **~4%/frame** (kolom `ovf` di CSV = cumulative counter — Lesson #9)
- Comm EVM: ~ -14 dB (QPSK), sehat
- Sense EVM: **~ -14 dB (BPSK)** — di run 24-05 SUDAH SEHAT (dulu -2.4 dB). Pindah
  ruangan / reseat hardware memperbaikinya. Open issue D LAMA = selesai.
- Echo sensing: didominasi self-clutter di 7.5/9.4/11.25 m, ~15% frame. BUKAN target
  (terbukti — §5). Tidak relevan lagi sebagai metrik.

---

## 3. RIWAYAT PERUBAHAN KODE (v1.0 → v1.4)

| Versi | Perubahan | Hasil |
|---|---|---|
| v1.0 (echo.py) | Baseline awal Phase 1C | Ghost echo tersebar sampai 129 m. Rusak. |
| v1.1 | Hard geometric limit + background subtraction + median threshold | Ghost >12 m HILANG |
| v1.2 | Producer-consumer queue | GAGAL TOTAL (2 juta queue drop). Di-revert |
| v1.3 | Single-thread + chunk recv 65536 + frozen clutter map + anti-zombie shutdown | Noise floor KOLAPS (-91/-234 dB garbage). Echo masih ~29% frame |
| **v1.4** | Noise floor dari CIR mentah (fisik) + default threshold 8→14 dB | Noise floor SEHAT (-51.5 dB stabil). **Tapi echo masih ~27% frame** — threshold fix tidak menyelesaikan false alarm |

---

## 4. LESSON LEARNED

### Masih berlaku dari v5 (jangan ulangi)
- **#1** Producer-consumer queue Python GAGAL untuk throughput tinggi (GIL war). Single-thread.
- **#2** OVF bukan masалah software RX. Memperbesar chunk recv tidak menolong.
- **#3** Diagnosis harus dari DATA (code/CSV/test), bukan tebakan.
- **#4** Background subtraction tidak menghapus noise termal — hanya clutter deterministik.
- **#5** "PRR 99.62%" CONTEXT_v4 TIDAK terverifikasi. Baseline realistis ~95-96%.
- **#7** Batas fisika tak bisa di-software: ruangan kecil + rack, BW 40 MHz, tanpa shared clock.
- **#8** Test logika sebelum deploy.

### BARU dari chat ini (penting)
- **#9 — Kolom `ovf` di CSV adalah CUMULATIVE counter, bukan flag per-frame.**
  Salah baca bisa menyimpulkan "OVF 99%". Faktual: ~400 event / 10000 frame ≈ **4%/frame**.
- **#10 — `crc_ok=100%` di CSV MENYESATKAN.** CSV hanya mencatat frame yang BERHASIL
  didemodulasi; frame yang hilang (sync fail) tidak punya baris. PRR sebenarnya HARUS
  dihitung dari diskontinuitas kolom `counter` (~400 gap / 10000 → PRR ~96%).
- **#11 — "Echo 7.50 m" BUKAN objek dan BUKAN noise. Itu skirt direct path sendiri.**
  `clutter_lab.npy` membuktikan: clutter map turun mulus monoton dari bin 0
  (bin4=7.5m −2.4 dB, bin6=11.25m −6.5 dB). Bentuk mainlobe window Hanning, bukan
  benjolan reflektor. Self-clutter direct path bocor ke bin tetangga.
- **#12 — Menaikkan threshold TIDAK bisa memperbaiki self-clutter.** Residu skirt
  skala dengan daya direct path, bukan noise. v5 Lesson #6 ("echo = noise false
  alarm, fix = naikkan threshold") SALAH framing.
- **#13 — Seluruh zona target (0-12 m) berada DI DALAM skirt direct path.** Skirt
  masih −6.5 dB di 11.25 m; butuh skip ~15 m untuk bersih, tapi delta-path max
  ruangan ~12 m. Tidak ada jendela deteksi bersih. Ranging kuantitatif TIDAK
  realistis di ruangan/BW ini. Sensing harus kualitatif (berbasis gerakan).
- **#14 — Semua validasi (s/d v6) ruangan DIAM saja.** Tidak bisa tuning filter
  diskriminasi tanpa run target bergerak dulu. (Sudah dilakukan di v7 — lihat #15.)
- **#15 — Run target bergerak (24-05) MEMBUKTIKAN ranging gagal.** Target manusia
  bergerak ~5 m (delta-path bistatik s/d ~10 m): NOL echo di range baru. Semua
  3030 echo tetap terkunci di 7.5/9.4/11.25 m — bin skirt yang sama dgn run diam.
  Echo TIDAK range-walk, TIDAK berkorelasi dgn gerakan (flat ~15% di 4 kuartal).
  Target tenggelam di skirt direct path. Pindah ruangan tidak menolong — masalahnya
  bukan ruangan, melainkan direct-path PSF (Lesson #13). Ranging kuantitatif MATI.
- **#16 — Sinyal sensing yang BENAR ada di perturbasi `H_est`, bukan di CIR bin.**
  Saat orang melintas jalur direct, `direct_db` bergejolak (std 0.18→2.38 dB).
  Itu sinyal "ada gerakan" yang nyata. Sensing harus pakai variasi estimasi kanal
  antar-frame (device-free / CSI motion detection, mirip basis IEEE 802.11bf),
  BUKAN range bin. "9.4 m" yang sempat terlihat di plot = fluktuasi skirt, bukan
  target — muncul juga saat ruangan diam, jangan diklaim sebagai deteksi.

---

## 5. PROOF (ringkas — bukti data)

**A. clutter_lab.npy — profil dari puncak (bin 0 = direct):**

| Bin | Range | dB rel. direct |
|---|---|---|
| 0 | 0 m | 0 |
| 3 | 5.6 m | −1.2 |
| 4 | 7.50 m | −2.4 |
| 6 | 11.25 m | −6.5 |
| 8 | 15 m | −13.4 |

Turun mulus monoton → mainlobe/skirt direct path, bukan reflektor.

**B. Perbandingan 3 run hardware (22-05-2026, semua ruangan DIAM):**

| Metrik | echo.py (1251) | v1.3 (1253) | v1.4 (1255) |
|---|---|---|---|
| PRR (counter gaps) | ~96% | ~96% | ~96% |
| OVF (~/frame) | ~4% | ~4% | ~4% |
| Echo range | tersebar 20–129 m | 7.5/9.4/11.25 m | 7.5/9.4 m |
| Noise floor | −54 dB | −91/−234 (garbage) | −51.5 (sehat) |
| Frame ber-echo | 45% | 29% | 27% |

**C. Simulasi threshold pada CSV v1.4:** nf+16 dB → sisa 2 echo; nf+17 dB → 0.
Threshold tinggi "berhasil" secara angka TAPI residu skirt (−41 dB) selevel target
foil realistis → menaikkan threshold juga membunuh target nyata. Bukan fix.

**D. Run target BERGERAK (`playground_test_gerak_24-05.csv`, 20541 frame):**

| Aspek | Hasil | Arti |
|---|---|---|
| Echo range | 7.5 m (2793), 9.4 m (233), 11.25 m (4). NOL di luar itu | Tidak ada echo target |
| Echo per kuartal | 16% / 13% / 15% / 15% (flat) | Tidak berkorelasi gerakan |
| Range-walk | Tidak ada | Target tidak terdeteksi |
| `direct_db` rolling-std | naik 0.18 → 2.38 dB di 68/410 window | Gerakan TERLIHAT di perturbasi kanal |
| PRR / Sense EVM | ~96% / −13.9 dB | Comm sehat, sense path sehat |

Kesimpulan: range-based sensing GAGAL; sinyal gerakan ADA tapi di perturbasi
kanal, bukan di CIR bin → dasar pivot ke jalur motion sensing.

---

## 6. MASALAH TERBUKA

| # | Masalah | Status | Catatan |
|---|---|---|---|
| A | Range estimation kuantitatif | DITUTUP — gagal permanen | Target di dalam skirt direct path. Bukan di-fix, jadi "limitation" di README. |
| B | Geometri/BW fundamental | Diterima sebagai batas | TX-RX 55 cm + ruangan + BW 40 MHz. Hardware tidak diubah (keputusan permanen §1). |
| C | OVF ~4% | Diterima sebagai baseline | Bukan masalah software |
| D | Motion sensing belum diimplementasi | TUGAS BERIKUTNYA | Pivot ke delta-`H_est`. Lihat §8. |
| E | `H_est` belum di-log ke CSV | Blocker untuk Phase 1F | Perlu tambah kolom logging dulu (§8 langkah 1) |

---

## 7. APA YANG DILAMPIRKAN DI CHAT BARU

Wajib upload:
1. **`ofdm_isac_bistatic.py`** — kode v1.4 terkini.
2. **`CONTEXT_TRANSFER.md`** — dokumen ini (v7).
3. **`playground_test_gerak_24-05.csv`** — run target bergerak, 20541 frame. Bukti
   utama Phase 1E + baseline untuk merancang motion detector.
4. (opsional) `clutter_lab.npy` — clutter map, bukti skirt direct path.
5. (opsional) CSV statis lama (`lab_20260522_1251/1253/1255.csv`) pembanding.

---

## 8. WORK PLAN (jalur motion sensing — Phase 1F)

Range estimation DITUTUP. Sensing baru = **deteksi gerakan dari perturbasi
`H_est`** (device-free / CSI motion detection). Tidak mengubah waveform — comm
tetap jalan, ISAC tetap sejati (satu waveform, comm + sensing serentak).

### Langkah 1 — Tambah logging `H_est` (BLOCKER, wajib pertama)
`H_est` (64 subcarrier complex) sudah dihitung tiap frame di `sync_and_demod`
tapi TIDAK di-log. Tambah ke CSV. Hemat: jangan log 64 complex mentah —
log **metrik skalar** turunannya:
- `dh_norm` = ‖H_t − H_{t-1}‖ (delta antar-frame berurutan)
- opsional: `h_var` = varians |H_est| antar subcarrier
Cukup 1-2 kolom baru. Itu sinyal gerakannya.

### Langkah 2 — Run kalibrasi + gerakan terjadwal
300 frame DIAM (baseline statistik delta-H) → lalu gerakan terjadwal:
catat detik orang MASUK / DIAM / KELUAR. Perlu ground-truth waktu supaya
bisa cek detektor benar/salah.

### Langkah 3 — Analisis offline
Apakah `dh_norm` jelas memisahkan periode diam vs gerak? Tentukan threshold
(mis. mean + N·sigma dari fase kalibrasi). Output detektor = biner per window:
DIAM / ADA GERAKAN. Bukan jarak, bukan posisi.

### Langkah 4 — Implementasi motion detector
Kalau langkah 3 jelas: tambah blok deteksi real-time (single-thread, murah) +
indikator di live plot. Ganti panel "range profile" jadi "motion timeline".

### Langkah 5 — Dokumentasi & demo
README jujur: comm PRR ~96% + motion sensing kualitatif device-free.
Klaim = deteksi GERAKAN, bukan ukur jarak.

### TIDAK dikerjakan
- Range estimation kuantitatif (terbukti gagal — Lesson #15).
- Mengklaim "9.4 m" sebagai deteksi target (itu skirt — Lesson #16).
- Shared clock / monostatik / ganti SDR (keputusan hardware permanen §1).
- Producer-consumer, kejar PRR 99% via software, naikkan threshold sebagai fix.

---

## 9. PARAMETER PENTING

| Parameter | Nilai | Catatan |
|---|---|---|
| FS | 40 MS/s | fs_winner Phase 1A |
| tx-gain / rx-gain | 90 / 76 dB | working point aktual |
| max-range-m | 12 | hard limit geometris |
| echo-threshold-db | 14 (default v1.4) | run diagnostik pakai 8 |
| calib-frames | 300 | fase kalibrasi clutter map, ruangan diam |
| RECV_CHUNK | 65536 | sample per st.recv |
| bin_to_meter | 1.875 m/bin | c / (FS x oversample 4) |
| direct_skip_bins | 3 | TERLALU KECIL — skirt masih kuat di bin 4-6 |

---

## 10. PROMPT PEMBUKA UNTUK CHAT BARU

```
Lanjutkan project ISAC bistatic OFDM. Baca CONTEXT_TRANSFER.md (v7) dulu untuk
konteks lengkap, lesson learned, proof, dan work plan.

Status: range estimation kuantitatif SUDAH DITUTUP — terbukti gagal lewat run
target bergerak (target tenggelam di skirt direct path, Lesson #15). Keputusan
final: pivot ke MOTION SENSING — deteksi gerakan dari perturbasi H_est antar-
frame (device-free / CSI). Mulai dari Work Plan §8 langkah 1 (tambah logging
delta-H_est ke CSV).

Saya lampirkan playground_test_gerak_24-05.csv (run gerakan, 20541 frame).

Catatan keras: jangan usulkan shared clock / monostatik / ganti SDR (hardware
permanen). Jangan klaim "9.4 m" sebagai deteksi (itu skirt). Sensing = deteksi
GERAKAN kualitatif, bukan ukur jarak. Baseline PRR realistis = 96%.
```
