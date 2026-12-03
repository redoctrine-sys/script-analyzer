# Audit Klaim — prosedur lapis (6)

Rujukan lapis (6) SKILL.md script-analyzer. Audit klaim adalah
pemeriksaan atas **klaim faktual di dalam teks naskah**: apa saja
yang dinyatakan sebagai fakta, apakah naskah menandai sumbernya,
dan — hanya bila lembar fakta pendamping tersedia — apakah klaim
itu tertopang bahan. Audit ini **bukan verifikasi kebenaran**:
menyatakan klaim pihak lain benar atau salah adalah pekerjaan riset
dengan sumber eksternal (gerbang bahan script-forge §2), bukan
analisis teks.

## Dua mode — tentukan dari masukan, catat di lapis (0)

| Mode | Syarat | Keluaran |
|---|---|---|
| **Inventaris** | Naskah pihak lain, ATAU naskah kami tanpa lembar fakta pendamping | Daftar klaim yang *membutuhkan* sumber + penilaian penandaan sumber oleh naskahnya sendiri. Tidak ada vonis benar/salah. |
| **Cek silang** | Naskah kami + lembar fakta (atau story bible) pendamping tersedia dan terbaca | Inventaris + pencocokan per baris ke ID fakta: cakupan, baris yatim, totalitas vs lembar, dramatisasi bertanda. |

Memakai mode cek silang tanpa lembar fakta di tangan dilarang —
"seingat analis" bukan lembar fakta.

## Apa yang dihitung sebagai klaim

Klaim = pernyataan di baris narasi/dialog yang disajikan sebagai
keadaan dunia (bukan opini penutur yang ditandai sebagai opini,
bukan pertanyaan, bukan janji hook). Kelompokkan dalam lima kelas:

| Kelas | Ciri | Contoh pola (bentuk, bukan isi) |
|---|---|---|
| **Angka & tanggal** | Jumlah, ukuran, durasi, tahun/tanggal spesifik | "sembilan puluh dua orang", "pada 24 Desember 1971", "tiga ribu meter" |
| **Nama & tempat** | Orang, lembaga, tempat yang bisa dikenali dan diperiksa | Nama tokoh nyata, nama perusahaan, kota spesifik |
| **Sebab-akibat** | X menyebabkan/memungkinkan/mencegah Y | "karena pintunya terkunci, …", "akibatnya …" |
| **Totalitas / negasi** | selalu, tidak pernah, semua, satu-satunya, pertama kali (daftarnya = daftar lint `naskah_cek.py` kategori totalitas/negasi) | "satu-satunya yang selamat", "tidak pernah ditemukan" |
| **Kutipan sebagai ucapan nyata** | Kalimat yang disajikan sebagai kata-kata seseorang yang benar-benar diucapkan | Baris dialog `D<nn>` pada naskah FAKTA; kutipan bertanda petik dengan atribusi |

Satu baris bisa memuat beberapa klaim dari kelas berbeda — catat
per klaim, bukan per baris. Detail sensorik plausibel pada naskah
DRAMATIS (tag `rekon=` lapis 1–2) **bukan** klaim faktual dan tidak
masuk inventaris; ia diperiksa lewat jalur dramatisasi di bawah.

## Langkah inventaris (kedua mode)

1. Baca baris demi baris; ekstrak klaim per kelas di atas. Pakai
   hasil `lint` (kategori totalitas/negasi, kutipan ≥15 kata) dan
   metrik bebas-tag `ukur` (tahun/tanggal per 100 kata) sebagai
   peta awal — tetapi ekstraksi akhir adalah pembacaan, bukan
   keluaran alat mentah: alat menandai kandidat, analis memutuskan.
2. Untuk tiap klaim catat: rujukan baris · kutipan persis (dipotong
   dengan "…" bila panjang) · kelas · **penandaan sumber oleh
   naskah**: (a) atribusi dalam kalimat, (b) rumusan berjarak satu
   sumber, (c) dirujuk ke ID fakta / catatan sumber, (d) **telanjang**
   — disajikan tanpa penanda apa pun.
3. Ringkas per kelas: jumlah klaim, jumlah per penandaan. Angka
   ringkasan dihitung dari daftar yang dibuat — sebutkan bahwa
   daftarnya adalah hasil ekstraksi analis (pembacaan), bukan
   keluaran alat, agar pembaca tahu tingkat kepastiannya.
4. Klaim rawan ditandai terpisah: klaim yang bila salah berdampak
   pada orang/lembaga nyata yang bisa dikenali (tuduhan, sebab
   kematian, kesalahan pihak) — bukan untuk divonis, melainkan
   untuk menunjukkan di mana naskah paling membutuhkan sumbernya.

Yang dinilai pada mode inventaris adalah **disiplin penandaan
naskahnya**: naskah pihak lain yang mengatribusi klaim rawannya dan
berjarak pada klaim satu sumber menunjukkan disiplin; naskah yang
menyajikan semuanya telanjang menunjukkan risiko — keduanya temuan
tentang teks, bukan tentang kebenaran isinya.

## Langkah tambahan cek silang (naskah kami + lembar fakta)

1. **Cakupan ID fakta (dihitung):** dari tabel baris, hitung baris
   narasi/dialog yang kolom Sumber-nya menunjuk ID lembar fakta
   (F<nn> atau ID lokal lembar itu) vs total baris. Laporkan sebagai
   persen + daftar ID baris **tanpa fakta** (yatim bahan). Baris
   DISCLAIMER dan baris label dikecualikan dari penyebut dan
   pengecualiannya dinyatakan.
2. **Klaim tanpa padanan:** untuk baris tanpa ID, baca isinya —
   klaim faktual tanpa padanan lembar adalah temuan per baris;
   baris transisi murni tanpa klaim dinyatakan begitu (bukan
   temuan).
3. **Totalitas/negasi vs lembar:** tiap temuan lint kategori
   totalitas/negasi dicocokkan ke rumusan lembek fakta terkait:
   lembar yang menulis "satu-satunya" menopang baris yang menulis
   "satu-satunya"; baris yang menaikkan "salah satu" lembar menjadi
   "satu-satunya" adalah temuan penaikan klaim — tunjuk kedua
   rumusannya berdampingan.
4. **Dramatisasi bertanda (DRAMATIS):** ambil % `rekon=` lapis 1–2
   dan lapis 3 dari keluaran `ukur`; lapis 1–2 di atas 15% = di luar
   pagar script-forge §1.2. **Uji hapus-rekon** (dari
   mode-tutur.md §2.3): baca naskah dengan semua baris `rekon=`
   dianggap tidak ada — bila rantai faktualnya rusak, ada fakta
   yang diselundupkan ke dalam dramatisasi; tunjuk barisnya.
5. **Kutipan terdokumentasi:** baris dialog `D<nn>` dan kutipan
   diperiksa penanda sumbernya di lembar (memoar/wawancara/laporan
   yang tercatat); kutipan tanpa catatan sumber di lembar adalah
   temuan — analis tidak menilai keaslian kutipannya, hanya
   ketertelusurannya.
6. **Konflik sumber:** bila lembar fakta memuat tabel konflik,
   periksa apakah naskah menanganinya sesuai catatan lembar
   (kisaran / atribusi per sumber / dibuang) atau diam-diam memilih
   satu pihak — tunjuk barisnya.
7. **Audit kebocoran teks penonton** (perbaikan C1/A2, 2026-12-03) (usulan S-4): semua kolom
   yang akan tampil ke penonton — kartu, label, keterangan,
   DISCLAIMER, judul bab, deskripsi, teks di kolom niat visual —
   di-grep terhadap daftar pola kode internal yang sama dengan
   pemeriksa layar video-analyzer (`ukur_teks_layar.py`):
   `\b(S|D|F|KF|SH|C)-?\d{1,3}\b`, `\bK[1-9]\b`, dan frasa kerja
   `konflik terbuka`, `tabel konflik`, `perlakuan konflik`, `celah
   terbuka`, `celah riset`, `lembar fakta`, `rakitan`, `rekon` (tak
   peka huruf; kata umum "konflik"/"celah" dalam narasi tidak dipola). Satu hit = temuan MERAH di lapis (6), tunjuk
   barisnya dan kutip teksnya.

## Yang tidak dilakukan audit ini

- **Tidak memverifikasi** klaim ke dunia luar: tanpa membuka sumber
  eksternal, analis tidak tahu klaim itu benar — dan laporan tidak
  boleh menyiratkan tahu.
- **Tidak menilai niat**: baris tanpa ID fakta adalah temuan
  ketertelusuran, bukan tuduhan pengarang mengarang.
- **Tidak menggantikan gerbang bahan** script-forge §7.1: audit
  analis adalah pembacaan kedua yang menunjuk baris; gerbang tetap
  dijalankan penulis + verdict user.
- **Untuk FIKSI:** audit klaim diganti audit konsistensi terhadap
  story bible (aturan dunia, kronologi, nama) bila bible tersedia;
  tanpa bible, lapis (6) hanya mencatat klaim internal yang saling
  bertabrakan di dalam teks itu sendiri (tanggal/nama/angka yang
  berubah antar bab), dilabeli `[TERBUKTI-TEKS]` pada kedua
  rujukannya.

## Pas falsifikasi bacaan analis

Audit di atas memeriksa klaim **naskah**; pas ini memeriksa klaim
**analis sendiri** — temuan utama di lapis (3), (6), dan (7) —
sebelum laporan ditutup. Metode diserap 2026-12-02 dari
socratic-story-cartographer (MIT) dan ditulis ulang ke satuan
baris/bab kita. Tujuannya satu: jangan sampai diagnosis pertama
yang terasa meyakinkan mengunci laporan padahal teksnya sendiri
membantahnya.

Langkah, untuk tiap temuan yang akan disebut "utama" di lapis (7)
atau yang menopang skor dimensi:

1. **Diagnosis tandingan.** Tulis 2–3 penjelasan lain yang *juga*
   cocok dengan bukti yang sama dan akan menghasilkan rekomendasi
   berbeda. Tandingan yang hanya mengganti kata pada diagnosis
   awal ("struktur lemah" vs "struktur kurang kuat") bukan
   tandingan — buang dan cari yang sungguh berbeda arah
   perbaikannya.
2. **Uji falsifikasi.** Ajukan pertanyaan: *"Baris atau pola apa
   di naskah ini yang, bila ada, akan membuat temuan ini salah
   atau jauh lebih lemah?"* Lalu **cari sungguh-sungguh** di teks
   — bukan mengumpulkan bukti pendukung tambahan. Catat apa yang
   ditemukan (termasuk "tidak ditemukan setelah memeriksa
   <rentang>").
3. **Uji counterfactual.** Ubah atau hapus satu variabel
   struktural dalam pikiran — bab ini dibuang, baris hook ini
   dipindah ke tengah, maksim ini tidak pernah ditanam — dan
   tanya apakah temuan itu masih berdiri dan apakah rantai cerita
   berubah. Uji ini memeriksa *kebutuhan struktural* temuan, bukan
   mengarang plot alternatif.
4. **Jangkar berlapis.** Pisahkan tegas dalam catatan pas:
   **Bukti** (yang benar-benar ada di teks, dirujuk) ·
   **Inferensi** (yang paling masuk akal disimpulkan darinya) ·
   **Diagnosis** (masalah/kelebihan yang diduga mengikuti).
   Temuan utama membutuhkan minimal dua jangkar bukti konkret dari
   tempat berbeda bila bahan memungkinkan; yang tidak terjangkar
   diturunkan keyakinannya, disimpan sebagai hipotesis terbuka,
   atau dibuang — tidak diterbitkan sebagai temuan.
5. **Cek ulang buta.** Baca ulang baris-baris kunci seolah baru
   pertama kali ditemui, tanpa membawa kesimpulan pas sebelumnya:
   apa yang menguat, apa yang melemah, apa yang tersisa, apa
   masalah baru yang muncul dari bacaan kedua ini.
6. **Aturan berhenti.** Pas ini pemeriksaan, bukan kuota putaran:
   bila satu pas lagi tidak mengubah keyakinan, tidak menghasilkan
   bukti pembeda baru, dan tidak memperbaiki rekomendasi, berhenti
   — jangan memproduksi temuan agar terlihat teliti.

Nasib tiap temuan yang diserang, dicatat di tabel keluaran bawah:
**bertahan** (bukti penyerang tidak ditemukan / tidak cukup) ·
**diturunkan** (pindah ke Celah sebagai hipotesis terbuka) ·
**gugur** (dibuang; dicatat satu baris agar analis berikutnya
tidak mengulanginya). Temuan yang bertahan naik ke lapis (7)
dengan catatan serangannya; skor dimensi yang bertumpu pada
temuan gugur wajib dihitung ulang atau diturunkan statusnya.

## Format keluaran lapis (6)

```markdown
## (6) Audit klaim
- Mode: inventaris | cek silang (lembar fakta: <path/status>)
- Ringkasan: <N klaim terekstrak: angka/tanggal a · nama/tempat b ·
  sebab-akibat c · totalitas/negasi d · kutipan e>
- Penandaan sumber: atribusi <n> · berjarak <n> · ID fakta <n> ·
  telanjang <n>
### Klaim yang membutuhkan sumber (per kelas)
| Baris | Kutipan | Kelas | Penandaan |
### (cek silang saja) Baris tanpa fakta ID
### (cek silang saja) Penaikan klaim & konflik yang dipilih diam-diam
### Klaim rawan (butuh sumber paling kuat)
### Pas falsifikasi (temuan utama)
| Temuan | Diagnosis tandingan | Bukti penyerang yang dicari/ditemukan | Nasib |
```
