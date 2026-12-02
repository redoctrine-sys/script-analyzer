# Kerangka Struktur, Peta Beat & Skor — rujukan lapis (3) dan (7)

Rujukan lapis (3) Struktur & beat dan lapis (7) Temuan SKILL.md
script-analyzer. Isi file ini adalah metode yang diserap
2026-12-02 dari tiga donor open-source (MIT, ditulis ulang dengan
kata sendiri dan disesuaikan ke naskah narasi kita):

- **plot-screenplay-structure-analyzer** (dungnotnull) — arsitektur
  pilih-kerangka → petakan beat → skor berbasis bukti → roadmap
  effort/impact, dan gerbang "tidak ada skor tanpa bukti".
- **story-systems-template** (bybren-llc) — anatomi unit cerita,
  pertanyaan "apa yang berubah?", dan 12 pertanyaan story-check.
- **socratic-story-cartographer** (OakcoderX) — disiplin jangkar
  bukti berlapis (bukti / inferensi / diagnosis dipisah); pas
  falsifikasinya sendiri tinggal di `audit-klaim.md`.

Perbedaan satuan yang berlaku di seluruh file ini: donor bekerja
pada screenplay bersatuan adegan/halaman; kita bekerja pada naskah
narasi bersatuan **bab dan baris** (`S<nn>`/`D<nn>` atau segmen
buatan analis). Semua rujukan beat dan skor menunjuk satuan itu.

## Prinsip

- Kerangka adalah **alat baca bernama**, bukan vonis. Analis
  memilih satu kerangka utama, menyatakannya di lapis (3) beserta
  alasan pemilihannya dari teks, lalu memetakan beat-nya. Naskah
  tidak dihukum karena menyimpang dari kerangka fiksi; yang dinilai
  adalah ketepatan naskah pada janji strukturnya sendiri.
- Setiap beat ditandai **ada kuat / ada lemah / tidak ada** dengan
  bukti baris. Beat yang tidak ada ditulis tidak ada.
- Setiap skor dimensi wajib tertambat ke bukti (lihat gerbang di
  bagian Skor). Skor adalah `[INFERENSI]` yang diringkas — bukan
  keluaran alat, bukan pengganti lapis (1) yang terukur.

## Memilih kerangka

Pilih dari JENIS dan MODE teramati (lapis (2)), bukan dari selera:

| Naskah | Kerangka utama | Alasan bentuk |
|---|---|---|
| FAKTA · DOKUMENTER | **Tiga babak fungsional dokumenter** | Cerita digerakkan rantai peristiwa & bukti, bukan arc tokoh fiksi; beat fiksi akan memaksa bacaan yang tidak ada |
| FAKTA · DRAMATIS | **Tiga babak fungsional** + lensa beat padat (di bawah) | Ada cold open, putar balik, dan eskalasi adegan — beat padat membantu menunjuk posisi janji hook dibayar |
| FIKSI · perjalanan/perubahan tokoh dominan | **Hero's Journey** + lensa want/need | Perubahan subjek adalah mesin ceritanya |
| FIKSI · plot berbeat komersial dominan | **Save the Cat** (padat) | Beat-nya paling rinci untuk memeriksa janji premis dan titik tengah |
| Sangat pendek (< ±3 menit / < ±450 kata) | **Tiga babak fungsional** saja | Kerangka 12–15 beat lebih halus daripada bahannya; pemetaan akan berisi paksaan |

Kerangka pendamping boleh ditambahkan bila kerangka utama menyisakan
gejala yang tidak terbaca (mis. want/need sebagai lensa dimensi
subjek pada naskah dokumenter biografis) — nyatakan sebagai
pendamping, jangan mencampur dua peta beat penuh.

## Kosakata beat per kerangka

### Tiga babak fungsional (dokumenter & umum)

1. **Pemicu** — peristiwa/gagasan yang membuat cerita harus
   diceritakan (pada DRAMATIS biasanya di dalam cold open).
2. **Titik balik 1** — arah cerita terkunci; pertanyaan utama
   naskah terbentuk.
3. **Titik tengah** — taruhan naik, informasi berbalik, atau skala
   membesar di sekitar tengah durasi.
4. **Titik balik 2** — jalan menuju penyelesaian terbuka (atau
   tertutup) menjelang akhir.
5. **Klimaks** — tekanan tertinggi; pertanyaan utama terjawab atau
   peristiwa puncaknya terjadi.
6. **Resolusi / koda** — keadaan akhir + makna yang dinyatakan
   naskah (objek loop biasanya menutup di sini).

### Beat padat (disesuaikan dari Save the Cat, untuk DRAMATIS/FIKSI)

Gambar pembuka (= cold open pada DRAMATIS) · tema dinyatakan ·
penyiapan · katalis · perdebatan/penahanan · masuk babak dua ·
untaian B (latar/relasi yang berjalan di bawah plot utama) · janji
premis dibayar (bagian yang menepati janji hook) · titik tengah ·
tekanan menutup · semua hilang · titik terendah · masuk babak
tiga · finale · gambar penutup (= objek loop). Pada naskah
mid-form, beberapa beat sah bergabung dalam satu bab — catat
penggabungannya, jangan memecah bab secara artifisial.

### Hero's Journey (ringkas, dari Campbell/Vogler)

Dunia biasa · panggilan · penolakan/penahanan · pertemuan pemandu
· menyeberang ambang · ujian & sekutu & musuh · pendekatan ·
cobaan terberat · ganjaran · jalan pulang · kebangkitan · kembali
dengan hasil. Pada naskah nonfiksi, tahap yang dipaksakan akan
terlihat sebagai beat "ada lemah" terus-menerus — itu sinyal
kerangka salah pilih, bukan sinyal naskah gagal; ganti kerangka
dan nyatakan penggantiannya.

### Lensa want/need (Truby, untuk dimensi subjek)

Bukan peta beat — dua pertanyaan yang dibaca dari teks: apa yang
**diinginkan** subjek secara sadar (want, dinyatakan/ditunjukkan
barisnya) dan apa yang **dibutuhkan** tetapi tidak ia kejar (need,
`[INFERENSI]` dari pola baris). Pada FAKTA, want/need hanya dibaca
dari ucapan dan tindakan yang terdokumentasi di teks — dilarang
mengarang batin tokoh nyata.

## Anatomi unit & "apa yang berubah?"

Untuk tiap bab (dan adegan besar di dalam bab, bila naskah
beradegan), baca dengan lima gerak:

**HOOK** (pembuka menarik konteks) → **BUILD** (tekanan/informasi
dibangun) → **TURN** (sesuatu berbalik) → **RESOLUTION** (hasil
langsung unit ini) → **PROPULSION** (yang mendorong ke unit
berikutnya).

Lalu jawab pertanyaan intinya dalam satu kalimat berbentuk
keadaan: **"Apa yang berubah? — dari <keadaan A> menjadi <keadaan
B>."** Yang boleh berubah: informasi yang dimiliki penonton/subjek,
posisi atau relasi subjek, taruhan, meteran (hari/uang/jarak),
atau keputusan yang diambil. Unit yang tidak mengubah apa pun —
dan tidak berfungsi sebagai jeda napas yang dinyatakan — adalah
temuan: ia menghabiskan durasi tanpa menggerakkan cerita.

Pasangan pemeriksaannya: tiap unit idealnya melayani **minimal
satu fungsi plot** (menanam setup · konfrontasi · pengungkapan ·
keputusan · aksi · konsekuensi) **dan satu fungsi subjek**
(perkenalan · pendalaman · momen perubahan · relasi). Unit yang
hanya melayani satu sisi dicatat; unit yang tidak melayani
keduanya kembali ke temuan "tidak ada yang berubah".

## Skor 8 dimensi

Delapan dimensi, masing-masing diskor 0–100 terhadap pita di
bawah. Pita ini **[T] — belum terkalibrasi**: belum ada korpus
skor dari banyak naskah yang membuatnya bisa dibandingkan secara
presisi antar-naskah. Di dalam satu laporan, pita dipakai untuk
memeringkat dimensi relatif satu sama lain; jangan menulis
perbandingan antar-naskah seolah angkanya terkalibrasi.

| Pita | Rentang | Arti |
|---|---|---|
| Kuat | 85–100 | Fungsi terpenuhi dengan bukti berulang di banyak baris/bab |
| Layak | 70–84 | Terpenuhi; catatan minor yang ditunjuk |
| Rapuh | 55–69 | Terpenuhi sebagian; kelemahan struktural yang ditunjuk |
| Lemah | 40–54 | Sebagian besar tidak terpenuhi; bukti kegagalan lebih banyak |
| Gagal fungsi | < 40 | Fungsi absen atau berlawanan dengan buktinya |

| # | Dimensi | Yang dinilai | Jangkar bukti utama |
|---|---|---|---|
| 1 | Premis & taruhan | Kejelasan subjek + apa yang dipertaruhkan; taruhan terbaca sejak jendela hook | Lapis (4) jendela hook; baris taruhan |
| 2 | Struktur & beat | Ketepatan pada kerangka terpilih DAN janji sendiri; beat yatim/hilang | Lapis (3) peta beat, setup→payoff |
| 3 | Kedalaman subjek/tokoh | Subjek terasa berdimensi: want/need (fiksi), latar & keputusan (fakta); figuran tidak menelan subjek | Lapis (3) lensa want/need; lapis (5) |
| 4 | Eskalasi konflik & tekanan | Tekanan naik dengan sebab; penghalang (orang/sistem/alam/waktu) bekerja nyata | Lapis (3) kurva tekanan, titik balik |
| 5 | Pacing & momentum | Ritme bab & kalimat menopang tekanan; tidak ada lembah tak bertujuan | Lapis (1) distribusi kata per bab, fragmen %; lapis (3) meteran; lapis (4) interrupt |
| 6 | Integrasi tema | Tema dinyatakan teks lewat pilihan isi (bukan ditempel di penutup) dan kembali di koda | Kutipan tema di awal/tengah/akhir; objek loop |
| 7 | Dialog & suara | Penutur terbedakan; maksim terbukti; dialog menggerakkan, bukan mengulang narasi | Lapis (5) lengkap |
| 8 | Kewajiban jenis & mode | Pagar jenis/mode dipatuhi: pada FAKTA = disiplin sumber & batas dramatisasi; pada FIKSI = konsistensi dunia & janji genre | Lapis (2) sumbu; lapis (6) audit klaim |

### Gerbang skor (KERAS)

1. **Tidak ada skor tanpa bukti.** Tiap skor disertai minimal satu
   kutipan verbatim + rujukan baris/bab; untuk dimensi yang jadi
   temuan utama, dua jangkar dari tempat berbeda.
2. Dimensi yang buktinya tidak cukup (mis. dialog pada naskah
   tanpa baris `D`) berstatus **"tidak diskor"** + alasannya —
   bukan angka tebakan, bukan 0.
3. Skor tidak menggantikan lapis: bila skor dan isi lapis
   bertentangan, lapis yang benar — perbaiki skornya.
4. Rata-rata total boleh dilaporkan hanya di samping tabel per
   dimensi, tidak pernah sendirian.

## Story-check 12 (daftar periksa penutup lapis (7))

Dua belas pertanyaan, dijawab singkat (satu–tiga kalimat) dengan
rujukan lapis/baris. Yang tidak bisa dijawab dari teks dijawab
"tidak terputuskan dari teks" dan diteruskan ke Celah.

1. **Elemen & konsep** — Apa konsep naskahnya dalam satu kalimat,
   dan jenisnya? (lapis (2))
2. **Pesan** — Apa yang hendak dikatakan naskah tentang subjeknya,
   menurut teksnya? (lapis (3) tema)
3. **Reaksi yang dituju** — Penonton seperti apa yang disapa teks
   ini (penanda register, alamat langsung, asumsi pengetahuan)?
   (lapis (2) register, lapis (4))
4. **Awal** — Apakah dunia & taruhan tegak di jendela hook?
   (lapis (4))
5. **Akhir** — Apakah pertanyaan utama dan janji hook terjawab/
   terbayar di penutup? (lapis (3), (4))
6. **Ketegangan naik** — Apakah tekanan terukur naik menuju
   klimaks, dan di mana klimaksnya? (lapis (3) kurva tekanan)
7. **Subjek & tokoh** — Siapa saja yang menggerakkan cerita; siapa
   yang hanya disebut? (lapis (3), (5))
8. **Subjek utama** — Apa maunya, apa taruhannya, di baris mana ia
   melewati titik tak bisa kembali? (lapis (3))
9. **Motivasi** — Motivasi kunci ditunjukkan lewat tindakan/ucapan
   atau hanya diceritakan narator? (lapis (5), (6))
10. **Penghalang** — Siapa/apa yang menghalangi (orang, lembaga,
    alam, waktu, aturan) dan apakah ia bekerja sebesar taruhannya?
    (lapis (3))
11. **Kelebihan penjelasan** — Di mana naskah menjelaskan yang
    sudah terbaca, mengulang informasi, atau menaruh peristiwa
    kunci di luar adegan? (lapis (1) K6 penjelas, lapis (3))
12. **Kredibilitas** — Pada FAKTA: apakah disiplin sumbernya cukup
    untuk membuat pembaca percaya? Pada FIKSI: apakah dunianya
    konsisten dipercaya? (lapis (6); FIKSI: audit konsistensi)

## Roadmap perbaikan (format urutan lapis (7))

Rekomendasi lapis (7) diurutkan dalam tiga tingkat; tiap butir
wajib memuat gerakan konkret pada teks (mengikuti aturan lapis
(7) SKILL.md), taksiran effort, dampak, dan ukuran sukses:

| Tingkat | Isi | Ukuran sukses khas |
|---|---|---|
| Menang cepat | Perbaikan satu–beberapa baris: memindah baris, menanam setup, memotong pengulangan | Terperiksa pada draf berikut: baris X sudah di posisi Y; hitungan frasa berubah dari a ke b |
| Proyek besar | Menyusun ulang satu bab / menulis ulang satu untaian beat | Peta beat draf berikut: beat yang hilang menjadi ada kuat; story-check terkait berubah jawaban |
| Jangka panjang | Kebiasaan penulis untuk naskah berikutnya (bukan perbaikan naskah ini) | Terlihat pada analisis naskah berikutnya dari sumber yang sama (profil penulis, mode batch) |

Butir tanpa ukuran sukses yang bisa diperiksa bukan rekomendasi —
itu komentar; turunkan ke temuan biasa atau buang.
