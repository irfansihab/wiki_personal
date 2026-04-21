# Wiki Operations Log

Append-only record of all changes to the wiki. Format: date — source — what changed.

---

## 2026-04-21 — Initial setup & PTBA Q1 2025 ingest

**Sumber**: `Raw/20250430203550-2025-04-30ptba_laporan_keuangan_triwulan203535.pdf` (135 halaman, Laporan Keuangan Konsolidasian Interim PT Bukit Asam Tbk per 31 Maret 2025)

**Perubahan**:

### Setup
- Updated `CLAUDE.md` dari template "Japan trip" menjadi template "Investment Analysis & Knowledge Archive"
- Memory system: profile user (auditor/analyst Indonesia), preferensi depth, project context vault

### Page yang dibuat (28 page)

**Sumber & company:**
1. `ptba-q1-2025.md` — Source summary, highlights, daftar CALK
2. `ptba.md` — Profil perusahaan
3. `mind-id.md` — Holding parent
4. `entitas-anak-ptba.md` — 16 entitas anak
5. `tata-kelola-ptba.md` — Komisaris, Direksi, Komite Audit

**Laporan keuangan:**
6. `laporan-posisi-keuangan-q1-2025.md` — Neraca dengan rasio
7. `laporan-laba-rugi-q1-2025.md` — P&L dengan margin analysis
8. `laporan-arus-kas-q1-2025.md` — CFO sehat, FCF positif
9. `laporan-perubahan-ekuitas-q1-2025.md` — Mutasi ekuitas

**CALK pos aset:**
10. `kas-dan-setara-kas-ptba.md`
11. `piutang-usaha-ptba.md`
12. `aset-keuangan-fvoci-ptba.md`
13. `persediaan-ptba.md`
14. `properti-penambangan-ptba.md`
15. `aset-tetap-ptba.md`
16. `goodwill-ptba.md`

**CALK pos liabilitas & ekuitas:**
17. `utang-usaha-ptba.md` (termasuk akrual & ST liab)
18. `perpajakan-ptba.md`
19. `provisi-reklamasi-tambang-ptba.md`
20. `liabilitas-imbalan-pascakerja-ptba.md`
21. `pinjaman-bank-ptba.md`
22. `liabilitas-sewa-ptba.md`
23. `modal-saham-ptba.md`
24. `dividen-ptba.md`

**CALK lainnya:**
25. `pendapatan-ptba.md`
26. `beban-pokok-pendapatan-ptba.md`
27. `perjanjian-jual-beli-batubara-ptba.md`
28. `dmo-batubara.md`
29. `regulasi-pertambangan-batubara.md`
30. `pihak-berelasi-ptba.md`
31. `informasi-segmen-ptba.md`
32. `kebijakan-akuntansi-ptba.md`
33. `manajemen-risiko-keuangan-ptba.md`
34. `risiko-mata-uang-ptba.md`

**Ventura bersama (sub-page):**
35. `investasi-ventura-bersama.md`
36. `hbap.md`
37. `bpi.md`

**Pihak berelasi (sub-page):**
38. `pln-grup.md`
39. `kai.md`
40. `pertamina.md`

**Sintesis:**
41. `analisis-investasi-ptba-q1-2025.md` — SWOT, rasio, watch list

**Operasi:**
42. `index.md` — TOC
43. `log.md` — file ini

### Insight kunci

- **Laba bersih Q1 2025 turun -50,6% YoY** (Rp 397M vs Rp 803M) — kompresi margin dari lonjakan beban BBM (+170%) dan jasa penambangan (+26%)
- **CFO membaik dramatis** +341% YoY dari working capital release
- **Balance sheet sehat**: net cash Rp 3,62T, DER 0,83x
- **Konsentrasi pelanggan PLN Group 29%** (turun dari 36%)
- **Visibilitas pendapatan jangka panjang** hingga 2048 (kontrak HBAP)
- **Aging piutang memburuk**: overdue >90 hari naik +105% QoQ
- **Restitusi PPN tertumpuk Rp 4,00T** — cash trap struktural
- **Direktur Keuangan kosong** — diisi Plt. (rangkap dengan SDM)

### Catatan teknis

- Folder casing: `Raw/` dan `Wiki/` (capitalised) — beda dari template CLAUDE.md awal yang lowercase. CLAUDE.md sudah disesuaikan.
- Bahasa wiki: Indonesia (sesuai user preference).
- Working file `.ptba_q1_2025_text.txt` (extract teks PDF) disimpan di root vault sebagai cache. **Bukan** di `Raw/` (karena Raw/ immutable).

---

## 2026-04-21 (sesi kedua) — Ingest 4 laporan tambahan PTBA

**Sumber baru ke Raw/**:
1. `1758472051536-cffc1466-b409-4d95-ad23-d440868a73cb.pdf` — PTBA FY2024 audited (141 hal.)
2. `1760502333719-65335a0f-bd5f-47b3-8835-ff418fbcd133.pdf` — PTBA H1 2025 interim (138 hal.)
3. `1761813036351-8cfc72df-d1e5-4bba-94ec-3bce72dafe30.pdf` — PTBA 9M 2025 interim (137 hal.)
4. `1774971772491-73e3ba96-4961-49ff-b08d-34765081e10a.pdf` — PTBA FY2025 audited (168 hal., KAP Purwanto Susanti dan Surja)

**Page baru dibuat (6)**:
- `ptba-fy2024.md` — source summary FY2024 audited
- `ptba-h1-2025.md` — source summary H1 2025
- `ptba-9m-2025.md` — source summary 9M 2025
- `ptba-fy2025.md` — source summary FY2025 audited (utama)
- `ptba-trend-2023-2025.md` — analisis tren multi-periode
- `analisis-investasi-ptba-fy2025.md` — investment thesis berbasis FY2025

**Page existing diupdate (8)**:
- `ptba.md` — perubahan nama jadi "PT Bukit Asam (Persero) Tbk", snapshot FY2025
- `tata-kelola-ptba.md` — perombakan Komisaris (Bambang Ismawan jadi Komut), Direktur Operasi (Ilham Yacob), Komite Audit
- `hbap.md` — COD penuh sejak 7 Okt 2023, P&L FY2025
- `dividen-ptba.md` — TB24 (Rp 332/lembar, Rp 3,83T, payout 75%); proyeksi TB25
- `pinjaman-bank-ptba.md` — refinancing besar: BNI lunas → BRI ST Rp 1,95T (7,15%) + sindikasi LT BARU Rp 1,29T (Mandiri/BRI/BNI, JIBOR + Margin floating, jatuh tempo 2030)
- `entitas-anak-ptba.md` — tambahan PT Bumi Sawindo Permai (perkebunan sawit)
- `pendapatan-ptba.md` — full year FY2025 + tabel multi-period
- `beban-pokok-pendapatan-ptba.md` — full year FY2025: BBM +80%, KAI -14%
- `index.md` — TOC update dengan source baru

**Insight kunci sesi 2**:

1. **FY2025 audited (KAP Purwanto Susanti dan Surja, opini tanpa modifikasian)** — Key Audit Matter: pengakuan pendapatan
2. **Pendapatan FY2025 essentially flat** Rp 42,65T (-0,3%) tapi laba bersih turun -42% jadi Rp 2,93T (EPS Rp 254/lembar)
3. **Q4 2025 = recovery story**: gross margin lompat dari 12% (Q3) ke 24% (Q4) — possible bottom of cycle
4. **Tata kelola berubah total**: Komisaris Utama baru (Bambang Ismawan), Direktur Operasi baru (Ilham Yacob), Komite Audit dirombak
5. **Perubahan nama perusahaan**: "PT Bukit Asam Tbk" → "PT Bukit Asam (Persero) Tbk" via Akta Notaris 14 Jan 2026, efektif 13 Feb 2026
6. **Pinjaman LT pertama PTBA**: sindikasi Mandiri/BRI/BNI Rp 1,29T (plafond Rp 3,56T), jatuh tempo 12 Nov 2030, JIBOR + Margin floating, **negative pledge**
7. **Restitusi PPN cair Rp 2,12T** sepanjang 2025 (vs Rp 257M FY2024) → cash unleashed
8. **CapEx melonjak 2,8x** (Rp 1,23T → Rp 3,51T) — TLS Keramasan, Banko Tengah, Kawasan Industri Tanjung Enim
9. **Konflik geopolitik Timur Tengah** akhir Februari 2026 = subsequent event yang diungkap auditor
10. **Dividen TB24 Rp 332/lembar (Rp 3,83T)** dengan payout 75% — proyeksi TB25 ~Rp 191/lembar
11. **HBAP COD penuh sejak 7 Oktober 2023** — sebelumnya hanya backfeeding Mei 2023
12. **PT Bumi Sawindo Permai (BSP)** muncul eksplisit di FY2025 — perkebunan sawit di Tanjung Agung, Sumsel
13. **Standar PSAK baru efektif 2026 & 2027**: PSAK 109/107 amendments, PSAK 118 (mengganti PSAK 201)

### Catatan teknis sesi 2

- Cache extract teks 4 PDF disimpan di `H:/My Drive/vault/irfan/.cache/` (FY2024_audited.txt, H1_2025.txt, 9M_2025.txt, FY2025_audited.txt) — bukan di Raw/.
- Format angka FY2025 audited menggunakan separator titik (e.g. `42.651.724`) berbeda dengan interim yang pakai koma — konversi dilakukan saat write ke wiki.
- Note numbering FY2025 berbeda dari interim (e.g. JV adalah Note 9 di FY2025 vs Note 10 di interim).

---

