# SOP & Aturan Baku Pengembangan Bank Soal PORTAL SIAP PNS (Panduan Wajib Google Antigravity)

Dokumen ini adalah **aturan baku (Source of Truth)** bagi agen AI (**Google Antigravity**) setiap kali menambah paket soal baru, memperbarui soal lama, mengaudit kualitas pembahasan, atau menyinkronkan kode portal **PORTAL SIAP PNS (`siappns.my.id`)**.

**Prinsip Utama:** Kepercayaan pengguna (trust) dibangun dari **konsistensi 100%** antara teks soal, visual/tabel SVG, opsi A–E, kunci jawaban, skor TKP 1–5, pembahasan bernalar berbasis teori/regulasi, dan trik cepat. **Dilarang push atau menyatakan selesai sebelum seluruh audit forensik lulus dengan 0 error.**

## 1. Peta Arsitektur Repo & Invarian Teknis (Dilarang Dilanggar)

| File / Folder | Fungsi Utama | Aturan Wajib (Invarian) |
| :--- | :--- | :--- |
| `data/daftar-paket.json` | Daftar 20 paket portal (`14 ready`, `6 upcoming`). | Saat merilis paket baru, ubah `"status": "upcoming"` menjadi `"ready"`, perbarui `"minggu_rilis"`, `"rincian"`, dan `"deskripsi"`. |
| `data/paket-trial-full.json` | Master Try Out Trial (110 soal) lengkap dengan pembahasan & trik cepat. | Sumber kebenaran untuk `tryout-trial` di `index.html`. |
| `data/paket-trial-public.json` | Versi publik untuk `/trial` (lead magnet gratis). | **WAJIB** sinkron soal, opsi, kunci, `skor_opsi`, **`svg`**, dan **`opsi_svg`** dari `paket-trial-full.json`. **DILARANG KERAS** menyertakan field `pembahasan`, `trik_cepat`, atau `inti_soal`. |
| `data/paket-tryout-1..4.json` | Paket Try Out SKD utuh (masing-masing 110 soal). | Format objek dengan key `soal` berisi array 110 item (30 TWK, 35 TIU, 45 TKP). |
| `data/latihan-{twk,tiu,tkp}-1..5.json` | Paket latihan fokus per subtes. | TWK = 30 soal, TIU = 35 soal, TKP = 45 soal. |
| `index.html` | Portal utama member (Login, Dashboard, CAT, Mode Belajar, Riwayat Skor). | `const PACKAGES_META` wajib sinkron dengan `data/daftar-paket.json`. `const QUESTIONS_DB[id]` **WAJIB berupa array (`pkg["soal"]`), BUKAN objek paket utuh**. |
| `trial.html` | Halaman Try Out Gratis publik (`/trial`). | `const EMBEDDED_TRIAL_PUBLIC` wajib sinkron dengan `data/paket-trial-public.json`. `const CTA_PEMBAHASAN_URL` tetap `https://www.siappns.my.id/paket`. |
| `paket.html` | Halaman penawaran Paket Pintar & Paket Jenius. | Jangan ubah copywriting penawaran/harga kecuali diminta eksplisit oleh owner. |

### Daftar Hal yang Dilarang Disentuh Saat Update Soal
1. **URL Google Apps Script Aktif:** Dilarang keras menghapus, menimpa, atau mengosongkan nilai `MEMBER_AUTH_SCRIPT_URL` di `index.html` dan `GOOGLE_SCRIPT_URL` di `trial.html` yang sudah terpasang di repo produksi.
2. **Integrasi Riwayat Skor (`localStorage`):** Pertahankan key `cpns_skd_history_v1` dan `siappns_auth_ok_v1`. Di `trial.html`, jawaban menggunakan indeks 1-based (`state.answers[q.no]`) yang **wajib** dipetakan ke 0-based (`userAnswers[idx]`) dengan `source: 'trial_public'` agar bisa langsung dibuka pembahasannya di `index.html` setelah user login.
3. **Top Announcement Bar:** Setiap merilis paket mingguan baru, perbarui teks dan kode versi pengumuman di `index.html` (cari komentar `// UBAH KODE VERSI INI SETIAP WEEKEND SAAT UPDATE`) agar banner update muncul kembali ke member lama.

## 2. Protokol Riset Tren Soal Mingguan (YouTube & Media Sosial)

Sebelum membuat paket soal baru atau meng-upgrade soal lama, Antigravity **WAJIB** melakukan riset tren 7–14 hari terakhir dari ekosistem persiapan CPNS Indonesia (YouTube mentor CPNS populer seperti Viracun, Privat Al Faiz, Ping Lie, Sang Tutor, Fandi AP, Doseen, serta diskusi FR/HOTS di TikTok dan Threads):

1. **Cari pola soal terbaru yang sedang ramai dibahas**, khususnya:
   - **TWK:** Penalaran kasus implementatif (bukan hafalan pasal/tanggal mentah), batas wewenang lembaga negara, dilema integritas ASN, bela negara di era digital/ekonomi, serta bahasa Indonesia penalaran kalimat efektif & gagasan utama teks panjang.
   - **TIU:** Variasi terbaru Deret Angka dalam Tabel/Matriks 3×3 (termasuk bilangan negatif & tanpa header kolom), Kecukupan Data (jebakan ketaksamaan kuadrat seperti $x^2 > y^2$), Perbandingan Kuantitatif 2 variabel (`P | Q`) dan 3 variabel (`P | Q | R`), Silogisme 3 premis/negasi ekuivalen, Penalaran Analitis meja/urutan kompleks, dan Figural Matriks 3×3 / Serial / Ketidaksamaan berbasis SVG bersih.
   - **TKP:** Dilema pelayanan publik vs SOP, jejaring kerja lintas generasi, sosial budaya di lingkungan multikultural, adaptasi teknologi/AI/keamanan data di instansi, profesionalisme di bawah tekanan, dan anti-radikalisme berbasis deteksi dini & prosedural (tanpa opsi "malaikat" yang terlalu mencolok).
2. **Aturan Orisinalitas Mutlak (Anti-Plagiasi):**
   - **Dilarang keras** menyalin teks soal mentah dari video YouTube, PDF bimbel lain, atau unggahan media sosial.
   - Ambil **pola jebakan, struktur logika, dan tingkat kesulitan HOTS-nya**, lalu susun ulang skenario, angka, narasi, dan pengecoh 100% orisinal.
3. **Validasi Kurikulum Resmi (KepmenPANRB No. 674 Tahun 2026):**
   - Gunakan istilah resmi terbaru: **`Empat Konsensus Kebangsaan`** (bukan `Pilar Negara`) dan **`Adaptasi terhadap Perkembangan TIK`** (bukan hanya `TIK`).
   - Pastikan komposisi Try Out utuh selalu: **30 TWK (PG 65)**, **35 TIU (PG 80)**, **45 TKP (PG 166)** — total **110 soal**, durasi **100 menit**, skor maksimum **550**.
   - **Update Kisi-Kisi TIU 2026/2027:** Pada paket baru (mulai Paket 6 ke atas & pembaruan paket lama), **Analogi Verbal** digantikan oleh **Penalaran Induktif** (bersama Silogisme & Analitis), dan **Ketaksamaan Gambar** pada Figural digantikan oleh **Penalaran Matriks 3×3 (9 Kotak)** sehingga komposisi Figural (10–12 soal) terbagi merata ke **Serial Gambar (3–4)**, **Analogi Gambar (3–4)**, dan **Penalaran Matriks 3×3 (3–4)**.

## 2B. Acuan Baku Pola Soal dari 28 Video Pembelajaran (`Video Pembelajaran` 2026/2027)

Seluruh pembuatan paket soal baru (`paket-tryout-6+`, `latihan-*-6+`) maupun *upgrade* paket lama **WAJIB** mengacu pada pola struktur, tingkat kesulitan HOTS, dan arsitektur pengecoh hasil bedah **28 video referensi** (Privat Al Faiz, Sang Tutor, Viracun, Fandi AP, Dhedy R. Ghazali, Dedi Rizali, Agus Arta) berikut — dengan **100% narasi, angka, dan skenario orisinal**:

### A. Acuan TWK (9 Video Referensi)
1. **Format Dominan "TWK Rasa TKP" (Biner 5 vs 0):** Studi kasus 3–5 kalimat dengan 5 opsi yang seluruhnya terdengar positif dan **panjang kalimatnya setara**. Kunci ditentukan oleh ketepatan menyasar **akar masalah + konsep/pasal inti** dengan mematuhi seluruh *constraint clues* di narasi (mis. keterbatasan waktu/ruang/cadangan petugas).
2. **Pancasila — Kedudukan, Pengamalan, & Pengecoh Silang:**
   - Bedakan tegas **Dasar Negara** (*philosophische grondslag / staatsfundamentalnorm* / sumber segala sumber hukum / cita hukum / proses penyusunan UU) vs **Ideologi Negara** (filter budaya dimensi realitas–fleksibilitas / visi-misi & tujuan kesejahteraan kebijakan).
   - **Sila ke-1:** Pengecoh terkuat menyamar sebagai Sila ke-4 ("rapat bersama semua agama mengatur durasi ibadah") — ingat domain internal ibadah tidak boleh didikte acara sosial.
   - **Sila ke-2:** Sertakan konteks **kemanusiaan global/PBB/pengungsi tak tercatat** dengan pengecoh formalisme birokratis, bagi rata mekanis, dan *headcount utilitarianism*.
   - **Sila ke-4:** Fokus **deliberasi berbasis argumen & dampak**, dengan pengecoh *premature voting*, ego sektoral, mengalah tanpa diskusi, dan bagi rata populistik.
   - **Sila ke-5:** Pada kasus bantuan terbatas, bedakan **kebutuhan aktual bersih** (kunci) dari 4 indikator proksi kasar (gaji terendah, tanggungan terbanyak, giliran administratif, penurunan pendapatan).
   - Sertakan variasi **narasi panjang multi-sikap** (menanyakan 2 sila berurutan) dan **klasifikasi kombinasi nomor pernyataan (1–5 / 1–6)**.
3. **Empat Konsensus Kebangsaan, Sejarah Penalaran, & Pasal UUD Terapan:**
   - **UUD 1945:** Kasus multi-objek hierarki hukum (mis. Perda vs UU ke **MA**, UU vs UUD 1945 ke **MK**) serta penerapan pasal eksplisit (mis. Pasal 27 ayat 3, Pasal 29 ayat 2, Pasal 25A pulau terluar) **tanpa** menanyakan hafalan bunyi pasal.
   - **NKRI & Sejarah Pergerakan (Penalaran):** Perbandingan orientasi (BU pendidikan/sosial vs SDI ekonomi dagang pribumi vs IP politik/nasionalisme), jebakan **anakronisme / *phase-conflation*** (mencampur tujuan awal SDI dengan fase lintas-profesi SI), sintesis **Sumpah Pemuda × Bhinneka Tunggal Ika**, dan inklusivitas revisi Sila 1 Piagam Jakarta. Pengecoh khas: diksi asimilatif/penyeragaman (*"menghapus/meninggalkan identitas daerah"*, *"menyeragamkan"*).
   - **Jebakan "Niat Baik vs Pelanggaran Prinsip" & Opsi Teknis:** Bangun kasus kebijakan berniat baik (target/efisiensi) yang melanggar prinsip konstitusi, dengan 2–3 pengecoh teknis (anggaran, waktu, target).
4. **Integritas (3 Arketipe Resmi + *Defect-Hunting*):**
   - **Keteladanan Tokoh Sejarah:** Fokus **alasan moral ("tindakan & mengapa")**, bukan fakta biografi/prestasi (mis. Habibie pulang mengabdi, Hatta mundur 1956 demi kemandirian prinsip dengan pengecoh "serahkan ke musyawarah"); gunakan juga **Anti-Stereotype Tokoh** (tokoh sama, *framing* beda → Adil vs Peduli).
   - **Dilema ASN & *Temporal Clause Trap*:** 2 tindakan berurutan dikunci jendela waktunya (*"setelah mengakui kelalaiannya"* → **Tanggung Jawab**, bukan Jujur) dengan format opsi `[Nilai] + [Alasan kontekstual]`, dan respons ideal **Proaktif + Prosedural (sesuai SOP)**.
   - **Daftar Bernomor *Defect-Hunting* (5–6 Pernyataan):** 4–5 pernyataan integritas absolut + 1–2 pernyataan positif yang disabotase **klausa kondisional** (*"hanya ketika diawasi"*, *"selama menguntungkan unit"*, *"khusus bagi yang dikenal"*).
5. **Bela Negara (`27 Bela, 30 Hankam`, `CI-SA-SE-RE-KE`, & Kedaulatan):**
   - **Batas Pasal 30 vs Pasal 27(3) (Daftar Bernomor):** Pisahkan peran hankam/keamanan (Pasal 30: pelatihan bela negara, siskamling, lapor aparat, Komcad) dari bela negara non-hankam (Pasal 27(3): pajak, relawan sosial, profesi) — masukkan **Menwa/Komcad** sebagai jebakan fisik vs nonfisik.
   - **Presisi Konsep & Profesi ASN:** Bedakan *hakikat* (kesadaran hak & kewajiban) vs *landasan konstitusional* (UUD 1945) vs *landasan idiil* (Pancasila); kunci pada **peran spesifik ASN** (sumpah jabatan/kesediaan ditempatkan di mana saja) bukan perilaku warga umum.
   - **5 Nilai `CI-SA-SE-RE-KE` & Kasus Kedaulatan/Perbatasan:** Bedakan lewat "objek utama yang dibela"; pakai kasus nyata (maritim/*illegal fishing*, pulau terluar Pasal 25A, siber/hibrida) dengan jebakan *right-head/wrong-tail* (kepala benar, jenis ancaman di ekor salah), relokasi penduduk pulau terluar, atau respons militeristik/ekstrem atas masalah nonmiliter.
   - **Tangga Bukti Perilaku:** *jelaskan/paham < antusias/daftar < simulasi < rencana tertulis < aksi nyata berkelanjutan secara mandiri*.
   - **Kuota Soal Negatif Wajib:** Minimal **3–4 soal per paket TWK (10–15%)** memakai pertanyaan negatif (*"kurang sesuai"*, *"tidak mencerminkan"*, *"kecuali"*).
6. **Bahasa Indonesia / Bahasa Negara (6 Sub-Materi Wajib):**
   - Rotasikan seluruh 6 sub-materi tiap paket: **(1) Kalimat Utama** (deduktif vs induktif bertanda *oleh karena itu/dengan demikian*), **(2) Ide Pokok** (distraktor: kalimat penjelas benar + saran ekstrinsik), **(3) Kesimpulan Paragraf** (jebakan kata mutlak *hanya/pasti/satu-satunya*), **(4) Ejaan EYD V & Kata Baku** (`di-` vs `di`, koma anak kalimat mendahului induk, larangan `:` setelah *seperti/meliputi/yaitu*, kapital jabatan, partikel `pun`), **(5) 6 Jenis Kalimat Tidak Efektif** (jamak ganda, pleonasme, subjek kabur preposisi awal, ketidaksejajaran imbuhan, tak logis, keterangan berlebih), dan **(6) Kutipan Cerpen** (kontraskan **Nilai Moral** [sikap batin pribadi tokoh] vs **Nilai Sosial** [interaksi antarmasyarakat]).

### B. Acuan TIU (16 Video Referensi)
1. **Analisis Tabel Data (WAJIB HADIR 3–4 SOAL PER PAKET TIU — Tipe Baru Paling Kritis!):**
   - Berbeda dari Deret Angka dalam Tabel, soal ini menyajikan **tabel data operasional/statistik (SVG bersih tanpa header gelap)** dalam 3 tier:
     - *Tier 1 (Cepat):* Seleksi multi-syarat (`≥` dan `≤`), rasio total 2 baris (`P : Q`) dengan baris pengecoh, persentase kenaikan tertinggi (buat 2–3 baris berselisih absolut sama!), dan rata-rata tabel dengan 1 sel hilang (`x`, diselesaikan pakai trik deviasi).
     - *Tier 2 (Optimasi):* Diskon/komisi nominal terbesar (`Harga × %`, pemenang bukan pemegang harga tertinggi maupun `%` tertinggi) serta optimasi biaya multi-komponen (biaya per jam + biaya tetap sekali bayar + biaya tambahan bersyarat + **1 *hard constraint* kapasitas** yang mendiskualifikasi opsi termurah).
     - *Tier 3 (HOTS SKD 2026):* **Produktivitas Efektif** `(Total / Jam) × (100% - %Cacat)` (termasuk 1–2 angka desimal bersih seperti `7,5` atau `2,5`) dan **Efektivitas Total 3-Faktor** `Peserta × %Selesai × (Sesudah - Sebelum)` di mana 3 pengecoh masing-masing juara di 1 kolom tunggal, sementara pemenangnya seimbang di ketiga faktor.
2. **Hitung Cepat Model Terbaru 2026 (2 Pola Baru Wajib Hadir!):**
   - **Estimasi / Aproksimasi (*"Hasil yang paling mendekati..."*):** Rancang `(A × B) / C` di mana `A` kelipatan bersih `C` (exact-first lalu bulatkan ke ratusan terdekat, mis. `(110×79)/22 = 395 ≈ 400`) ATAU `C` terpaut `±1` dari pembagi bersih (mis. `750×28/69`, dekati `69≈70` → `300`). Hindari titik tengah `.5` yang ambigu (mis. jangan jatuh tepat di `850`).
   - **Kesetaraan Operasi 3 Digit (`A×B = C×D` & `A:B = C:D`):** 5 opsi pasangan operasi 3 digit; rancang 1 pasangan tepat setara & 1–2 pengecoh berangka satuan sama-sama `0` agar menguji trik pecahan pembanding + coret `0` + penyederhanaan + cek digit belakang.
3. **Perbandingan Kuantitatif 2 & 3 Data (Opsi Berskala & Bertanda Negatif!):**
   - Gunakan konversi satuan (`ton/kuintal/kg`, `lusin/kodi/gross/rim`, `jam/menit`), pecahan–desimal, dan **3 data (`P, Q, R`)**.
   - **Hilangkan opsi gamblang `X > Y` secara berkala:** gunakan **opsi berskala** (`5P = 6Q` dengan pengecoh koefisien tertukar `6P = 5Q`; `3X < 4Y` meski `X > Y`) dan **pertidaksamaan bertanda negatif** (`X = +1/12`, `Y = -1/12` → kunci `-X > 2Y`, pengecoh fatal `-X < 2Y`).
4. **Kecukupan Data / Data Sufficiency (Minimal 2–3 Soal per Paket — Bunglon Soal Cerita & SPLDV):**
   - Bungkus Soal Cerita (Perbandingan Senilai → kunci **D**; SPLDV `A+B` & `A=kB` → kunci **C** vs dependen → **E**) dan Ketaksamaan ke dalam format 2 pernyataan `(1)` & `(2)` dengan opsi baku A–E.
   - Wajib mencakup **"Berapakah...?"** (nilai tunggal pasti; jebakan `x² = 25` → 2 nilai → tidak cukup) dan **"Apakah...?"** (konsisten **pasti YA** *ataupun* **pasti TIDAK** = **CUKUP**; jebakan terbesar: *"pasti TIDAK"* dikira tidak cukup, serta *overlap rentang*).
5. **Silogisme 2 & 3 Premis + Format Evaluasi 2 Kesimpulan:**
   - Wajib masukkan 3 arketipe 3-premis: (a) **Rantai Universal + Modus Tollens Individu** (nama orang wajib muncul di kesimpulan), (b) **Rantai Universal + Irisan Partikular** (`Semua A→B, Semua B→C, Sebagian A=D` → `Sebagian D=C`), (c) **Universal + Kuantor Negatif *"Tidak ada"* + Partikular**.
   - Wajib sertakan minimal **2 soal format Evaluasi 2 Kesimpulan (`Kesimpulan (1)` & `Kesimpulan (2)`)** per paket. Pengecoh baku: konversi ilegal (`A→B` dibalik `B→A`), *overclaim* `"Semua"`, masih memuat *middle term*, atau menyisipkan fakta luar premis.
6. **Penalaran Analitis HOTS (3–4 Soal per Paket — Variasikan 6 Arketipe):**
   - Jangan monoton di Meja Bundar/Antrean saja — rotasikan seluruh 6 arketipe: *(1) Urutan/Peringkat, (2) Penjadwalan hari/shift, (3) Seleksi Masuk/Keluar, (4) Pencocokan atribut, (5) Denah Spasial grid, (6) Kekerabatan/Silsilah*.
   - Letakkan 1 *anchor clue* / larangan (`X`) di **akhir paragraf**, bedakan blok menempel (*"tepat di atas/sebelah"*) vs relasi non-adjacent (*"di antara/sebelum"*), dan variasikan pertanyaan **"Pasti Benar" (*constrained slot*)**, **"Tidak Mungkin"**, dan **"Banyak Kemungkinan"**.
7. **Pola Bilangan / Deret & Soal Cerita Berbalik Nilai:**
   - Deret: variasikan 2 larik, bertingkat, **deret pecahan**, deret huruf→angka, dan deret dalam tabel/matriks.
   - Soal cerita proyek berbalik nilai (pekerja mundur/terhenti `k` hari): variasikan target tanya antara **sisa hari**, **hari keterlambatan**, **tambahan pekerja**, dan **total durasi** (pasang hasil variasi lain sebagai pengecoh).
8. **Figural HOTS 2026/2027 (10–12 Soal: Serial 3–4, Analogi 3–4, Matriks 3×3 / 9 Kotak 3–4):**
   - **Matriks 3×3 (9 Kotak):** Variasikan 5 mekanisme: (a) **siluet asimetris organik** 3 atribut simultan (jumlah 1–2–3, warna putih/abu/hitam, orientasi CW/CCW/180°), (b) **Superposisi Boolean XOR** (`K1 ⊕ K2 = K3`, elemen sama saling menghapus), (c) **Rotasi percepatan sudut** (`+45° → +90° → +135°`), (d) **Concentric Layer Cycling** (3 bangun bersarang bertukar lapisan luar↔tengah↔dalam), dan (e) **Compound XOR + Dual Latin-Square** (warna & arah unik per baris).
   - **Serial Gambar 5–6 Kotak:** Variasikan **`?` di kotak ke-4**, **3–4 siklus asinkron** (periode 2, 3, 4), **rotasi +135° *wrap-around***, **jumlah elemen Fibonacci (`1,1,2,3,5`)**, **langkah & rotasi bergantian (`1/2 ↔ 1`) + warna `AABBCC`**, dan **Pola Lompat (sub-seri ganjil vs genap terpisah)**.
   - **Analogi Gambar (`G1:G2 :: G3:?`):** Variasikan transformasi majemuk: translasi + inversi warna, **penambahan sisi poligon (`n → n+1`)**, **Cross-Swap Sisi Poligon ↔ Jumlah Titik**, dan **Color-Keyed Rule** (Hitam = putar 90°, Putih = cermin, Abu-abu = diam).
   - *(Jika menyertakan Ketidaksamaan untuk latihan penguatan mata: pakai jebakan **Chirality/pencerminan asimetris** atau **rusaknya pasangan relasional**, bukan sekadar beda warna mencolok).*

### C. Acuan TKP (3 Video Referensi — Tajam di Pembeda Skor 5 vs 4)
1. **Sosial Budaya (Jurus BUDAYA — 3 Pilar):**
   - Pembeda 5 vs 4 wajib tajam di 3 sumbu: *inisiatif belajar mandiri* (5) vs *adaptasi pasif* (4); *sinergi penuh kearifan lokal + SOP formal* (5) vs *terapkan SOP sambil menghormati tradisi tanpa integrasi* (4); *intervensi struktural kerja menyasar akar klik* (5) vs *kegiatan keakraban sosial tidak langsung* (4).
   - Pengecoh *false virtue* (skor 1–2): menyeragamkan "demi kenyamanan bersama" (egosentris halus), kaku SOP tanpa empati, atau *over-accommodating* tradisi hingga mengorbankan akuntabilitas formal.
2. **Jejaring Kerja (BerAKHLAK Kolaboratif + 3 Saringan):**
   - Kunci **Peran/Otoritas**, **Skala Hambatan** (1 orang → pendekatan personal; banyak pihak → forum; sistemik → benahi sistem; **darurat besok → selesaikan krisis operasional dulu sebelum usul sistemik!**), dan **Tindakan Konkret**.
   - Pengecoh autentik (skor 1–4): *One Man Show*, *Salah Skala*, *Dominasi Sejawat*, *Kolaborasi Semu*, *Zona Nyaman*, kalimat *"Saya sadar... tetapi..."*, syarat *"jika/apabila/asalkan"*, *salah sasaran* (terlalu umum/melenceng — khas skor 4), *kalimat kosong*, *motif keliru* (cari validasi/takut teguran), dan *"buat soal dalam soal"* (mengasumsikan fakta tak tertulis).
3. **Profesionalisme (Ketuntasan & Kualitas Tanpa Kompromi):**
   - Pembeda 5 vs 4: **aksi simultan menangani 2 akar krisis sekaligus** (5) vs sekuensial/rapat lamban (4/3); **koordinasi alur atasan + kontinuitas tugas** (5) vs delegasi ke rekan tanpa lapor pimpinan (4); **selesaikan tugas utama mendesak dulu baru ikuti agenda sekunder** (5) vs pecah fokus/korbankan kualitas (4/2); **teguran sopan langsung menegaskan norma kerahasiaan** (5) vs imbauan umum/mencatat pasif (4/2).
   - *Red flag* skor rendah: frasa kompromi kualitas (*"meskipun hasil tidak maksimal"*, *"meskipun terlambat"*, *"tanpa persiapan matang"*), menggeser jadwal organisasi demi kepentingan pribadi, dan lepas tanggung jawab.

## 3. Skema JSON Wajib & Aturan Anti-Bias Soal

### Struktur Item JSON per Subtes
Setiap objek di dalam array `"soal"` wajib memiliki field lengkap berikut:

- **TWK & TIU:** `no` (integer berurutan mulai 1), `subtes` (`"TWK"` atau `"TIU"`), `topik` (string sesuai kisi-kisi 2026), `soal` (string jelas & bebas typo), `opsi` (objek `{"A": "...", "B": "...", "C": "...", "D": "...", "E": "..."}`), `kunci` (`"A"`–`"E"`), `inti_soal` (1 kalimat ringkas inti masalah), `trik_cepat` (rumus/pola cepat `<30 detik`), `pembahasan` (format Mentor-Based 4 bagian), opsional `svg` (string `<svg ...>...</svg>` valid jika soal memakai tabel/diagram/figural), dan opsional `opsi_svg` (objek `{"A": "<svg ...>", ..., "E": "<svg ...>"}` khusus soal TIU Figural yang opsinya berupa gambar terpisah).
- **TKP:** Sama dengan di atas, **wajib** ditambah `skor_opsi` (objek `{"A": 1..5, "B": 1..5, "C": 1..5, "D": 1..5, "E": 1..5}` dengan nilai 1, 2, 3, 4, 5 masing-masing muncul tepat satu kali) dan `kunci` **wajib sama persis** dengan huruf yang memiliki skor `5`.

### Aturan Anti-Bias & Kualitas Konstruksi Soal
1. **Keseimbangan Kunci Jawaban A–E:** Dalam 1 paket, distribusi huruf `A`, `B`, `C`, `D`, `E` harus seimbang (~18–22% per huruf). Hindari 3 huruf kunci yang sama muncul berturut-turut.
2. **Panjang Opsi Seimbang (Anti-Tebak — Wajib Lolos Ambang Statistik!):** Opsi benar/skor 5 **TIDAK BOLEH** selalu yang paling panjang, paling sopan, atau paling klise (terutama di TWK dan TKP). **Batas ketat audit statistik:** dalam 1 paket, proporsi soal di mana kunci TWK atau skor 5 TKP merupakan opsi terpanjang **wajib ≤ 30%** (target ideal **18–25%**, bukan 45–65%!). Pengecoh (termasuk opsi skor 4/3) wajib dibuat setara panjang dan detailnya.
3. **Kalibrasi TKP Realistis:** Opsi skor `5` dan skor `4` harus sama-sama terdengar positif/masuk akal, namun dibedakan secara tajam oleh **teori pelayanan/regulasi ASN** (misal: solusi sistemik & proaktif vs sekadar responsif pasif; patuh prosedur & transparan vs kompromi informal). Targetnya peserta tidak mudah mendapat skor sempurna 225 secara instan.
4. **Ketajaman Matematika TIU:** Setiap soal hitung, deret, matriks, perbandingan kuantitatif, dan silogisme **wajib diverifikasi ulang menggunakan skrip Python (`assert`)** sebelum disimpan ke JSON. Dilarang mengira-ngira hasil hitung di kepala.
5. **Konsistensi & Standar Visual SVG (Gaya CAT BKN Minimalis):**
   - Jika narasi soal menyebut *"Perhatikan tabel berikut"*, *"Perhatikan gambar berikut"*, atau *"Matriks 3×3"*, field `svg` **WAJIB ada** dan berisi `<svg viewBox="...">` yang responsif (`width="100%"`, tidak terpotong di layar HP) serta valid XML (wajib escape `&lt;`, `&gt;`, `&amp;`).
   - Label di dalam SVG (misalnya `Gambar A` sampai `Gambar E`, atau kolom `P | Q | R`) harus 100% identik dengan teks di `opsi` dan `pembahasan`.
   - **Tanpa Blok Judul Hitam/Navy di Atas Tabel:** Dilarang memasang bar/header judul berwarna gelap (hitam/navy seperti `#0f172a`/`#1e293b`) di atas tabel pada soal mana pun. Tabel cukup langsung dimulai dari baris header kolom yang bersih dan minimalis ala CAT BKN (latar terang `#f8fafc`/`#eff6ff`, garis batas tipis `#cbd5e1`).
   - **Dilarang Membocorkan Rumus/Metode/Kunci di Visual:** Dilarang keras menulis petunjuk topik, jenis rumus, atau langkah hitung di dalam tabel maupun gambar (misalnya `(PERBANDINGAN BERBALIK NILAI)`, `12 + ? staf`, `Median Skor = 9`, `Pola Garis Lurus vs Lengkung`, atau label sudut rotasi `0°/90°/180°`).
   - **Anti-Redundansi Visual (Hanya Tambah Jika Bernilai Tambah):**
     - Soal cerita singkat (1–3 kalimat) yang aslinya di CAT BKN tidak memakai tabel/diagram (seperti perbandingan berbalik nilai, susul-menyusul, umur, diskon-modal, tangki keran, maupun narasi TWK singkat) **TIDAK BOLEH** diberi field `svg` tempelan — biarkan teks soal murni.
     - Soal Kecukupan Data non-geometri atau Perbandingan Kuantitatif yang hanya mengulang narasi teks soal ke dalam kotak/tabel tanpa nilai tambah visual **DILARANG** memakai tabel redundan (kecuali format kolom `P | Q` atau `P | Q | R` murni tanpa mengulang narasi panjang).
   - **Wajib Diagram Geometri Asli (Bukan Tabel Teks):** Soal geometri (misalnya persegi panjang `ABCD`, segitiga, lingkaran, sudut) **WAJIB** digambar sebagai diagram bangun datar SVG asli (dengan label titik sudut rapi seperti `A, B, C, D` serta tanda siku-siku/diagonal yang relevan) tanpa membocorkan angka ukuran yang sedang ditanyakan atau diuji dalam pernyataan.
   - **Standar Opsi Gambar (`opsi_svg`) untuk Soal TIU Figural:**
     - Untuk soal TIU Figural yang pilihan jawabannya berupa gambar terpisah (Serial, Analogi, Pencerminan/Rotasi, Matriks 3×3), **WAJIB** gunakan field `opsi_svg` bertipe objek `{"A": "<svg ...>", "B": "<svg ...>", "C": "<svg ...>", "D": "<svg ...>", "E": "<svg ...>"}` di samping tetap mengisi `opsi` teks (dipakai sebagai `aria-label`/`title` aksesibilitas serta caption pada halaman Review).
     - `index.html` (mode ujian & review) dan `trial.html` otomatis merender `opsi_svg` sebagai grid kartu gambar A–E yang responsif dan dapat diklik langsung.
     - **Pengecualian:** Jangan pasang `opsi_svg` jika opsi hanya berupa angka hitungan (mis. hitung kubus bertumpuk), label sisi/huruf (mis. jaring-jaring kubus), pernyataan verbal, atau jika kelima gambar A–E sudah tergabung di dalam `svg` utama soal (mis. soal ketidaksamaan gambar A–E).
     - **Akurasi Geometri & Konsistensi:** Kelima SVG di `opsi_svg` wajib unik (tidak ada gambar ganda), valid XML (`xmlns="http://www.w3.org/2000/svg"`, `viewBox` konsisten dengan stimulus, escape `&lt;`, `&gt;`, `&amp;`), memakai palet warna/ketebalan garis yang selaras dengan `svg` stimulus, dan 100% akurat secara geometri sesuai `opsi[A..E]`, `kunci`, dan `pembahasan`.

## 4. Standar Pembahasan "Mentor-Based & Ramah Pemula dari Nol"

Pembahasan harus terasa seperti dijelaskan langsung oleh **mentor CPNS terbaik di YouTube**: runtut, logis, membumi, berbasis teori/regulasi/matematika yang sahih, mudah dipahami pemula dari nol, dan rapi dibaca di layar HP (gunakan baris baru `\n` karena portal merender dengan `whitespace-pre-line`).

### Format Wajib TIU (4 Bagian)
```text
1. Inti Soal:
[Jelaskan 1-2 kalimat apa yang sebenarnya ditanyakan dan jenis polanya.]

2. Alur Nalar Langkah demi Langkah:
[Uraikan perhitungan/deduksi dari nol secara transparan. Tulis angka/rumus/premis dengan jelas sampai ketemu jawaban akhir yang persis sama dengan teks opsi kunci.]

3. Jebakan Umum:
[Jelaskan kesalahan hitung, salah baca premis, atau asumsi keliru yang paling sering membuat peserta memilih pengecoh.]

4. Kunci Pola (<30 Detik):
[Ringkasan cara mengenali pola serupa dengan cepat saat ujian CAT asli.]
```

### Format Wajib TWK (4 Bagian)
```text
1. Kata Kunci Kasus/Teks:
[Sorot frasa/fakta krusial di dalam soal yang menjadi penentu arah jawaban.]

2. Penjelasan Konsep Sederhana:
[Jelaskan dasar teori, asas ketatanegaraan, nilai Pancasila/UUD 1945/Bhinneka Tunggal Ika/NKRI, atau kaidah PUEBI/EYD V dengan bahasa sederhana yang mudah dipahami pemula.]

3. Bedah Eliminasi Opsi Salah:
[Wajib membedah SEMUA 4 opsi selain kunci satu per satu, menjelaskan mengapa masing-masing salah/kurang tepat sesuai konteks soal.]

4. Pegangan Pola HOTS:
[Prinsip singkat agar peserta tidak terkecoh soal TWK penalaran serupa di ujian asli.]
```

### Format Wajib TKP (3 Bagian)
```text
1. Aspek & Prinsip ASN Ideal:
[Sebutkan aspek TKP (Pelayanan Publik / Jejaring Kerja / Sosial Budaya / Adaptasi terhadap Perkembangan TIK / Profesionalisme / Anti-Radikalisme) dan prinsip utama ASN/Core Values BerAKHLAK yang diuji.]

2. Bedah Perbandingan Skor (5 sampai 1):
[Uraikan berurutan dari Skor 5 ke Skor 1, sebutkan huruf opsinya dengan akurat, dan jelaskan secara nalar mengapa opsi skor 5 mengungguli skor 4 hingga skor 1.]

3. Kata Kunci Skor Tinggi vs Red Flag:
[Daftar singkat indikator sikap bernilai tinggi vs sinyal bahaya (red flag) yang wajib dihindari di soal bertema sama.]
```

### Aturan Konsistensi Huruf Opsi & Kebersihan Merek (Sangat Kritis)
- Setiap kali menyebut huruf opsi `(A)`–`(E)` di dalam `pembahasan` maupun `trik_cepat`, huruf tersebut **WAJIB 100% cocok** dengan isi teks di `opsi[huruf]` dan `kunci` (atau `skor_opsi` untuk TKP).
- **Wajib Gaya Mentor SIAP PNS (0 Nama Bimbel Kompetitor):** Adopsi penuh gaya pengajaran terbaik dari video mentor CPNS (runtut dari nol, visual coretan buram, penegasan eksplisit `Kesimpulan Mentor: Opsi [kunci]` di akhir TWK Bagian 2, serta blok `Pembeda Tajam Mentor (Skor 5 vs Skor 4)` di TKP Bagian 2), namun **DILARANG menyebut nama merek/kreator bimbel lain** (seperti Privat Al Faiz, Sang Tutor, Viracun, Fandi AP, dll.) di dalam teks soal, `trik_cepat`, `pembahasan`, maupun `deskripsi` paket produksi.
- Jika opsi pernah diacak ulang (*shuffle*), seluruh referensi huruf di `kunci`, `skor_opsi`, `trik_cepat`, dan `pembahasan` wajib ikut diperbarui dan diaudit ulang.

## 5. Protokol Audit & Self-Healing Soal Lama

Setiap kali Antigravity diminta menambah soal baru **atau** melakukan pemeliharaan paket lama, jalankan juga **audit kualitas substansi** terhadap soal yang disentuh/diminta. Perbaiki langsung jika ditemukan salah satu cacat berikut:

1. **Soal Tidak Nalar / Ambigu:** Premis tidak lengkap, terdapat lebih dari 1 jawaban benar pada TWK/TIU, atau data angka tidak konsisten.
2. **Pembahasan Tidak Berbasis Teori / Tidak Standar Mentor:** Pembahasan terlalu pendek (`< 600` karakter), hanya mengulang teks kunci jawaban (*"Karena opsi B paling tepat"*), tidak memakai struktur 4 bagian (TWK/TIU) atau 3 bagian (TKP), atau keliru mengutip konsep/regulasi/rumus.
3. **Trik Cepat Kosong atau Menyesatkan:** `trik_cepat` hanya basa-basi, tidak aplikatif `<30 detik`, atau menunjuk huruf opsi yang salah.
4. **Soal Terlalu Dangkal / Ketinggalan Tren 2026:** Soal TWK hafalan mentah tanpa konteks kasus, atau soal TKP yang opsi skor 5-nya terlalu klise sehingga langsung ketebak tanpa mikir.
5. **Visual Hilang atau Rusak:** Soal menyebut gambar/tabel tapi tidak punya `svg`, atau tag `<svg>` tidak tertutup rapi.

Setiap perbaikan soal lama wajib dicatat ringkas dalam laporan akhir Antigravity (Nomor soal, nama file, masalah yang ditemukan, dan ringkasan perbaikan).

## 6. Checklist & Audit Forensik Wajib Sebelum Push (Zero-Error Gate)

Sebelum menyatakan tugas selesai, Antigravity **WAJIB** menjalankan skrip verifikasi Python di lokal repo untuk memastikan seluruh poin berikut **0 error**:

1. **Integritas JSON & Jumlah Soal:** Semua file di `data/*.json` valid JSON; Try Out = 110 soal (`30 TWK + 35 TIU + 45 TKP`), Latihan TWK = 30, TIU = 35, TKP = 45; penomoran `no` urut `1..N` tanpa lompat/duplikat.
2. **Validitas Kunci & Skor:**
   - Semua soal memiliki 5 opsi lengkap (`A`–`E`) tidak kosong dan tidak duplikat.
   - `kunci` valid (`A`–`E`). Untuk TKP, `set(skor_opsi.values()) == {1, 2, 3, 4, 5}` dan `skor_opsi[kunci] == 5`.
3. **Audit Huruf Opsi Basi:**
   - Cek akhir kalimat dan isi `trik_cepat` serta `pembahasan`: tidak boleh menyebut huruf selain `kunci` sebagai jawaban benar.
   - Cek TWK Bagian 3: tepat 4 opsi salah (selain `kunci`) dibedah.
   - Cek TKP Bagian 2: urutan skor 5→4→3→2→1 menyebut huruf opsi yang 100% identik dengan `skor_opsi`.
4. **Audit Istilah, Anti-Bias Panjang Opsi, & Kualitas Pembahasan:**
   - 0 kemunculan istilah usang (`Pilar Negara`, label topik `TIK -` tanpa `Adaptasi terhadap Perkembangan TIK`).
   - **Audit Anti-Bias Panjang Opsi (khusus paket baru & paket yang diperbarui):** rasio `opsi terpanjang == kunci` pada TWK dan `opsi terpanjang == skor 5` pada TKP **wajib ≤ 30%**.
   - **Audit Cakupan Tren 2026/2027 (paket baru):** tiap paket TIU/TO baru wajib memuat minimal **3 soal Analisis Tabel Data**, **1–2 soal Hitung Cepat Estimasi (*"paling mendekati"*)**, **1–2 soal Kesetaraan Operasi 3 Digit**, **2 soal Perbandingan Kuantitatif (termasuk opsi berskala/bertanda negatif & 3 data)**, **2 soal Kecukupan Data** (termasuk tipe *"Apakah...?"* pasti TIDAK & SPLDV), **2 soal Silogisme Evaluasi 2 Kesimpulan**, **3–4 soal Matriks Figural 3×3**, **3–4 soal Serial Gambar** (termasuk `?` di kotak ke-4 / pola lompat), **3–4 soal Analogi Gambar**; dan tiap paket TWK/TO baru wajib memuat minimal **3 soal pertanyaan negatif** (*kurang sesuai / kecuali*), **1–2 soal Integritas *defect-hunting* / tokoh**, serta cakupan merata **6 sub-materi Bahasa Indonesia (termasuk Cerpen Nilai Moral vs Sosial)**.
   - Semua soal di file member memiliki `inti_soal`, `trik_cepat`, dan `pembahasan` lengkap mengikuti format Mentor-Based.
5. **Audit Visual SVG & `opsi_svg`:** Setiap soal yang menyebut tabel/gambar/matriks memiliki `<svg` dan `</svg>` yang valid XML (`&lt;`, `&gt;`, `&amp;` ter-escape); label gambar cocok dengan opsi; **0 header blok gelap (hitam/navy)** di atas tabel; **0 spoiler rumus/metode/sudut** di dalam SVG; soal geometri memakai diagram bangun datar asli (bukan tabel teks); dan setiap `opsi_svg` memiliki tepat 5 SVG unik (`A`–`E`) yang valid XML, ber-`viewBox`, serta 100% cocok dengan `opsi`, `kunci`, dan `pembahasan`.
6. **Sinkronisasi HTML & Keamanan Trial:**
   - `index.html`: `PACKAGES_META` cocok dengan `data/daftar-paket.json`; setiap entri di `QUESTIONS_DB` adalah `list` (`isinstance(v, list)`), bukan `dict`; jumlah paket `ready` sesuai.
   - `trial.html` & `data/paket-trial-public.json`: 0 field `pembahasan`, `trik_cepat`, `inti_soal`; seluruh `svg` dan `opsi_svg` dari `paket-trial-full.json` terbawa utuh.
   - `MEMBER_AUTH_SCRIPT_URL` (`index.html`) dan `GOOGLE_SCRIPT_URL` (`trial.html`) tetap sama persis seperti sebelum edit (tidak terhapus/tertimpa).

## 7. Template Prompt Siap Pakai untuk Google Antigravity

### Prompt A — Rilis Paket Baru Mingguan (Berbasis Tren YouTube/Sosmed Terbaru)
```text
Baca dan patuhi 100% aturan di README_ATURAN_SOAL.md.
Tugas minggu ini: Rilis paket [NAMA PAKET, misal: latihan-tiu-4 / tryout-skd-5].
1. Riset dulu tren soal CPNS SKD 2026 terbaru dalam 7-14 hari terakhir yang ramai dibahas mentor CPNS di YouTube, TikTok, dan Threads.
2. Susun soal 100% orisinal (dilarang copy-paste) sesuai KepmenPANRB No. 674/2026, lengkap dengan SVG bersih jika ada tabel/matriks/figural, serta verifikasi semua hitungan TIU dengan Python assert.
3. Tulis pembahasan format Mentor-Based & Ramah Pemula dari Nol + trik cepat <30 detik, dengan distribusi kunci A-E seimbang.
4. Update data/daftar-paket.json, sinkronkan PACKAGES_META, QUESTIONS_DB (wajib array pkg["soal"]), dan Top Announcement Bar di index.html tanpa menyentuh MEMBER_AUTH_SCRIPT_URL.
5. Jalankan skrip audit forensik Python (Zero-Error Gate) sampai 0 error, lalu laporkan hasil auditnya sebelum push.
```

### Prompt B — Audit & Perbaiki Soal Lama yang Kurang Nalar / Belum Standar Mentor
```text
Baca dan patuhi 100% aturan di README_ATURAN_SOAL.md.
Audit mendalam file [NAMA FILE, misal: data/paket-tryout-1.json]:
1. Cek satu per satu apakah ada soal yang ambigu, terlalu mudah/hafalan mentah, salah hitung, atau pembahasannya kurang nalar / tidak berbasis teori / tidak sesuai standar mentor CPNS YouTube.
2. Perbaiki langsung soal, kunci, trik_cepat, pembahasan, dan SVG yang bermasalah (pastikan kunci A-E tetap seimbang dan tidak ada huruf opsi basi).
3. Sinkronkan ulang ke index.html (dan trial.html + paket-trial-public.json jika menyentuh paket trial, tanpa membocorkan pembahasan/trik_cepat/inti_soal dan tanpa mengubah URL Apps Script).
4. Jalankan audit forensik Python sampai 0 error dan tampilkan tabel daftar nomor soal yang diperbaiki beserta alasannya.
```
