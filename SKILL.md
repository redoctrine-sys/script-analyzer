---
name: script-analyzer
description: >-
  Bedah NASKAH (berkas teks/markdown: naskah format produksi kami, naskah
  pihak lain, atau transkrip polos) menjadi laporan analisis presisi
  berlapis: angka dasar terukur dari alat, klasifikasi sumbu
  JENIS/MODE/REGISTER sebagaimana teramati di teks, struktur & beat
  berkerangka bernama, pola hook & CTA, dialog & suara, audit klaim,
  skor 8 dimensi berbasis bukti, dan rekomendasi yang
  menunjuk baris/bab — dengan kutipan verbatim dan label bukti di
  setiap klaim. Padanan video-analyzer untuk masukan berupa teks:
  video-analyzer membedah video jadi, skill ini membedah naskahnya.
  Mengkonsumsi naskah_cek.py milik script-forge sebagai alat ukur
  (lint/ukur/kontras), bukan menggantikannya. Use when the user says
  "analisis naskah ini", "bedah naskah", "script analyzer",
  "bedah transkrip ini", "pelajari naskah acuan", "cek naskah ini
  sebelum produksi", "bandingkan dua naskah ini", or pastes a script
  and wants to understand how it is built or whether it holds up.
  BUKAN untuk menulis naskah (itu script-forge) dan bukan untuk
  QC video jadi (itu video-qa).
---

# Script Analyzer (Script Analyzer)

Naskah masuk, laporan bedah keluar. Skill ini adalah padanan
**video-analyzer** untuk masukan berupa teks: video-analyzer membedah
video jadi lewat frame dan transkrip; skill ini membedah naskah atau
transkrip itu sendiri — sebelum diproduksi (naskah kami, sebagai cek
pra-produksi) atau sesudahnya (naskah/transkrip pihak lain, sebagai
bahan belajar pola).

Bahan yang disintesis, masing-masing ditulis ulang dengan kata
sendiri dan disesuaikan ke medium teks:

1. **Aturan presisi video-analyzer** — klaim menunjuk bukti, angka
   dari alat bukan kesan, label bukti di setiap klaim, celah
   dinyatakan terbuka. Di sini buktinya adalah **baris dan bab**,
   bukan timestamp dan frame.
2. **Tradisi analisis berlapis A1** (storyline · naskah · dialog ·
   voice/audio · art/visual, 1 file per objek) — diwarisi sebagai
   kebiasaan membedah per lapis dengan label bukti; di skill ini
   lapisnya disusun ulang untuk objek teks (lihat Format laporan).
3. **Tiga sumbu script-forge** — JENIS · MODE TUTUR · REGISTER
   dan metrik kontras K1–K8: di skill penulis sumbu itu *keputusan*;
   di sini sumbu itu *hasil amatan* — analis membaca apa yang
   sebenarnya dilakukan teks, lalu membandingkannya dengan yang
   dideklarasikan header (bila ada).
4. **Taksonomi hook & CTA** dari `references/pola-hook-cta.md`
   video-analyzer — diadaptasi ke teks di
   `references/taksonomi-hook-naskah.md`.
5. **Tiga donor script-analyzer open-source (DISERAP 2026-12-02,
   semua MIT):**
   - **plot-screenplay-structure-analyzer** (repo
     `dungnotnull/plot-screenplay-structure-analyzer-agent-skill`,
     MIT) — arsitektur empat langkah: pilih kerangka bernama →
     petakan beat ke teks aktual → skor multi-dimensi berbasis
     bukti → roadmap perbaikan berurutan effort/impact, dengan
     gerbang "tidak ada skor tanpa bukti" dan pas devil's-advocate
     sebelum laporan keluar.
   - **story-systems-template** (`bybren-llc/story-systems-template`,
     MIT) — anatomi unit cerita dan pertanyaan inti "apa yang
     berubah?" dari sub-skill *scene-analysis*, serta 12 pertanyaan
     evaluasi dari *story-check*.
   - **socratic-story-cartographer**
     (`OakcoderX/awesome-agent-skills`, MIT) — metode falsifikasi
     diagnosis: diagnosis tandingan, uji falsifikasi +
     counterfactual, jangkar bukti berlapis, cek ulang buta.

   Metode ketiganya ditulis ulang dengan kata sendiri dan
   disesuaikan ke naskah narasi kita (dokumenter & stickman, satuan
   bab/baris — bukan screenplay halaman): kerangka, beat, rubrik
   skor, dan story-check di `references/kerangka-beat-skor.md`;
   falsifikasi di `references/audit-klaim.md`.

Prinsipnya satu kalimat, sama dengan video-analyzer: **klaim tanpa
bukti yang bisa ditunjuk bukan analisis — itu karangan.**

---

## Batas tegas (jangan tertukar)

| Skill | Objek | Pertanyaan yang dijawab |
|---|---|---|
| **script-analyzer** (ini) | Berkas naskah / transkrip | "Bagaimana naskah ini dibangun, dan apakah ia menepati aturannya sendiri?" |
| **script-forge** | — (menulis) | "Tulis naskah baru dari riset." Analis tidak menulis ulang naskah; rekomendasi ≠ revisi. |
| **naskah_cek.py** | Berkas naskah format kami | Alat UKUR (lint/ukur/kontras). Skill ini *menafsirkan* hasil ukurnya + membaca struktur; tidak menduplikasi hitungannya. |
| **video-analyzer** | Video jadi (URL/file) | Bila objeknya video, pakai itu. Bila yang tersedia hanya transkripnya, pakai skill ini dan nyatakan di Basis bukti bahwa objeknya teks transkrip, bukan video. |
| **video-qa** | Video produksi sendiri | QC rilis; analis naskah berhenti di teks. |

Dua mode pemakaian, dicatat di kepala laporan:

- **Pra-produksi (naskah kami):** cek sebelum gerbang persetujuan /
  sebelum produksi — apakah angka, sumbu, struktur, dan audit
  faktanya beres. Temuan analis adalah *bahan* gerbang, bukan
  pengganti verdict user (di script-forge §7.4 verdict user tetap
  kunci terakhir).
- **Belajar pola (naskah pihak lain):** bedah untuk golden rules /
  bahan recreate. Klaim faktual di dalamnya **diinventaris, bukan
  diverifikasi** (lihat lapis (6)).

---

## Aturan presisi (KERAS — tidak bisa ditawar)

1. **Setiap klaim menunjuk baris/bab.** Klaim tentang isi, struktur,
   atau gaya wajib menyebut rujukannya: ID baris (`S07`, `D02`), nomor
   bab, atau rentang baris. Klaim tanpa rujukan dianggap belum
   ditulis.
2. **Kutipan verbatim persis.** Yang dikutip harus sama huruf dengan
   berkas sumber, termasuk ejaan dan tanda bacanya. Dilarang
   memparafrase lalu membungkusnya sebagai kutipan. Kutipan panjang
   dipotong dengan "…" dan potongannya terlihat.
3. **Angka hanya dari alat.** Total kata, kata/kalimat, K1–K8,
   hitungan kemunculan kata/frasa, estimasi durasi — semua dari
   `naskah_cek.py` atau hitungan skrip yang disebut namanya. Angka
   dari "kesan membaca" dilarang. Bila sebuah angka tidak bisa
   dihitung (mis. metrik K tanpa tag), tulis **tidak terukur** dan
   alasannya — jangan diganti taksiran.
4. **Label bukti di setiap klaim faktual tentang naskah:**

   | Label | Arti |
   |---|---|
   | `[TERBUKTI-TEKS]` | Ada di teks naskah; kutip baris/babnya |
   | `[INFERENSI]` | Simpulan dari pola teks — nyatakan pola pendukungnya |
   | `[TIDAK TERBACA]` | Bagian rusak/tak lengkap/tak bisa diparse — isinya TIDAK ditebak |

   Label video-analyzer (`[TERBUKTI-FRAME]`, `[TERBUKTI-AUDIO]`,
   dst.) **tidak dipakai** di sini: analis naskah tidak punya frame
   dan tidak punya audio. Kualitas VO aktual, timing nyata, dan
   visual jadi berada di luar jangkauan teks — tempatnya di Celah,
   bukan di klaim.
5. **Jangan mengarang konteks di luar berkas.** Biografi penulis,
   performa kanal, niat penulis, keadaan produksi — tidak ditulis
   kecuali ada di berkas yang diberikan (header, lembar fakta
   pendamping, catatan terlampir). Yang tidak ada di berkas = tidak
   ada di laporan, atau masuk Celah sebagai "tidak tersedia".
6. **Header adalah klaim, bukan bukti.** Bila naskah mendeklarasikan
   JENIS/MODE/REGISTER di header, analis memeriksa teksnya sendiri;
   kesesuaian dan penyimpangan dilaporkan apa adanya di lapis (2).
7. **Keterbatasan dibuka di depan.** Setiap laporan membuka dengan
   basis bukti + batasannya (format sumber, kelengkapan, ada/tidak
   lembar fakta, metrik yang tidak terukur). Pembaca harus tahu
   seberapa kuat laporan ini sebelum membaca isinya.

---

## Masukan yang diterima

| Bentuk masukan | Yang bisa diukur penuh | Yang terbatas |
|---|---|---|
| **Naskah format kami** (header + tabel baris bertag + naskah bersih TTS) | Semua: lint/ukur/kontras jalan; K1–K8 tersedia; audit ID fakta bisa dihitung | — |
| **Naskah format kami tanpa tag / tanpa naskah bersih** | Kata, kalimat, atribusi, dialog (bebas-tag) | K1/K2/K5/K6 bergantung tag → tidak terukur; lint memberi tahu bagian bersih yang hilang |
| **Naskah pihak lain terstruktur** (ada bab/adegan, penanda penutur) | Hitungan skrip dasar; struktur & dialog dibaca manual bertanda baris | K-metrik tidak ada; penomoran baris dibuat analis (lihat Tahap 0) |
| **Transkrip polos** (teks mengalir, boleh bertimestamp) | Kata, WPM tersirat bila ada durasi/timestamp, hitungan frasa | Bab/baris tidak ada → analis memberi penomoran segmen sendiri dan menyatakannya; register/dialog dibaca dari teks |

Untuk dua bentuk terakhir, analis **membuat penomoran rujukan
sendiri** (segmen bernomor per paragraf/blok timestamp) dan
menyatakannya di Basis bukti — rujukan laporan menunjuk penomoran
itu, bukan nomor karangan yang menyamar sebagai struktur asli.

---

## Pipeline

### Tahap 0 — Intake & inventaris berkas

- Catat: path/sumber naskah, formatnya (dari tabel di atas), bahasa,
  ada/tidaknya **lembar fakta pendamping** (untuk naskah FAKTA kami)
  atau story bible (fiksi), dan mode pemakaian (pra-produksi /
  belajar pola).
- Baca header deklarasi bila ada (JENIS/MODE/REGISTER/status) —
  simpan sebagai *klaim yang akan diperiksa*, bukan sebagai fakta.
- Bila naskah belum berpenomoran baris yang bisa dirujuk, buat
  penomoran segmen sekarang; jangan menulis analisis dulu.

### Tahap 1 — Ukur (alat dulu, baca kemudian)

Untuk naskah format kami, jalankan alat milik script-forge apa adanya (skill ini tidak menulis ulang
hitungannya):

**Prasyarat keras:** script-forge harus terpasang. Alat ukur
(`scripts/naskah_cek.py`) dan pita K1–K8 (`references/mode-tutur.md`
§4) keduanya milik script-forge; tanpa instalasinya, jalur "naskah
format kami" di Tahap 1 ini **tidak berjalan** — yang tersisa hanya
jalur hitung sekali pakai untuk naskah pihak lain/transkrip polos di
bawah. `<script-forge>` di perintah berikut = folder instalasi
script-forge:

```
python3 -I <script-forge>/scripts/naskah_cek.py lint    <naskah.md> --bahasa id|en
python3 -I <script-forge>/scripts/naskah_cek.py ukur    <naskah.md> --bahasa id|en --tempo 2.3|2.5 [--mode DOKUMENTER|DRAMATIS]
python3 -I <script-forge>/scripts/naskah_cek.py kontras <A.md> <B.md> --bahasa id|en   # bila ada dua versi
```

- Tempo estimasi durasi: **ID 2,3 kata/dtk**, **EN 2,5 kata/dtk**
  (sama dengan acuan script-forge §3.1; EN bertanda [T] di
  sana dan tetap [T] di sini). `ukur` sudah menghitung durasi bicara
  + jeda tertulis + napas antar bab — pakai keluaran itu, jangan
  hitung ulang dengan cara lain.
- Pita K1–K8 dan ambang kontras: `references/mode-tutur.md` §4 di
  script-forge adalah satu-satunya rujukan; jangan menyalin
  pitanya ke laporan sebagai milik skill ini — rujuk dan terapkan.
- Untuk naskah tanpa tabel format kami (pihak lain / transkrip
  polos): hitung dengan skrip sekali pakai yang ditulis analis
  (Python stdlib: total kata, kalimat, kata/kalimat, fragmen ≤4
  kata %, hitungan frasa kunci) dan **sebutkan cara hitungnya** di
  laporan. Metrik yang mensyaratkan tag penulis (K1, K2, K5, K6)
  dinyatakan tidak terukur.

### Tahap 2 — Klasifikasi sumbu teramati

Baca teksnya, bukan headernya. Untuk tiap sumbu: putusan teramati +
bukti baris + perbandingan dengan deklarasi header (sesuai /
menyimpang / tidak dideklarasikan). Detail per sumbu di lapis (2)
Format laporan.

### Tahap 3 — Baca berlapis

Tulis lapis (3)–(6) dari pembacaan yang dirujuk per baris/bab:
struktur & beat, hook & pola, dialog & suara, audit klaim. Audit
klaim mengikuti `references/audit-klaim.md` — mode inventaris untuk
naskah pihak lain, mode cek silang bila lembar fakta pendamping
tersedia. Khusus lapis (3): pilih kerangka struktur bernama lebih
dulu (`references/kerangka-beat-skor.md`), petakan beat-nya ke teks
aktual, dan jawab "apa yang berubah?" untuk tiap bab sebelum
menulis kurva tekanan.

### Tahap 4 — Laporan

- **1 file per naskah**: `analisis-naskah-<slug>.md`.
- Struktur mengikuti Format laporan di bawah. Akhiri dengan Temuan
  & rekomendasi, Celah, dan Daftar sumber (berkas yang dibaca).
- Sebelum ditutup, lapis (7) dilengkapi skor 8 dimensi +
  story-check 12 (`references/kerangka-beat-skor.md`), dan temuan
  utama melewati pas falsifikasi (`references/audit-klaim.md`).
- Verifikasi file tertulis di disk (ukuran/jumlah kata) sebelum
  mengklaim selesai.

### Mode batch & profil penulis

- Banyak naskah: tetap 1 file per naskah; jangan menggabung bedah
  beberapa naskah jadi satu file ringkasan — ringkasan tanpa bedah
  per naskah adalah katalog, bukan analisis (pelajaran batch 1 A1:
  lapis yang belum berbasis bedah isi wajib dinyatakan begitu).
- **Profil penulis/kanal:** bila ≥3 naskah dari sumber yang sama
  sudah dianalisis, distilasi satu file profil per sumber: kategori
  hook langganan + madlibnya, register & diksi khas, angka ritme
  khas (kata/kalimat, fragmen %, estimasi tempo), pola struktur bab,
  mekanik CTA langganan, pola maksim. Segarkan tiap +5 naskah;
  analisis berikutnya mencatat yang mengikuti vs menyimpang dari
  profil.

---

## Format laporan

```markdown
# Analisis Naskah — <judul / slug> (<sumber: kanal / produksi sendiri / lainnya>)

- **Naskah:** <judul> — <sumber>
- **Berkas:** <path / asal berkas> — <N kata terukur>
- **Tanggal analisis:** <tanggal>
- **Mode pemakaian:** pra-produksi | belajar pola
- **Sifat:** MURNI ANALISA (kecuali user minta lain)

## (0) Basis bukti & cara baca
## (1) Angka dasar (terukur)
## (2) Klasifikasi sumbu — teramati vs dideklarasikan
## (3) Struktur & beat
## (4) Hook & pola
## (5) Dialog & suara
## (6) Audit klaim
## (7) Temuan & rekomendasi
## Celah & yang tidak bisa diputuskan dari teks
## Daftar sumber
```

### Isi tiap lapis

**(0) Basis bukti & cara baca.** Bentuk masukan (dari tabel Masukan);
kelengkapan berkas (header ada/tidak, tabel baris ada/tidak, naskah
bersih ada/tidak); lembar fakta pendamping ada/tidak dan statusnya;
penomoran rujukan yang dipakai (ID asli `S/D` atau segmen buatan
analis); alat yang dijalankan + keluarannya disimpan di mana; metrik
yang **tidak terukur** dan alasannya; batasan lain (mis. transkrip
hasil ASR pihak lain — kesalahan dengar di dalamnya bukan kesalahan
naskahnya, dan analis tidak bisa membedakannya dari teks saja:
nyatakan itu).

**(1) Angka dasar (terukur).** Semua dari Tahap 1, sumber hitung
disebut per kelompok angka:

- Total kata; jumlah kalimat; kata/kalimat; fragmen ≤4 kata (%);
  baris >25 kata (daftar ID-nya).
- Estimasi durasi: durasi bicara + jeda tertulis + napas antar bab =
  total (dari `ukur`), pada tempo yang disebut; deviasi dari durasi
  target header bila dideklarasikan.
- Jumlah bab; jumlah baris narasi `S` vs dialog `D`; distribusi kata
  per bab (bab terpanjang/terpendek ditunjuk).
- K1–K8 bila tag tersedia: K1 kala-kini %, K2 adegan %, K3 cold open,
  K4 atribusi/100 kata, K5 cliffhanger, K6 penjelas %, K7 baris
  dialog, (K8 hanya untuk kontras dua versi).
- Metrik bebas-tag pendamping: sensorik/100 kata, tahun/tanggal per
  100 kata (keduanya leksikon [T] dari alat — labeli begitu).
- Hasil lint diringkas per kategori (jumlah temuan + contoh baris),
  sebagai bahan keputusan manusia — lint bukan vonis.
- **Banding pita acuan [T]** (perbaikan C8, 2026-12-03) — opsional; **wajib dalam mode
  banding**. Bila `pita-acuan-<kanal>.json` ada (format: video-analyzer
  §Mode banding), tampilkan per metrik: nilai naskah · rentang acuan ·
  selisih, untuk kata/kalimat, fragmen ≤4 kata %, target WPM, jarak
  re-hook maks (`jarak_loop_maks`), atribusi/100 kata. Berlabel [T]
  selama acuan <3 video; tanpa berkas: tulis "TIDAK ADA DATA acuan".

**(2) Klasifikasi sumbu — teramati vs dideklarasikan.** Tiga baris
putusan, masing-masing: *teramati* (dengan bukti) vs *dideklarasikan*
(dengan kutipan header) vs status (sesuai / menyimpang / tak
dideklarasikan):

- **JENIS.** Bukti teks: nama/tempat nyata yang bisa dikenali,
  atribusi sumber di dalam kalimat, disclaimer fiksi ada/tidak,
  rumusan berjarak untuk klaim satu sumber. Naskah yang menyajikan
  orang nyata tanpa satu pun penanda sumber teramati sebagai FAKTA
  tanpa pagar — temuan, bukan tebakan niat.
- **MODE TUTUR** (hanya FAKTA). Dari pita K1–K8 (lapis 1) + enam
  keputusan struktural yang terbaca: bentuk hook (pertanyaan vs
  cold open), urutan (kronologis-kontekstual vs adegan), unit bab
  (tema/waktu vs adegan), perlakuan kutipan (dibaca narator vs
  dirender dialog), kait akhir bab (jembatan vs cliffhanger),
  eksposisi (berhenti-menjelaskan vs dijahit). Satu-dua metrik di
  luar pita belum tentu mengganti mode — laporkan sebagai
  penyimpangan terukur dengan besarnya.
- **REGISTER.** Bukti: kata ganti dominan (dihitung), kepadatan
  slang (contoh + hitungan kasar leksikon yang disebut), panjang
  kalimat terukur (dari lapis 1), pola pembuka. Register break
  ditunjuk barisnya bila ada; lebih dari satu break di luar puncak
  adalah temuan.

**(3) Struktur & beat.** Peta babak: per bab — rentang baris, satu
kalimat peristiwa/gagasan pokok, tekanan masuk→keluar (skala 1–5
*penilaian analis*, dilabeli `[INFERENSI]` dan konsisten antar bab).
Lalu:

- **Kerangka & peta beat:** satu kerangka struktur bernama dipilih
  dan dinyatakan di sini sebelum beat dibaca (cara memilih +
  kosakata beat per kerangka: `references/kerangka-beat-skor.md`).
  Tiap beat kerangka dipetakan ke baris/bab aktual dan ditandai
  *ada kuat / ada lemah / tidak ada*, masing-masing dengan bukti
  barisnya; beat yang tidak ada ditulis tidak ada, bukan diisi
  tafsir. Kerangka adalah alat baca, bukan vonis: yang dinilai
  adalah apakah naskah menepati janji strukturnya sendiri (lapis
  (2) dan (4)) — menyimpang dari kerangka fiksi bukan cacat dengan
  sendirinya pada naskah dokumenter.
- **Apa yang berubah? (per bab):** untuk tiap bab di peta babak,
  jawab satu kalimat — keadaan apa yang berbeda di akhir bab
  dibanding awalnya (informasi baru, posisi subjek, taruhan,
  meteran yang bergerak). Bab yang jawabannya "tidak ada yang
  berubah" ditunjuk sebagai temuan dengan isi babnya sebagai
  bukti — kandidat gabung/potong di lapis (7), bukan vonis analis.
- **Titik balik:** baris/bab tempat arah cerita berbalik; bisa lebih
  dari satu; buktikan dengan isi barisnya.
- **Kurva tekanan:** gambarkan dari peta babak (naik-turun per bab,
  posisi puncak, ada/tidak lembah dan beat bantal sesudah puncak).
- **Setup → payoff:** tabel dua arah — tiap payoff menunjuk baris
  setup-nya; **setup yatim** (ditanam, tak pernah dibayar) dan
  **payoff yatim** (muncul tanpa ditanam) didaftar terpisah; fakta/
  gagasan yatim (muncul sekali, tak terhubung ke rantai) juga.
- **Meteran:** ukuran yang berubah (hari, uang, jarak, hitungan)
  — ada/tidak; kemunculannya **dihitung** dan ditunjuk barisnya;
  meteran yang disebut <3 kali dinyatakan lemah sebagai meteran.
- **Objek loop:** objek/angka/frasa pembuka yang kembali di penutup
  — ada/tidak, dengan kutipan kedua ujungnya; ketiadaannya temuan
  yang sah, bukan kekurangan otomatis.

**(4) Hook & pola.** Mengikuti `references/taksonomi-hook-naskah.md`:

- **Jendela hook:** 15 detik pertama ≈ 35 kata ID / ±38 kata EN dari
  baris pertama. Kutip persis rentang itu.
- **Tiga lapis versi teks:** lisan (= teks baris-baris hook itu
  sendiri `[TERBUKTI-TEKS]`), teks layar (kartu/judul/disclaimer yang
  tertulis *di dalam naskah* untuk tampil di awal — ada/tidak),
  visual (niat visual baris pertama bila kolomnya ada; bila tidak
  ada kolom niat visual, tulis tidak tersedia — jangan mengarang
  gambar dari narasi). Nilai keselarasan ketiganya `[INFERENSI +
  bukti]`.
- **Kategori hook** dari taksonomi 7 (Authority / Question /
  Pattern Interrupt / Shock / Promise / Story Open / Curiosity
  Gap) — utama + pendamping bila ada, dengan bukti kutipan.
- **Janji & pembayarannya:** janji yang dibuat hook ditunjuk, dan
  baris tempat janji itu dibayar (atau temuan: tidak dibayar /
  dibayar sebagian). "Hook turun" diperiksa: baris dalam jendela
  30 detik (±70 kata) yang lebih datar dari baris pertama ditunjuk.
- **Madlib:** abstraksi hook jadi rangka berlubang yang bisa dipakai
  topik lain di niche yang sama; kalau hanya cocok untuk naskah itu
  sendiri, itu kutipan — tulis ulang.
- **Pattern interrupt tekstual:** inventaris patahan di tengah
  naskah (re-hook/pertanyaan sisipan, patahan bab, perubahan kala/
  POV sesaat, pengakuan langsung ke penonton) dengan rujukan
  baris/bab dan frekuensinya.
- **CTA:** isi ajakan persis (kutip), penempatan (baris/bab + awal/
  tengah/akhir — periksa tengah, bukan hanya penutup), mekanik
  (comment bait / link / DM trigger / follow hook / share bait /
  lead magnet / reciprocal offer), lead magnet bila ada, kekuatan
  (pasif/tegas/keras). **Ketiadaan CTA adalah temuan**
  `[TERBUKTI-TEKS]` (0 kemunculan, dihitung), bukan kekurangan.

**(5) Dialog & suara.** Untuk tiap penutur (narator diperlakukan
sebagai penutur juga):

- Register & diksi per penutur: kata ganti, kosakata domain khas
  (dihitung kemunculannya), panjang ucapan rata-rata; perbedaan
  antar penutur ditunjukkan dengan kutipan berdampingan — dua
  penutur yang berbunyi identik adalah temuan.
- **Maksim terverifikasi dua arah** (pelajaran A1/Bank Gaib): frasa
  yang diklaim atau terlihat seperti maksim khas **dikutip DAN
  dihitung kemunculannya** di seluruh naskah. Maksim dengan 0 hit
  adalah temuan ("diklaim menempel, tidak terbukti di teks"), bukan
  kegagalan analis.
- Nuansa per baris: dari catatan sutradara bila ada (kosakata
  dominan/bocor dibaca apa adanya); bila tidak ada catatan, analis
  boleh menandai nuansa terbaca sebagai `[INFERENSI]` per baris
  puncak saja — dilarang mengisi nuansa untuk semua baris dari
  tebakan.
- Penanda penutur & konsistensi: penutur yang berganti nama/penanda
  di tengah, baris dialog tanpa penutur, dan dialog yang sebenarnya
  kutipan terdokumentasi vs karangan — dibedakan sejauh teks
  memungkinkan (atribusi di sekitarnya), sisanya ke Celah.
- Yang TIDAK dinilai di sini: suara aktual, akting, pelafalan,
  mixing — belum ada audio pada tahap naskah. Tempatnya Celah.

**(6) Audit klaim.** Prosedur penuh: `references/audit-klaim.md`.
Dua mode:

- **Inventaris (naskah pihak lain / tanpa lembar fakta):** daftar
  klaim faktual yang *membutuhkan* sumber, dikelompokkan (angka &
  tanggal · nama & tempat · sebab-akibat · totalitas/negasi ·
  kutipan yang disajikan sebagai ucapan nyata), tiap klaim dirujuk
  barisnya dan dikutip. Analis **tidak** menyatakan klaim benar atau
  salah — verifikasi adalah pekerjaan riset (script-forge §2),
  bukan analisis. Yang dinilai analis: apakah naskah *menandai*
  sumbernya sendiri (atribusi, rumusan berjarak) atau menyajikan
  klaim telanjang.
- **Cek silang (naskah kami + lembar fakta tersedia):** cakupan ID
  fakta — % baris yang menunjuk ID lembar fakta (dihitung); daftar
  baris **tanpa fakta ID**; klaim totalitas/negasi dari hasil lint
  dicocokkan ke lembar; dramatisasi bertanda `rekon=` dihitung
  (% lapis 1–2 terhadap batas 15%); uji hapus-rekon dinyatakan
  lolos/gagal sejauh bisa dibaca dari teks.
- **Audit kebocoran teks penonton** (perbaikan C1/A2, 2026-12-03): kolom yang tampil ke
  penonton (kartu, label, keterangan, DISCLAIMER, judul bab,
  deskripsi, niat visual) di-grep terhadap pola kode internal
  (`S/D/F/KF/SH/C-nn`, `K1–K9`, `KONFLIK`/`celah`/`lembar fakta`/
  `rakitan`/`rekon`); satu hit = temuan merah lapis (6) dengan
  baris ditunjuk (langkah 7 cek silang, `references/audit-klaim.md`).
- **Pas falsifikasi (wajib, untuk temuan utama):** sebelum laporan
  ditutup, bacaan analis sendiri diserang — untuk tiap temuan
  utama (lapis (3), (6), (7)): rumuskan diagnosis tandingan yang
  juga cocok dengan bukti, cari baris yang akan membantahnya (uji
  falsifikasi), dan uji satu counterfactual struktural. Temuan
  yang gugur diturunkan menjadi hipotesis terbuka di Celah atau
  dibuang; yang bertahan dicatat bersama bukti serangannya.
  Prosedur penuh: `references/audit-klaim.md` bagian Pas
  falsifikasi.

**(7) Temuan & rekomendasi.** Kekuatan dulu, lalu kelemahan — tiap
butir menunjuk lapis + baris/bab buktinya. Rekomendasi berupa
gerakan konkret pada teks ("pindahkan baris S31–S33 sebelum S20 agar
payoff kursi terbayar", bukan "perbaiki struktur"). Pisahkan tegas:
temuan terukur (dari lapis 1/6) vs penilaian `[INFERENSI]`. Analis
tidak mengeksekusi rekomendasi — perbaikan adalah pekerjaan
script-forge / gerbang user.

- **Skor 8 dimensi (sub-bagian wajib):** premis & taruhan ·
  struktur & beat · kedalaman subjek/tokoh · eskalasi konflik &
  tekanan · pacing & momentum · integrasi tema · dialog & suara ·
  kewajiban jenis & mode — tiap dimensi diskor 0–100 dengan pita
  kualitatif dari `references/kerangka-beat-skor.md`. **Pita itu
  [T] — belum terkalibrasi** (belum ada korpus skor pembanding;
  skor tidak boleh dibandingkan antar-naskah seolah presisi).
  **Gerbang keras: skor tanpa kutipan bukti baris/bab dilarang
  diterbitkan**; dimensi yang buktinya tidak cukup berstatus
  "tidak diskor" + alasannya. Skor adalah ringkasan `[INFERENSI]`
  yang tertambat ke lapis (1)–(6), bukan keluaran alat.
- **Story-check 12 (daftar periksa penutup):** dua belas
  pertanyaan evaluasi (daftarnya di
  `references/kerangka-beat-skor.md`) dijawab singkat, tiap
  jawaban menunjuk lapis/baris buktinya; yang tidak bisa dijawab
  dari teks dijawab "tidak terputuskan dari teks" dan diteruskan
  ke Celah.
- **Urutan rekomendasi (effort/impact):** rekomendasi di atas
  diurutkan menang cepat → proyek besar → jangka panjang; tiap
  butir menyebut taksiran effort, dampak yang diharapkan, dan
  ukuran sukses yang bisa diperiksa pada draf atau produksi
  berikutnya.

**Celah & yang tidak bisa diputuskan dari teks.** Wajib ada, tidak
boleh kosong paksa: kualitas VO & akting aktual, timing & pacing
yang terasa saat ditonton, visual jadi vs niat visual, kebenaran
klaim pihak lain, kesalahan ASR pada transkrip masukan, apa pun yang
berkasnya tidak diberikan. Hipotesis yang gugur pada pas falsifikasi
(lapis (6)) dicatat di sini sebagai pertanyaan terbuka — tidak
dihapus dari catatan, tidak dinaikkan menjadi temuan. Celah yang
jujur adalah bagian dari presisi, bukan kelemahan laporan.

---

## Yang dilarang

1. Menulis naskah baru, merevisi baris, atau "memperbaiki sambil
   menganalisis" — analis melaporkan; penulisan milik
   script-forge dan gerbang user.
2. Angka tanpa alat: taksiran kata, durasi, atau frekuensi dari
   kesan membaca.
3. Memverifikasi (menyatakan benar/salah) klaim faktual naskah
   pihak lain dari pengetahuan sendiri — inventaris saja; verifikasi
   butuh sumber eksternal dan itu riset, bukan analisis.
4. Mengarang konteks di luar berkas: niat penulis, keadaan kanal,
   performa video, alasan sebuah pilihan dibuat.
5. Memakai label bukti video (`[TERBUKTI-FRAME]` dst.) atau menilai
   audio/visual dari teks.
6. Mengutip parafrase sebagai kutipan; memotong kutipan tanpa
   menandai potongannya.
7. Menyalin pita K1–K8 atau daftar lint sebagai milik skill ini —
   rujuk sumbernya (mode-tutur.md §4, naskah_cek.py), jangan
   duplikasi; bila pita di sana berubah, skill ini mengikutinya.
8. Menyatakan mode/register dari header tanpa memeriksa teks —
   header adalah klaim yang diperiksa, bukan jalan pintas.
9. Memberi skor dimensi tanpa kutipan bukti baris/bab, atau
   menyajikan pita skor [T] sebagai angka terkalibrasi/presisi.
10. Menjadikan kerangka struktur bernama (Save the Cat, Hero's
    Journey, dsb.) sebagai vonis lulus/gagal — kerangka adalah
    alat baca; standar akhirnya adalah janji naskah itu sendiri
    dan aturan jenis/modenya.
11. "Dalam pita mode" ditulis sebagai vonis mutu (perbaikan C8, 2026-12-03). Tulis "patuh
    mode" dan, bila ada, posisinya terhadap acuan (pita acuan [T]).

## Workflow ringkas

1. Intake: kenali bentuk masukan + mode pemakaian; baca header
   sebagai klaim; buat penomoran rujukan bila belum ada (Tahap 0).
2. Ukur dulu: jalankan lint/ukur(/kontras) atau hitungan skrip
   dasar; simpan keluarannya (Tahap 1).
3. Klasifikasi sumbu dari teks + angka, bandingkan ke deklarasi
   (Tahap 2).
4. Pilih kerangka struktur, petakan beat + jawab "apa yang
   berubah?" per bab, lalu baca berlapis (3)–(6) dengan rujukan
   baris/bab di setiap klaim; audit klaim sesuai modenya
   (Tahap 3).
5. Skor 8 dimensi + story-check 12 + pas falsifikasi, lalu tutup
   dengan (7), Celah, Daftar sumber; verifikasi berkas laporan
   tertulis di disk sebelum mengklaim selesai (Tahap 4).

## Hubungan dengan skill lain

- **script-forge** — pasangan dua arah
  dan **prasyarat instalasi** skill ini: ia
  MENULIS, skill ini MEMBEDAH. Keluarannya (`naskah_cek.py`,
  pita mode di `references/mode-tutur.md` §4, doktrin hook §4)
  adalah alat dan rujukan skill ini; temuan skill ini adalah bahan
  gerbang §7 naskah berikutnya — tetapi tidak menggantikan gerbang
  persetujuan user §7.4.
- **video-analyzer** — saudara medium: objeknya video jadi; aturan
  presisi dan taksonomi pola diwarisi dari sana dan disesuaikan ke
  teks. Transkrip yang dihasilkan video-analyzer (Tahap 2-nya) bisa
  menjadi masukan skill ini untuk bedah naskah yang lebih dalam.
- **video-qa** — hilir jauh: QA menilai video produksi sendiri;
  analis naskah bekerja sebelum ada video.
- **story-and-shots / golden rules** — konsumen temuan: pola
  terverifikasi dua arah (maksim terhitung, madlib hook, meteran
  yang terbukti dipakai) adalah bahan baku calon golden rules;
  promosinya tetap mengikuti metode korpus (≥3 sumber seniche,
  ada angka, bisa ditulis sebagai instruksi).
