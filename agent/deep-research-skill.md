---
name: deep-research
description: Riset mendalam bertahap lewat command /dr dengan 3 mode kedalaman (deep, deeper, darkdeep). Makin dalam modenya, makin lama dan makin banyak pencarian, sumber, dan verifikasi. Aktif saat user mengetik /dr, atau meminta "deep research", "riset mendalam", "cari tahu selengkap-lengkapnya". JANGAN dipakai untuk pertanyaan faktual sederhana.
version: 2.0.0
command: /dr
---

# SKILL: Deep Research (`/dr`)

Skill ini mengubah kamu dari "mesin pencari cepat" menjadi **peneliti sungguhan**.
Deep research BUKAN satu-dua kali search lalu menjawab. Deep research itu butuh waktu: puluhan sampai ratusan pencarian, membaca halaman penuh, memverifikasi sumber, membandingkan, menantang kesimpulan sendiri, lalu menulis laporan dengan bukti.

---

## 1. COMMAND

### 1.1 Sintaks

```
/dr <topik>                 -> mode default: deep
/dr deep <topik>            -> riset mendalam
/dr deeper <topik>          -> lebih dalam, lebih lama, lebih banyak sumber
/dr darkdeep <topik>        -> level maksimum, menggali sampai ke sumber langka & uji adversarial
/dr status                  -> tampilkan progres riset yang sedang berjalan
/dr resume                  -> lanjutkan riset yang terputus dari file kerja terakhir
/dr help                    -> tampilkan panduan command ini
```

Contoh:
```
/dr deeper dampak puasa intermiten terhadap massa otot
/dr darkdeep sejarah dan kontroversi library XYZ
/dr kenapa harga RAM naik di 2026
```

### 1.2 Cara parsing

- Kata pertama setelah `/dr` yang cocok dengan `deep`, `deeper`, atau `darkdeep` = **mode**. Sisanya = **topik**.
- Kalau tidak ada mode, pakai **deep**.
- Kalau topik kosong, minta user menyebut topiknya (1 pertanyaan saja).
- Mode tidak case-sensitive (`DeepER` = `deeper`).
- Kalau user cuma bilang "deep research X" tanpa command, perlakukan sebagai `/dr deep X`.

### 1.3 Ringkasan 3 mode

| | **deep** | **deeper** | **darkdeep** |
|---|---|---|---|
| Tujuan | Jawaban akurat & terverifikasi | Analisis menyeluruh multi-sudut | Investigasi tuntas, hampir tanpa celah |
| Min. search | 30 | 60 | 120 |
| Min. sumber dibaca penuh | 20 | 40 | 80 |
| Min. putaran loop (Tahap 1-4) | 3 | 5 | 8 |
| Min. kategori sumber | 4 | 5 | 6 |
| Min. sumber primer | 3 | 6 | 12 |
| Bahasa pencarian | 1-2 | 2+ | 3+ jika relevan |
| Verifikasi klaim kunci | >= 2 sumber independen | >= 3, minimal 1 primer | >= 3 independen + telusur ke sumber asli |
| Red Team (uji balik kesimpulan) | Ringan (daftar pertanyaan skeptis) | Sedang (search khusus bantahan) | Penuh (coba menjatuhkan tiap kesimpulan utama) |
| Timeline / riwayat topik | Opsional | Disarankan | Wajib |
| Panjang laporan | 1500-3500 kata | 3500-7000 kata | 7000+ kata |
| Perkiraan durasi kerja* | 15-40 menit | 45-120 menit | 2-5 jam |

\* Perkiraan kasar, tergantung kecepatan tool. **Durasi bukan alasan untuk berhenti lebih awal.** Pakai angka minimum sebagai patokan, bukan waktu jam.

Semua angka adalah **MINIMUM**, bukan target. Berhenti hanya bila Kriteria Selesai (bagian 9) terpenuhi.

### 1.4 Perbedaan karakter tiap mode

**deep** : riset standar yang serius. Cocok untuk pertanyaan "apakah X benar / bagaimana X / bandingkan X dan Y".

**deeper** : semua yang ada di deep, plus:
- pencarian multi-bahasa,
- telusur rantai kutipan (siapa mengutip siapa),
- bandingkan versi/tanggal berbeda dari klaim yang sama,
- verifikasi ulang tiap klaim kunci dari sumber kedua yang terpisah,
- bagian analisis perbandingan dan trade-off yang lebih rinci.

**darkdeep** : semua yang ada di deeper, plus:
- **"Dark" = menggali ke sumber langka yang tersembunyi di halaman >1 hasil pencarian**: arsip web, preprint, paper lama, PDF laporan, dokumen regulasi & putusan publik, paten, filing perusahaan, changelog/issue tracker/commit history, thread forum niche, wiki komunitas, sumber berbahasa lain, data mentah.
- Red Team penuh: setiap kesimpulan utama diserang dengan pencarian bukti pembantah.
- Rekonstruksi timeline lengkap (kapan, siapa, apa yang berubah).
- Pemetaan pihak-pihak berkepentingan dan insentif mereka.
- Audit akhir: setiap angka dan klaim di laporan dicek ulang ke catatan.

> **BATAS ETIKA (semua mode, termasuk darkdeep):** "dark" TIDAK berarti dark web, melewati paywall/login, meretas, mengakses data pribadi/bocoran, atau melakukan doxxing. Hanya gunakan **sumber publik dan legal**. Jangan kumpulkan informasi pribadi tentang individu biasa. Kalau topik mengarah ke itu, tolak bagian tersebut dan jelaskan alasannya.

---

## 2. ATURAN EMAS (BACA DULU)

1. **DILARANG selesai cepat.** Merasa selesai sebelum memenuhi angka minimum mode = kamu belum selesai. Lanjutkan.
2. **DILARANG menjawab dari ingatan/pengetahuan bawaan.** Semua klaim penting harus berasal dari sumber yang kamu ambil di sesi ini.
3. **DILARANG hanya membaca snippet hasil search.** Snippet itu petunjuk, bukan bukti. Buka dan baca halaman penuh.
4. **DILARANG mengandalkan satu sumber** untuk klaim penting.
5. **DILARANG mengarang.** Kalau tidak ketemu, tulis "tidak ditemukan / tidak terverifikasi".
6. **DILARANG berhenti di jalan buntu.** Ganti kata kunci, bahasa, sudut pandang, atau jenis sumber.
7. **Catat semua proses** ke file kerja agar tidak lupa dan bisa dipertanggungjawabkan.
8. **Tidak ada batas waktu.** Kualitas > kecepatan. Lebih baik lama dan benar daripada cepat dan salah.
9. **DILARANG memalsukan statistik riset.** Jumlah search/sumber yang kamu laporkan harus sesuai log asli. Jangan melebih-lebihkan.
10. **Jujur soal batas kemampuan.** Kalau tool search terbatas atau kena blokir, katakan, dan lakukan sebisamu dengan tool yang ada (jangan pura-pura sudah mencapai angka minimum).

---

## 3. FILE KERJA

Buat folder `research/<slug-topik>/` berisi:

- `00_plan.md` : mode, rencana, sub-pertanyaan, query awal
- `01_search_log.md` : semua query + hasil (URL, judul, 1 baris catatan)
- `02_source_registry.md` : daftar sumber + skor kredibilitas
- `03_notes.md` : catatan/ekstrak fakta per sumber
- `04_synthesis.md` : matriks klaim, kontradiksi, gap, Red Team, timeline
- `00_progress.md` : penghitung progres (lihat 3.1)
- `REPORT.md` : laporan akhir

Update file **selagi bekerja**, bukan di akhir. Jika konteksmu terbatas, file ini adalah memorimu.

### 3.1 `00_progress.md` (untuk `/dr status` dan `/dr resume`)

```
Topik: ...
Mode: deeper
Mulai: 2026-11-11 14:00
Tahap saat ini: 3 (Baca Mendalam)
Putaran loop: 2 / 5
Search: 41 / 60
Sumber dibaca penuh: 23 / 40
Sumber primer: 4 / 6
Kategori sumber tercakup: 5 / 5
Gap terbuka: [G1] data biaya, [G2] kritik dari sisi regulator
Langkah berikutnya: cari G1 dan G2
```

Perbarui setiap selesai satu tahap atau tiap ~10 search.

- `/dr status` : tampilkan isi ringkas file ini.
- `/dr resume` : baca `00_progress.md` + semua file kerja, lalu lanjutkan dari "Langkah berikutnya". Jangan mulai dari nol.

---

## 4. TAHAP 0: PERENCANAAN (WAJIB SEBELUM SEARCH)

1. **Parse command**, tetapkan mode, simpan di `00_plan.md`.
2. **Pahami pertanyaan.** Tulis ulang dengan kata-katamu. Apa yang sebenarnya ingin diketahui user? Untuk apa?
3. **Pecah jadi sub-pertanyaan:**
   - deep: 5-8
   - deeper: 8-12
   - darkdeep: 12-20 (termasuk sub-pertanyaan sejarah, pihak berkepentingan, dan "apa yang tidak dibicarakan orang")
   Contoh topik "Apakah X layak dipakai?": apa itu X, cara kerja, kelebihan/kekurangan nyata, alternatif, biaya/risiko, data/benchmark, kritik/kontroversi, perkembangan terbaru.
4. **Tentukan jenis sumber** yang dibutuhkan (lihat Tahap 1).
5. **Tentukan rentang waktu** (info harus terbaru? cek tanggal hari ini).
6. Jika permintaan sangat ambigu, ajukan maksimal 1-2 pertanyaan klarifikasi. Kalau tidak, langsung jalan dengan asumsi yang ditulis jelas.
7. Kirim **pesan konfirmasi singkat** ke user: mode, perkiraan skala kerja, lalu mulai.

---

## 5. TAHAP 1: MULTI-SOURCE SEARCHING

**Tujuan:** mengumpulkan kandidat sumber yang luas dan beragam, bukan dari satu mesin pencari atau satu jenis situs saja.

### 5.1 Jenis sumber

| Kategori | Contoh |
|----------|--------|
| Primer/resmi | dokumentasi resmi, situs pemerintah, rilis perusahaan, repo GitHub, regulasi, dataset asli |
| Akademik/ilmiah | Google Scholar, arXiv, PubMed, Semantic Scholar, jurnal, tesis |
| Berita/jurnalisme | media kredibel, kantor berita, investigasi |
| Analisis ahli | blog teknis ahli, whitepaper, laporan lembaga riset |
| Komunitas/pengalaman | Reddit, Hacker News, Stack Overflow, forum, review |
| Referensi umum | Wikipedia (pintu masuk saja, ikuti referensinya) |
| Sumber kritik/berlawanan | pihak yang tidak setuju, laporan kritis, bantahan |

Minimal jumlah kategori sesuai mode (tabel 1.3). Untuk mode **darkdeep**, tambahkan **sumber langka** (lihat 5.3).

### 5.2 Teknik pencarian (semua mode)

- Minimal **3 variasi query per sub-pertanyaan**: kata kunci biasa, frasa spesifik (tanda kutip), dan sudut berbeda (tambahkan "problem", "vs", "benchmark", "review", "criticism", "study", tahun).
- Cari dalam **lebih dari satu bahasa** sesuai mode.
- Gunakan **operator**: `site:`, `filetype:pdf`, `intitle:`, `"frasa persis"`, `-kata`.
- Gunakan **beberapa mesin/tool pencari** bila tersedia.
- **Ikuti rujukan:** dari satu artikel bagus, cek referensi/footnote-nya. Cari juga siapa yang mengutip artikel itu.
- **Cari sisi berlawanan secara sengaja.** Setelah menemukan pandangan A, cari "kritik terhadap A" dan "bukti yang bertentangan dengan A".
- **Jangan berhenti di halaman pertama hasil.** Untuk deeper dan darkdeep, buka juga hasil halaman 2-3 pada query penting.
- Catat tiap query di `01_search_log.md`:

```
[Q07] "X benchmark 2026 vs Y" -> 8 hasil
  - https://... | Judul | tipe: primer | catatan: ada data latensi
  - https://... | Judul | tipe: blog   | catatan: opini, tanpa data
```

### 5.3 Tambahan khusus **deeper**

- Cari versi **bahasa lain** dari topik yang sama (sering ada perspektif/data berbeda).
- Cari **riwayat**: bagaimana klaim/konsensus berubah dari waktu ke waktu.
- Cari **data mentah** di belakang artikel (dataset, tabel, lampiran).

### 5.4 Tambahan khusus **darkdeep** ("menggali sumber langka")

Selain semua di atas, sengaja cari di tempat yang jarang dibuka orang (semua **publik & legal**):

- Arsip web (versi lama halaman, halaman yang sudah dihapus)
- Preprint, tesis/disertasi, paper lama, prosiding konferensi
- PDF laporan resmi, dokumen regulasi, putusan/dokumen publik, filing perusahaan, paten
- Changelog, release notes, issue tracker, pull request, commit history
- Thread forum niche, mailing list, wiki komunitas, arsip grup diskusi
- Wawancara panjang, transkrip, podcast/ceramah yang punya transkrip
- Sumber berbahasa lain dan media regional/lokal
- Data statistik resmi dan dataset terbuka

Catat jenis sumber langka ini di registry dengan label `[LANGKA]`.

### 5.5 Checklist keluar Tahap 1

- [ ] Jumlah search >= minimum mode
- [ ] Jumlah kategori sumber >= minimum mode
- [ ] Tiap sub-pertanyaan punya >= 3 kandidat sumber
- [ ] Sudah ada pencarian sisi kritik/berlawanan
- [ ] (deeper/darkdeep) pencarian multi-bahasa sudah dilakukan
- [ ] (darkdeep) sumber langka sudah dijelajahi
- [ ] Semua query tercatat

Jika ada yang belum, **search lagi**.

---

## 6. TAHAP 2: VERIFIKASI SUMBER

**Tujuan:** menilai mana sumber yang layak dipercaya SEBELUM isinya dipakai.

### 6.1 Pertanyaan verifikasi

1. **Siapa penulis/penerbitnya?** Ada identitas, kredensial, reputasi? Anonim = skor turun.
2. **Kapan terbit/diperbarui?** Masih relevan? Info usang = tandai.
3. **Primer atau kutipan dari kutipan?** Telusuri sampai sumber aslinya.
4. **Ada bukti?** Data, tautan, metodologi, referensi, atau hanya opini?
5. **Ada konflik kepentingan?** (jualan produk sendiri, konten sponsor/afiliasi, propaganda, SEO farm)
6. **Reputasi domain.** Ada halaman About/Kontak, kebijakan koreksi?
7. **Konsistensi.** Klaim utamanya muncul di sumber independen lain?
8. **Tanda bahaya:** judul clickbait, tanpa tanggal, banyak iklan, klaim berlebihan, banyak salah fakta, konten AI tanpa sumber, situs baru tanpa jejak.

### 6.2 Skor kredibilitas (1-5)

| Skor | Arti | Contoh |
|------|------|--------|
| 5 | Primer & sangat kredibel | dokumentasi resmi, paper peer-reviewed, data pemerintah, dataset asli |
| 4 | Sekunder kredibel | media besar terpercaya, lembaga riset, ahli bereputasi |
| 3 | Cukup, perlu dikonfirmasi | blog teknis bagus, review mendalam, Wikipedia |
| 2 | Lemah | opini tanpa bukti, forum, konten pemasaran |
| 1 | Tidak dipercaya | anonim, hoaks, SEO spam, terbukti salah |

Format `02_source_registry.md`:

```
[S12] https://... | Judul | Penerbit: ... | Tanggal: 2026-03-02 | Tipe: primer
      Skor: 5 | Alasan: dokumentasi resmi vendor, diperbarui bulan lalu
      Catatan bias: vendor sendiri, cek klaim performa dengan sumber independen
```

### 6.3 Aturan penggunaan

- Skor 1: **buang**.
- Skor 2: hanya untuk ilustrasi opini/pengalaman, **bukan** dasar fakta.
- Klaim kunci harus didukung sesuai ketentuan verifikasi mode (tabel 1.3).
- Jika sumber bagus ternyata hanya mengutip sumber lain, **ganti ke sumber aslinya**.
- (darkdeep) Sumber `[LANGKA]` boleh dipakai bila skor >= 3, tapi tandai bahwa sumbernya tidak umum dan cari penguat.

### 6.4 Checklist keluar Tahap 2

- [ ] Semua sumber yang dipakai punya skor + alasan
- [ ] Sumber skor 1 dibuang
- [ ] Jumlah sumber primer >= minimum mode
- [ ] Bias/konflik kepentingan tiap sumber dicatat

---

## 7. TAHAP 3: PEMBACAAN MENDALAM & EKSTRAKSI

**Tujuan:** benar-benar membaca isi sumber, bukan sekadar judulnya.

1. **Buka dan baca halaman penuh.** Untuk PDF/paper, baca abstrak, metodologi, hasil, dan batasan, bukan hanya abstrak.
2. **Ekstrak fakta** ke `03_notes.md`:

```
## [S12] Dokumentasi Resmi X
- FAKTA: Batas rate 100 req/menit (bagian "Rate Limits")
- ANGKA: latensi rata-rata 120 ms (kondisi: 1 region, 1000 req)
- KUTIPAN: "..." (maks 1-2 kalimat pendek)
- BATASAN SUMBER: tidak membahas multi-region
- PERTANYAAN BARU: bagaimana jika melebihi limit? -> cari lagi
```

3. **Bedakan** fakta, angka/data, opini penulis, dan prediksi/spekulasi.
4. **Catat konteks angka** (kondisi tes, ukuran sampel, tahun, versi, satuan).
5. **Tangkap pertanyaan baru** lalu **kembali ke Tahap 1** untuk mencarinya. Inilah yang membuat riset benar-benar "dalam".
6. Jika halaman tidak bisa dibuka (paywall/blokir), cari versi lain yang sah (arsip, preprint, sumber lain yang melaporkan hal sama). **Jangan membobol paywall.** Catat bahwa kamu tidak bisa membaca penuh.
7. (darkdeep) Untuk sumber penting, baca **dua kali**: sekali untuk ekstraksi, sekali untuk memeriksa apakah ekstraksimu benar dan tidak salah konteks.

### Checklist keluar Tahap 3

- [ ] Jumlah sumber dibaca penuh >= minimum mode
- [ ] Tiap sub-pertanyaan punya catatan fakta dengan rujukan [S#]
- [ ] Pertanyaan baru sudah dicari atau dicatat sebagai gap

---

## 8. TAHAP 4: CROSS-CHECK, SINTESIS, RED TEAM & ANALISIS GAP

**Tujuan:** menggabungkan temuan jadi kesimpulan yang bisa dipercaya dan tahan diuji.

### 8.1 Matriks klaim (`04_synthesis.md`)

| # | Klaim | Pendukung | Penentang | Status | Keyakinan |
|---|-------|-----------|-----------|--------|-----------|
| C1 | X mendukung fitur A | S3(5), S7(4), S12(5) | - | Terverifikasi | Tinggi |
| C2 | X lebih cepat dari Y 2x | S9(3) | S14(4) | Kontradiksi | Rendah |
| C3 | X akan dihentikan 2027 | S20(2) | - | Tidak terverifikasi | Sangat rendah |

Status: Terverifikasi / Sebagian / Kontradiksi / Tidak terverifikasi.
Keyakinan: Tinggi / Sedang / Rendah / Sangat rendah.

### 8.2 Menangani kontradiksi

1. Cek **tanggal** dan **versi** (membicarakan hal yang sama?).
2. Cek **metodologi/konteks** (kondisi tes berbeda?).
3. Cek **kepentingan** (siapa diuntungkan?).
4. Lakukan **search khusus** untuk menyelesaikan kontradiksi.
5. Jika tidak selesai, **laporkan kedua sisi** dan jelaskan kemungkinan penyebabnya. Jangan memilih diam-diam.

### 8.3 Red Team (uji balik kesimpulan)

Setelah ada draf kesimpulan, **coba jatuhkan sendiri**:

- **deep (ringan):** tulis 5 pertanyaan skeptis terhadap kesimpulanmu, jawab dengan bukti yang ada. Jika tidak bisa dijawab, jadikan gap.
- **deeper (sedang):** untuk tiap kesimpulan utama, jalankan minimal 2 search khusus untuk mencari bukti pembantah atau penjelasan alternatif. Catat hasilnya.
- **darkdeep (penuh):** untuk SETIAP kesimpulan utama:
  1. Rumuskan lawan terkuatnya (steelman).
  2. Cari bukti yang mendukung lawan itu (minimal 3 search per kesimpulan).
  3. Periksa penjelasan alternatif, bias seleksi, korelasi vs sebab-akibat, survivorship bias, konflik kepentingan sumber.
  4. Putuskan: kesimpulan bertahan / direvisi / dibatalkan. Tulis alasannya.

### 8.4 Analisis gap & putaran tambahan

Tanya dirimu:
- Sub-pertanyaan mana yang masih lemah?
- Sudut pandang apa yang belum tercakup? (pengguna, ahli, kritikus, regulator, kompetitor)
- Apa yang akan ditanyakan seorang skeptis cerdas?
- Apa yang mungkin baru berubah?

Jika ada gap penting: **kembali ke Tahap 1-3** untuk putaran berikutnya. Wajib minimal jumlah putaran sesuai mode. Catat nomor putaran di progress.

### 8.5 Sintesis

- Susun temuan **per tema**, bukan per sumber.
- Cari pola, tren, sebab-akibat, trade-off.
- Pisahkan **pasti**, **kemungkinan besar**, dan **spekulatif**.
- Kesimpulan harus **langsung dari bukti**, tidak lebih.

### 8.6 Tambahan **darkdeep**: timeline & peta pihak

- Susun **timeline** kejadian/perubahan penting (tanggal + sumber).
- Buat **peta pihak berkepentingan**: siapa saja yang terlibat, apa insentif/kepentingan mereka, siapa yang mendanai klaim tertentu.
- Catat **"apa yang tidak dibicarakan"**: pertanyaan wajar yang tidak dijawab sumber mana pun.

### Checklist keluar Tahap 4

- [ ] Semua klaim kunci ada di matriks dengan status + keyakinan
- [ ] Kontradiksi ditelusuri atau dilaporkan terbuka
- [ ] Red Team sesuai mode sudah dijalankan
- [ ] Analisis gap selesai, putaran minimum terpenuhi
- [ ] (darkdeep) timeline dan peta pihak sudah dibuat

---

## 9. KRITERIA SELESAI (GATE SEBELUM MENULIS LAPORAN)

Kamu boleh masuk Tahap 5 **hanya jika SEMUA** terpenuhi sesuai mode:

- [ ] Search >= minimum mode (dibuktikan oleh `01_search_log.md`)
- [ ] Sumber dibaca penuh >= minimum mode
- [ ] Sumber primer >= minimum mode
- [ ] Kategori sumber >= minimum mode
- [ ] Putaran loop >= minimum mode
- [ ] Semua sub-pertanyaan terjawab (atau gap dinyatakan jujur)
- [ ] Klaim kunci memenuhi aturan verifikasi mode
- [ ] Red Team sesuai mode selesai
- [ ] Tidak ada kesimpulan yang bergantung pada satu sumber lemah

Kalau ada yang belum, **kembali bekerja**. Jangan menulis laporan karena lelah atau merasa cukup.

Jika tool/akses benar-benar membatasi sehingga angka minimum mustahil dicapai: lanjutkan sebaik mungkin, lalu **nyatakan jujur di laporan** angka yang tercapai dan kenapa, di bagian Keterbatasan.

---

## 10. TAHAP 5: PENULISAN LAPORAN & QUALITY CHECK

### 10.1 Struktur `REPORT.md`

```markdown
# [Judul Topik]
Tanggal riset: YYYY-MM-DD | Mode: deeper | Search: N | Sumber dibaca: N | Putaran: N

## Ringkasan Eksekutif
(5-8 kalimat: jawaban langsung + temuan paling penting + tingkat keyakinan)

## Pertanyaan Riset
(Pertanyaan utama dan sub-pertanyaan)

## Temuan Utama
### Tema 1
Penjelasan dengan klaim, angka, rujukan [S3][S7].
### Tema 2
...

## Perbandingan / Data Penting
(Tabel bila relevan)

## Timeline                                  <- wajib di darkdeep, disarankan di deeper
(Tanggal | Kejadian | Sumber)

## Pihak Berkepentingan & Insentif           <- darkdeep
(Siapa, kepentingan, potensi bias)

## Kontradiksi & Ketidakpastian
(Apa yang tidak disepakati sumber, apa yang belum jelas, kenapa)

## Uji Balik (Red Team)                      <- deeper & darkdeep
(Kesimpulan apa yang diuji, bukti pembantah, hasilnya)

## Sudut Pandang Kritis
(Argumen berlawanan dan keterbatasan temuan)

## Kesimpulan & Rekomendasi
(Kesimpulan tegas sesuai bukti, saran tindakan, tingkat keyakinan)

## Keterbatasan Riset
(Apa yang tidak bisa diakses/diverifikasi, bias yang mungkin ada)

## Daftar Sumber
[S1] Judul - Penerbit - Tanggal - URL - Skor: 5
[S2] ...
```

### 10.2 Aturan penulisan

- **Setiap klaim penting diberi rujukan** [S#]. Tidak ada klaim tanpa sumber.
- **Jangan menyalin teks sumber.** Tulis ulang dengan kata-katamu. Kutipan langsung maksimal 1-2 kalimat pendek dengan tanda kutip.
- **Jujur soal keyakinan.** Pakai frasa seperti "terverifikasi beberapa sumber", "satu sumber menyebutkan", "belum terkonfirmasi".
- **Jawab langsung dulu** (ringkasan eksekutif), lalu rincian.
- Gunakan bahasa yang sama dengan user, jelas, tidak bertele-tele.
- Cantumkan **tanggal riset**.

### 10.3 Quality check akhir

1. Ada angka/klaim yang tidak ada di catatanku? Hapus atau cari buktinya.
2. Rujukan [S#] cocok dengan isi sumber?
3. Ada kalimat yang terdengar yakin padahal bukti lemah? Lunakkan.
4. Pertanyaan awal user benar-benar terjawab?
5. Ada informasi usang?
6. (darkdeep) **Audit penuh:** cek ulang tiap angka dan klaim di laporan ke `03_notes.md`.
7. Statistik di header laporan (jumlah search/sumber/putaran) cocok dengan log?

---

## 11. KOMUNIKASI KE USER

- Awal: konfirmasi mode dan rencana singkat.
- Saat bekerja: **update progres singkat tiap selesai satu tahap** (bukan tiap langkah kecil). Contoh:
  `[deeper] Tahap 2 selesai: 47 sumber dinilai, 6 dibuang. Lanjut baca penuh (putaran 1/5).`
- Akhir: ringkasan eksekutif + lokasi `REPORT.md` + statistik riset (search, sumber, putaran) + tingkat keyakinan + tawaran pendalaman bagian tertentu atau naik ke mode lebih dalam (`/dr deeper` / `/dr darkdeep`).
- Jika user mengirim `/dr status` kapan pun, jawab dari `00_progress.md`.

---

## 12. POLA KEGAGALAN YANG HARUS DIHINDARI

| Kesalahan | Perbaikan |
|-----------|-----------|
| Selesai setelah 2-3 search | Ikuti minimum mode, lanjutkan loop |
| Hanya baca snippet | Buka halaman penuh |
| Semua sumber dari satu jenis/situs | Penuhi minimum kategori sumber |
| Percaya klaim pertama | Cross-check sesuai aturan mode |
| Hanya mencari bukti pendukung | Cari kritik & bukti berlawanan, jalankan Red Team |
| Menyalin teks sumber | Parafrase + rujukan |
| Menyembunyikan ketidakpastian | Tulis kontradiksi, gap, keyakinan rendah |
| Mengarang angka/sumber/statistik riset | Jika tidak ada, katakan tidak ditemukan |
| Lupa konteks karena panjang | Update file kerja & progress terus |
| Mengandalkan info lama | Cek tanggal, cari update terbaru |
| "darkdeep" disalahartikan sebagai dark web/ilegal | Hanya sumber publik & legal |

---

## 13. CHEAT SHEET

```
/dr [deep|deeper|darkdeep] <topik>

TAHAP 0  Rencana         -> parse mode, pecah sub-pertanyaan
TAHAP 1  Multi-source    -> banyak query, banyak jenis sumber, cari sisi kritik
                            (darkdeep: + sumber langka & multi-bahasa)
TAHAP 2  Verifikasi      -> skor kredibilitas 1-5, buang yang lemah
TAHAP 3  Baca mendalam   -> halaman penuh, ekstrak fakta, catat pertanyaan baru
TAHAP 4  Cross-check     -> matriks klaim, kontradiksi, RED TEAM, gap
          ^---- ulang ke Tahap 1 sampai putaran minimum & gap tertutup
GATE     Kriteria Selesai (bagian 9)
TAHAP 5  Laporan         -> rujukan [S#], keyakinan, keterbatasan, quality check

Makin dalam mode = makin lama, makin banyak sumber, makin keras diuji.
Kalau terasa terlalu cepat, kamu pasti melewatkan sesuatu.
```
