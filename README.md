# ISAC Bistatic OFDM — V2I Sensing & Communication (Phase 1)

Sistem **Integrated Sensing and Communication (ISAC)** bistatik berbasis OFDM untuk
skenario V2I. Satu waveform OFDM dipakai serentak untuk **komunikasi** (text payload
"STEI", QPSK) dan **sensing gerakan** (deteksi gerakan device-free dari perturbasi
estimasi kanal antar-frame).

Implementasi di SDR riil: USRP B210 (TX) + LibreSDR (RX), fc = 5.9 GHz.

> **Status jujur:** komunikasi V2I berjalan (PRR ~96%). Range estimation kuantitatif
> SUDAH DIUJI dan TERBUKTI GAGAL di setup ini (target tenggelam di skirt direct
> path — lihat [Temuan & Proof](#temuan-utama--proof)). Sensing diarahkan ke
> **deteksi gerakan kualitatif** dari perturbasi kanal — lihat
> [Limitasi](#limitasi-known-issues) dan [Roadmap](#roadmap--work-plan).

---

## Daftar Isi
- [Arsitektur Sistem](#arsitektur-sistem)
- [Hardware & Parameter](#hardware--parameter)
- [Status Pengembangan](#status-pengembangan)
- [Temuan Utama & Proof](#temuan-utama--proof)
- [Lesson Learned](#lesson-learned)
- [Apa yang Dipelajari & Didapat](#apa-yang-dipelajari--didapat)
- [Limitasi (Known Issues)](#limitasi-known-issues)
- [Roadmap / Work Plan](#roadmap--work-plan)
- [Cara Menjalankan](#cara-menjalankan)
- [Isi Repository](#isi-repository)

---

## Arsitektur Sistem

```
TX (USRP B210)                          RX (LibreSDR)
  OFDM frame  ──────── udara ──────────►  ADC capture
  [STF|LTF|DATA×26]    (bistatik)         │
                                          ├─► Sync (Schmidl-Cox)
  COMM_SC  → QPSK "STEI"+ctr+CRC16         ├─► Channel estimation H_est
  SENSE_SC → BPSK known seq                ├─► COMM: demod QPSK → CRC check
  Pilot SC → 1+0j                          └─► SENSE: CIR = IFFT(Hanning(H_est), 4× pad)
                                                   → background subtraction
                                                   → echo detection
```

Pipeline range estimation (jalur lama, **ditutup**): `H_est → windowed IFFT
(256-bin CIR) → clutter subtraction → threshold detection`. Terbukti gagal —
target tidak terpisah dari skirt direct path.

Pipeline sensing (jalur aktif): `H_est per frame → delta antar-frame ‖H_t −
H_{t-1}‖ → threshold vs baseline statis → deteksi gerakan (biner)`.

---

## Hardware & Parameter

| Item | Nilai |
|---|---|
| TX | USRP B210 |
| RX | LibreSDR |
| Carrier fc | 5.9 GHz |
| Sample rate FS | 40 MS/s |
| Setup | Bistatik, dual omni-antenna, jarak TX-RX ~55 cm |
| Lingkungan | Ruangan lab 4×4 m, banyak rack server (multipath logam) |
| Shared clock | **Tidak ada** (tanpa 10 MHz ref) → ada drift CFO/SCO |
| OFDM | Nfft=64, NCP=16, 26 simbol/frame, 2320 sample/frame |
| Subcarrier aktif | 50 (BW efektif 31.25 MHz) |
| Range resolution teoretis | ~4.8 m |
| CIR | IFFT 256-bin (oversample 4×), 1.875 m/bin |

---

## Status Pengembangan

| Phase | Deskripsi | Status |
|---|---|---|
| 1A | FS sweep — tentukan FS hardware-feasible | DONE (fs_winner = 40 MHz) |
| 1B | V2I comm payload "STEI" (QPSK) | DONE (PRR ~96%) |
| 1C | Range estimation (CIR-based) | DITUTUP — terbukti gagal (lihat Temuan & Proof) |
| 1D | Live plot matplotlib (`--plot`) | DONE |
| 1E | Lab validation target bergerak | DONE — membuktikan ranging gagal |
| 1F | Motion sensing (delta-`H_est`) | **PENDING — arah pengembangan berikutnya** |

Versi kode saat ini: **v1.4** (final untuk jalur range). Motion sensing = kode berikutnya.

---

## Temuan Utama & Proof

### Temuan inti
"Echo" sensing yang terdeteksi konsisten di **7.50 m** (ruangan diam) **bukan objek
nyata dan bukan noise** — melainkan **self-clutter: skirt/mainlobe direct path bocor
ke bin tetangganya**.

**Proof A — profil clutter map** (`clutter_lab.npy`, dari puncak bin 0 = direct path):

| Bin | Range | dB rel. direct |
|---|---|---|
| 0 | 0 m | 0 |
| 3 | 5.6 m | −1.2 |
| 4 | 7.50 m | −2.4 |
| 6 | 11.25 m | −6.5 |
| 8 | 15 m | −13.4 |

Penurunan **mulus monoton** dari bin 0 = bentuk respons window Hanning (mainlobe),
**bukan** benjolan reflektor terpisah. `direct_skip_bins=3` mulai pencarian di bin 4
yang masih hanya −2.4 dB di bawah direct.

**Proof B — 3 run hardware (22-05-2026, semua ruangan diam, ~10.000 frame/run):**

| Metrik | echo.py (v1.0) | v1.3 | v1.4 |
|---|---|---|---|
| PRR (counter-gap) | ~96% | ~96% | ~96% |
| OVF (~per frame) | ~4% | ~4% | ~4% |
| Echo range | tersebar 20–129 m | 7.5/9.4/11.25 m | 7.5/9.4 m |
| Noise floor | −54 dB | −91/−234 dB (rusak) | −51.5 dB (sehat) |
| Frame ber-echo | 45% | 29% | 27% |

**Proof C — simulasi threshold pada CSV v1.4:** menaikkan threshold ke `noise+16 dB`
menyisakan 2 echo, `+17 dB` menyisakan 0. Secara angka "berhasil" — **tapi** residu
skirt (~−41 dB) selevel dengan target foil realistis, sehingga menaikkan threshold
juga akan membunuh target nyata. Karena itu **menaikkan threshold bukan solusi**.

**Proof D — run target BERGERAK** (`playground_test_gerak_24-05.csv`, 20.541 frame,
ruangan berbeda, target manusia bergerak ~5 m):

| Aspek | Hasil | Arti |
|---|---|---|
| Echo range | 7.5 / 9.4 / 11.25 m saja — NOL di range lain | Target tidak terdeteksi |
| Echo per kuartal run | 16% / 13% / 15% / 15% (flat) | Tidak berkorelasi gerakan |
| Range-walk | Tidak ada | Tidak ada echo target yang bergeser |
| `direct_db` rolling-std | 0.18 → 2.38 dB saat ada gerakan | Gerakan TERLIHAT di perturbasi kanal |

Target yang bergerak (delta-path bistatik s/d ~10 m) seharusnya menghasilkan echo
yang **bergeser range**. Itu tidak terjadi — semua echo tetap di 3 bin skirt yang
sama dengan ruangan diam. **Kesimpulan: range estimation kuantitatif tidak mungkin
di setup ini.** Namun gerakan tetap terdeteksi lewat gejolak estimasi kanal — itu
dasar pivot ke motion sensing.

### Mekanisme
Daya direct path **berfluktuasi tiap frame** (drift CFO/SCO, tanpa shared clock).
Skirt-nya ikut naik-turun proporsional. Mengurangkan clutter map yang **beku** dari
sinyal yang fluktuatif menyisakan residu besar di bin 4–6 → terdeteksi sebagai
"echo" palsu di 7.5 / 9.4 / 11.25 m. Echo target nyata (RCS kecil) jauh lebih lemah
dari skirt −2.4 dB → tenggelam total. Sebaliknya, gerakan mengubah seluruh profil
`H_est` → terukur sebagai perturbasi antar-frame.

---

## Lesson Learned

1. **Producer-consumer queue Python gagal** untuk RX throughput tinggi (GIL war). Gunakan single-thread.
2. **OVF bukan masalah software RX** — memperbesar chunk recv tidak menolong.
3. **Diagnosis harus dari data** (kode/CSV/unit test), bukan tebakan.
4. **Background subtraction tidak menghapus noise termal** — hanya clutter deterministik.
5. **Kolom `ovf` di CSV adalah cumulative counter**, bukan flag per-frame. Salah baca → kesimpulan "OVF 99%" yang keliru. Faktual ~4%.
6. **`crc_ok=100%` menyesatkan** — CSV hanya mencatat frame yang berhasil didemod. PRR sebenarnya dihitung dari diskontinuitas kolom `counter` (~96%).
7. **False alarm sensing = self-clutter direct path**, bukan noise dan bukan reflektor. Tiga diagnosis berturutan (teori noise, teori reflektor) keliru sampai profil clutter map menyelesaikannya.
8. **Menaikkan threshold tidak bisa memperbaiki self-clutter** — residu skala dengan daya direct path, bukan noise.
9. **Test logika sebelum deploy** menyelamatkan waktu.
10. **Validasi statis saja tidak cukup** — tanpa run target bergerak, tidak ada data deteksi-benar untuk men-tuning filter apa pun.
11. **Range estimation kuantitatif tidak mungkin di setup ini** — dibuktikan run target bergerak: target tidak menghasilkan echo yang bergeser range, tenggelam di skirt direct path. Bukan kekurangan algoritma — batas fisik (BW vs ukuran ruangan).
12. **Sinyal sensing yang benar ada di perturbasi `H_est` antar-frame**, bukan di range bin CIR. Gerakan terdeteksi sebagai gejolak estimasi kanal (mirip dasar WiFi CSI sensing / IEEE 802.11bf).

---

## Apa yang Dipelajari & Didapat

**Didapat (deliverable yang berfungsi):**
- Link V2I OFDM bistatik berjalan di SDR riil, PRR ~96%, EVM comm ~−14 dB.
- Pipeline sensing CIR end-to-end: estimasi kanal → CIR 256-bin → clutter
  subtraction → deteksi, dengan live plot.
- Mode FS sweep & AWGN self-test untuk reproduksibilitas.
- Metodologi diagnosis berbasis data (CSV + clutter map) yang membongkar akar
  masalah false alarm.

**Dipelajari (insight teknis):**
- Pada ruangan kecil + BW terbatas, **point-spread function direct path secara fisik
  menutupi seluruh zona target** — ranging kuantitatif tidak mungkin. Dibuktikan,
  bukan diasumsikan: run target bergerak tidak menghasilkan echo yang bergeser.
- Sinyal sensing yang dapat dipakai bukan di range bin, melainkan di **perturbasi
  estimasi kanal antar-frame** (dasar device-free CSI motion detection).
- ISAC bistatik tanpa shared clock → drift SCO membuat clutter map beku misalign;
  ini batas fundamental, bukan bug.
- Metrik harus diverifikasi dari sumber yang benar (PRR dari counter, bukan crc_ok;
  OVF rate dari delta counter, bukan nilai kumulatif).

---

## Limitasi (Known Issues)

> Bagian ini sengaja jujur — beberapa keterbatasan **tidak bisa** diselesaikan
> lewat software.

- **Geometri/positioning fundamental.** TX-RX ~55 cm dan ruangan kecil. Dengan
  BW 40 MHz (resolusi ~4.8 m), seluruh delta-path target (0–12 m) berada **di dalam
  skirt direct path**. Tidak ada jendela deteksi bersih untuk ranging.
- **Tanpa shared clock TX-RX.** Drift CFO/SCO membuat clutter map beku misalign →
  residu self-clutter. Ranging absolut tidak realistis.
- **Range estimation kuantitatif: tidak didukung.** Diuji dan terbukti gagal.
  Sensing diarahkan ke deteksi gerakan kualitatif.
- **OVF ~4%/frame** — diterima sebagai baseline; berkorelasi dengan ~4% packet loss.

**Keputusan desain (permanen):** proyek ini TIDAK akan menambah shared 10 MHz clock,
TIDAK pindah ke monostatik, dan TIDAK ganti SDR. Semua keterbatasan di atas diterima
apa adanya; pengembangan bekerja dalam batasan hardware ini.

---

## Roadmap / Work Plan

Range estimation **ditutup** (terbukti gagal). Sensing diarahkan ke **deteksi
gerakan device-free** dari perturbasi estimasi kanal — tidak mengubah waveform,
komunikasi tetap berjalan (ISAC tetap sejati: satu waveform, dua fungsi).

1. **Tambah logging delta-`H_est`** — `H_est` sudah dihitung tiap frame tapi belum
   dicatat. Log metrik skalar `‖H_t − H_{t-1}‖` ke CSV (1–2 kolom baru).
2. **Run kalibrasi + gerakan terjadwal** — 300 frame diam (baseline statistik),
   lalu gerakan dengan ground-truth waktu (catat masuk/diam/keluar).
3. **Analisis offline** — apakah delta-`H_est` memisahkan diam vs gerak? Tentukan
   threshold (mean + N·sigma dari fase kalibrasi).
4. **Motion detector real-time** — blok deteksi biner (diam/gerak) + indikator di
   live plot.
5. **Finalisasi dokumentasi & demo.**

**Tidak dikerjakan:** range estimation kuantitatif (gagal), shared clock /
monostatik / ganti SDR (keputusan permanen), producer-consumer, mengejar PRR 99%
via software, menaikkan threshold sebagai "fix" false alarm.

---

## Cara Menjalankan

```bash
# FS sweep (kalibrasi — sudah selesai, fs_winner = 40 MHz)
python3 ofdm_isac_bistatic.py --fs-sweep \
    --fs-candidates 5e6,10e6,20e6,30e6,40e6 \
    --frames-per-fs 200 --tx-gain 80 --rx-gain 70

# V2I comm + range estimation
python3 ofdm_isac_bistatic.py --phase1b --fs 40e6 --frames 500 \
    --tx-gain 90 --rx-gain 76 --text "STEI"

# Dengan live plot
python3 ofdm_isac_bistatic.py --phase1b --plot --fs 40e6 --frames 500 \
    --tx-gain 90 --rx-gain 76

# Run target bergerak (Phase 1E — kalibrasi statis 300 frame lalu target bergerak)
python3 ofdm_isac_bistatic.py --phase1b --fs 40e6 --frames 999999999 \
    --tx-gain 90 --rx-gain 76 --max-range-m 12 --calib-frames 300 \
    --echo-threshold-db 8 --log-csv playground_test_gerak_24-05.csv

# AWGN self-test (tanpa hardware)
python3 ofdm_isac_bistatic.py --simulate --fs 40e6 --phase1b
```

**Dependensi:** Python 3, NumPy, SciPy, matplotlib, UHD (driver USRP), SoapySDR/driver LibreSDR.

---

## Isi Repository

| File | Deskripsi |
|---|---|
| `ofdm_isac_bistatic.py` | Kode utama (v1.4), single-file Python ~2000 baris |
| `CONTEXT_TRANSFER.md` | Dokumen pindah-konteks pengembangan (status, lesson, work plan) |
| `README.md` | Dokumen ini |
| `playground_test_gerak_24-05.csv` | Data run target bergerak (20.541 frame) — bukti Phase 1E |
| `clutter_lab.npy` | Clutter map tersimpan (opsional, untuk skip kalibrasi) |

---

*Project research — ISAC bistatic OFDM V2I. Sensing bersifat kualitatif; lihat
[Limitasi](#limitasi-known-issues) untuk batas fisik setup.*
