# Panduan Format Artikel Bulanan: Kolom Komentar YouTube dalam Perspektif Luhmann

Disusun 5 Desember 2026. Berlaku untuk artikel `/pers` yang terbit sebulan sekali dan membaca komentar YouTube
tentang satu isu dengan teori sistem sosial Niklas Luhmann. Contoh penerapan penuh (versi jurnal) ada di
`~/Documents/artikel-luhmann-gibran` (Mac, lokal): kamus, validasi, analisis, dan naskah tentang pengunduran diri Gibran.

## 1. Prinsip

1. **Inti tetap, lensa bergilir.** Setiap artikel memuat empat ukuran inti yang sama (bagian 4), supaya kasus antarbulan
   bisa dibandingkan, ditambah satu lensa Luhmann yang dipilih sesuai jenis peristiwa (bagian 5), supaya artikel tidak monoton.
2. **Yang diberitakan adalah sambungan, pergeseran, dan penyimpangan,** bukan sekadar kode terbanyak. Kode dominan hampir
   selalu bisa ditebak dari topiknya (BBM → ekonomi, skandal pejabat → politik); yang menarik adalah kode sekunder,
   komentar yang ditanggapi, pergeseran per hari, dan perbedaan dengan kasus-kasus sebelumnya.
3. **Unit analisis adalah komentar sebagai komunikasi.** Artikel tidak menyimpulkan sikap, perasaan, atau identitas penulis
   komentar. Kalimat seperti "warga marah" atau "publik mendukung" tidak dipakai; gunakan "komentar menilai dengan ukuran hukum",
   "komentar yang menyalahkan pemerintah lebih sering ditanggapi", dan sejenisnya.
   Sesuai `CLAUDE.md` §3: kode agama dan politik menandai **isi teks komentar** (misalnya rujukan ke Tuhan atau ke partai),
   bukan agama atau afiliasi politik penulisnya. Kode tidak pernah diagregasi per akun dan tidak dipakai untuk memprofilkan
   orang. Hubungan antara kode dan peluang dibalas ditulis sebagai "berkaitan dengan", bukan sebab-akibat.
4. **Provenance (R1).** Semua angka artikel bersumber `SOCIAL` (komentar YouTube, self-selected) dan metodenya disebut
   (kamus kode versi X, divalidasi pada set uji n = 200). Angka ini tidak dicampur dengan angka survei.
5. **Bahasa publik.** Istilah Luhmann hanya muncul di bagian metodologi. Di badan artikel pakai padanan pada bagian 8.
6. **Setiap kasus divalidasi.** Tidak ada angka kode yang terbit tanpa set uji kecil (bagian 6).

## 2. Kalender kerja (satu bulan)

| Minggu | Pekerjaan | Keluaran |
|---|---|---|
| 1 | Pilih isu (kriteria di bawah), tetapkan kata kunci dan rentang hari, tarik komentar lewat YouTube Data API | `proyek/<isu>-youtube/` + CSV lokal |
| 2 | Tambah kosakata isu ke kamus pada set pengembangan (200 komentar), bekukan kamus, uji pada set uji (200 komentar baru) | `validasi_uji.json` |
| 3 | Jalankan ukuran inti + lensa bulan ini, isi baris baru bank pembanding, buat grafik | `hasil.json`, gambar, baris `bank_kasus.csv` |
| 4 | Tulis draf `/pers`, pratinjau di `/publikasi`, tinjauan, terbit oleh Research Director | artikel terbit |

**Kriteria memilih isu:** (1) ada peristiwa dengan tanggal jelas (awal, puncak, ekor); (2) minimal sekitar 20.000 komentar,
supaya ukuran per kode dan per hari tidak terlalu tipis; (3) jenis peristiwa berbeda dari bulan sebelumnya bila mungkin,
supaya lensa bergilir; (4) ada kronologi resmi yang bisa dikutip dari media (untuk lensa resonansi dan alamat).

## 3. Struktur artikel baku

Judul dan bagian memakai bahasa sehari-hari. Penanda blok yang sudah ada di renderer `/pers` dipakai apa adanya.

1. **Apa yang diukur.** Isu, rentang hari (WIB), jumlah video, komentar, akun berbeda, kata kunci; pengingat bahwa komentar
   YouTube bukan sampel penduduk.
2. **Kapan percakapan memuncak.** Kronologi singkat + `[[grafik-harian]]`.
3. **Dengan ukuran apa komentar menilai.** Profil kode (ukuran inti 1): kode terbanyak disebut singkat, lalu fokus pada kode
   sekunder dan pasangan kode yang sering bertemu. Tabel pipa.
4. **Komentar mana yang ditanggapi.** Peluang dibalas per kode (ukuran inti 2). Satu kalimat temuan + tabel kecil.
5. **Apakah balasan mengikuti.** Persistensi dan perpindahan kode (ukuran inti 3), dengan satu atau dua contoh pasangan
   komentar dan balasan yang dikutip persis, tanpa identitas.
6. **Lensa bulan ini.** Satu bagian dengan judul sesuai lensa (bagian 5), misalnya "Siapa yang disalahkan".
7. **Dibandingkan isu-isu sebelumnya.** Posisi kasus ini di bank pembanding; sebut hanya penyimpangan yang memenuhi aturan
   bagian 7. Untuk tiga kasus pertama bagian ini ditulis sebagai "catatan awal" karena pembandingnya belum cukup.
8. **Batas bacaan.** Recall kamus (angka batas bawah), algoritma urutan komentar, data hari terakhir belum lengkap,
   kode yang tidak lolos validasi tidak ditafsirkan.
9. **Metodologi.** Satu paragraf teori (istilah Luhmann boleh di sini), cara pengodean, hasil validasi set uji, rujukan.

Panjang: 1.200–1.800 kata. Tanpa em dash. Kutipan komentar harus persis sama dengan data (cek dengan skrip, jangan dari ingatan).

## 4. Empat ukuran inti (sama setiap bulan)

| # | Ukuran | Definisi kerja | Laporan |
|---|---|---|---|
| 1 | Profil kode | Porsi komentar per kode sistem (politik, hukum, pendidikan, agama, ekonomi, moral, media) + porsi multi-kode + lift pasangan kode | % per kode; 3 pasangan dengan lift tertinggi |
| 2 | Sambungan | Komentar utama yang menerima ≥1 balasan; regresi logistik kode + log panjang + hari, galat baku diklaster per video. Suka sebagai sambungan minimal (binomial negatif) | OR per kode dengan IK 95% |
| 3 | Persistensi | Peluang balasan memakai kode X bila induknya X ÷ bila induknya bukan X; dibandingkan dengan induk semu (komentar acak dari video yang sama); porsi pasangan yang pindah kode | rasio asli vs induk semu; % pindah kode |
| 4 | Observasi tingkat kedua | Porsi komentar yang mengamati komunikasi itu sendiri (sandiwara, skenario, narasi, buzzer, akun bayaran), di komentar utama vs balasan, dan pasangan kodenya | % dan pasangan kode |

Catatan teknis: skrip acuan (`kode.py`, `validasi.py`, `analisis.py`, `ketahanan.py`) saat ini ada di folder artikel lokal
`~/Documents/artikel-luhmann-gibran/analisis/`. Sebelum artikel bulanan kedua, salin ke `proyek/_luhmann/` di repo ini dan
jadikan kamus dasar + tambahan per isu (`kamus_<isu>.py`), supaya kamus dasar tetap sama antarbulan.

## 5. Lensa bergilir

| Jenis peristiwa | Lensa | Pertanyaan | Operasionalisasi |
|---|---|---|---|
| Skandal atau pengunduran diri pejabat | Kode dan kopling struktural | Sistem apa saja yang ikut memproses satu peristiwa, dan di titik mana sistem-sistem itu bertemu? | Lift pasangan kode; silang tema × kode; kode yang masuk saat pindah kode |
| Kelangkaan, gangguan layanan, bencana | Risiko dan bahaya | Kerugian dikaitkan dengan keputusan siapa? | Kode atribusi: diri sendiri / warga lain / organisasi (Pertamina, PLN, dll.) / pemerintah pusat / pemerintah daerah / alam / tidak ada; pergeseran per hari |
| Kelangkaan atau krisis yang lama | Kepercayaan | Apakah keyakinan bahwa sistem "pasti jalan" runtuh, dan diganti dengan apa? | Penanda ketidakpercayaan pada sistem vs rujukan ke sumber personal (grup WA, "kata teman", info lokasi) |
| Kebijakan atau program baru | Organisasi dan resonansi | Komentar dialamatkan ke siapa, dan apakah ada tanggapan resmi sesudah puncak? | Kode alamat (lembaga yang disebut sebagai pembuat keputusan); kronologi pernyataan resmi vs kurva komentar |
| Demo, gerakan, petisi | Komunikasi protes | Apa tema protes dan siapa yang dituntut? | Penanda tuntutan, alamat tuntutan, kode yang dipakai untuk membenarkan protes |
| Polemik media, hoaks, video viral | Observasi tingkat kedua | Seberapa besar komentar mencurigai komunikasi itu sendiri, dan dengan ukuran apa? | Ukuran inti 4 diperdalam: sasaran kecurigaan (media, akun lain, pejabat) dan kode pembenarnya |

Lensa yang sama boleh dipakai lagi setelah minimal dua bulan berselang, atau bila isunya sejenis dan perbandingan langsung
memang menjadi tujuan artikel.

## 6. Validasi per kasus

1. **Set pengembangan:** 200 komentar acak (≥20 karakter) dari isu baru, dianotasi menurut buku kode tanpa melihat keluaran
   kamus; dipakai untuk menambah kosakata isu.
2. **Bekukan kamus**, lalu **set uji:** 200 komentar acak lain yang tidak tumpang tindih, dianotasi buta.
3. **Ambang lapor:** kode dengan kappa ≥ 0,67 dan minimal 10 kasus di set uji boleh ditafsirkan. Kode di bawah ambang
   tetap ditampilkan angkanya di metodologi, tetapi tidak ditafsirkan di badan artikel.
4. **Catat siapa yang menganotasi.** Bila anotasi dibantu model bahasa, tulis di metodologi dan pastikan ada tinjauan manusia.
   Untuk artikel yang akan dijadikan naskah jurnal, tambahkan dua pengode manusia.
5. Kamus tidak boleh diubah setelah set uji dibuka. Perubahan berarti set uji baru.

## 7. Bank pembanding dan aturan penyimpangan

Setiap kasus menambah satu baris ke `proyek/_luhmann/bank_kasus.csv` dengan kolom: `isu, rentang, n_komentar, n_video,
jenis_peristiwa, lensa, prevalensi_<kode>…, multi_kode, dibalas_utama, or_<kode>…, persistensi_<kode>…, pindah_kode, obs2,
kappa_min, catatan`.

Sebuah angka layak disebut sebagai **penyimpangan** bila (1) berada di luar rentang semua kasus sebelumnya, atau (2) berbeda
minimal 5 poin persentase dari rata-rata kasus sebelumnya (untuk porsi) atau arah OR-nya berlawanan dengan mayoritas kasus
sebelumnya (untuk sambungan). Aturan ini mulai dipakai penuh setelah ada empat kasus; sebelum itu perbandingan ditulis
sebagai catatan awal.

Kasus pertama di bank: **Pengunduran diri Gibran (10–17 Nov 2026)**, angka dari `artikel-luhmann-gibran/analisis/hasil.json`.
BBM Bali (11–20 Okt 2026) diusulkan sebagai kasus kedua dengan lensa risiko dan bahaya.

## 8. Padanan istilah untuk pembaca umum

| Istilah Luhmann | Di badan artikel |
|---|---|
| kode biner / kode sistem | ukuran yang dipakai komentar untuk menilai (ukuran hukum, ukuran moral, dan seterusnya) |
| sambungan (Anschluss) | komentar yang ditanggapi / dibalas |
| persistensi kode | balasan memakai ukuran yang sama dengan komentar yang dibalas |
| pindah kode | balasan menilai dengan ukuran lain |
| kopling struktural | titik temu dua ukuran, misalnya ijazah mempertemukan hukum dan pendidikan |
| observasi tingkat kedua | komentar yang mencurigai atau mengomentari cara orang lain berkomunikasi |
| risiko / bahaya | kerugian dikaitkan dengan keputusan sendiri / keputusan pihak lain |
| resonansi | apakah keramaian komentar diikuti tanggapan atau keputusan lembaga |

## 9. Aturan terbit (mengikuti `rencana-situs-publikasi.md` §5)

- Akun warga tidak pernah disebut; kutipan tanpa identitas dan tanpa tautan komentar.
- Hanya Research Director dan Super Admin yang menerbitkan; artikel terbit tidak bisa dihapus, perubahan lewat ralat.
- Bahasa Indonesia dulu.
- Tidak menulis klaim tentang dukungan atau penolakan penduduk.

## 10. Kuota dan tempat kerja

Selama kuota egress Supabase terbatas, semua penghitungan dikerjakan dari CSV lokal. Yang diunggah ke platform hanya data
yang memang dibutuhkan halaman (atau ringkasannya). Halaman berat seperti `/sinyal` periode penuh tidak dibuka hanya untuk
mengambil angka artikel.

## 11. Daftar periksa sebelum terbit

- [ ] Empat ukuran inti terisi dan sama definisinya dengan bulan lalu
- [ ] Lensa bulan ini disebut dan berbeda dari bulan lalu (atau alasannya ditulis)
- [ ] Set uji: kappa per kode tercatat; kode di bawah ambang tidak ditafsirkan
- [ ] Baris baru di `bank_kasus.csv`; penyimpangan mengikuti aturan bagian 7
- [ ] Semua kutipan komentar dicek persis ada di data
- [ ] Tidak ada nama akun warga, tidak ada klaim sikap penduduk, tidak ada em dash
- [ ] Pratinjau di `/publikasi`, lalu tinjauan Research Director

## Rujukan teori

- Luhmann, N. (1995). *Social systems*. Stanford University Press. (Komunikasi dan sambungan.)
- Luhmann, N. (1971). Öffentliche Meinung. Dalam *Politische Planung* (hlm. 9–34). Westdeutscher Verlag. (Opini publik sebagai struktur tema.)
- Luhmann, N. (1989). *Ecological communication*. University of Chicago Press. (Resonansi.)
- Luhmann, N. (1993). *Risk: A sociological theory*. de Gruyter. (Risiko dan bahaya.)
- Luhmann, N. (1979). *Trust and power*. Wiley. (Kepercayaan.)
- Luhmann, N. (2000). *The reality of the mass media*. Stanford University Press. (Media dan kecurigaan manipulasi.)
- Luhmann, N. (2012, 2013). *Theory of society* (Vol. 1–2). Stanford University Press. (Diferensiasi fungsional, kode, kopling struktural.)
