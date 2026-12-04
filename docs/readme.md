PRD - Prediksi Hujan Harian Semarang
Data: SACA&D blended, Stasiun Klimatologi Semarang (STAID 133), curah hujan harian 1980–2025 Format kerja: Jupyter Notebook (.ipynb), 6 minggu, 1 notebook per minggu Status: semua notebook sudah dijalankan; hasil ada di bagian 9
1. Ringkasan & Tujuan
Membangun dan mengevaluasi model yang memprediksi kelas curah hujan hari berikutnya (t+1) di Semarang hanya dari riwayat hujan stasiun itu sendiri, dengan prosedur yang bersih dari kebocoran data dan pelaporan hasil yang jujur.
Asumsi (silakan koreksi): karena tujuan spesifik belum dinyatakan, PRD ini mengasumsikan proyek prediksi hujan harian 1 hari ke depan dengan evaluasi klasifikasi (itulah mengapa confusion matrix dipakai). Jika tujuan Anda berbeda (misalnya analisis tren, ekstrem, atau prediksi bulanan), struktur minggu dan aturan di bawah tetap berlaku; target dan fitur saja yang diganti.
Tujuan terukur
• G1. Dataset bersih dan terdokumentasi, dengan keputusan kualitas data yang bisa diaudit.
• G2. Model 4 kelas yang dibandingkan secara adil terhadap baseline (persistensi dan klimatologi).
• G3. Laporan evaluasi dengan confusion matrix, interval kepercayaan, dan batasan yang tertulis jelas.
Bukan tujuan: sistem peringatan dini operasional, prediksi multi-stasiun, atau prediksi lebih dari 1 hari.
2. Temuan Data (hasil audit Minggu 1)
• 16.802 hari (1980-01-01 s/d 2025-12-31), kalender lengkap, tanpa tanggal duplikat.
• 29,8% nilai hilang (kode -9999 / Q_RR=9). Hilangnya tidak merata: 2015–2025 hampir seluruhnya kosong (tahun 2016, 2017, 2021–2025 sekitar 100%), 1981 hilang 65%.
• Hanya 30,8% hari adalah hari hujan (≥1 mm); distribusi sangat miring.
• Data blended dari 3 sumber (SOUID 996839, 102002, 996837).
• 9 nilai ≥300 mm/hari semuanya berflag valid (Q_RR=0), beberapa di musim kemarau (mis. 900 mm pada 23 Agustus 1992). Flag kualitas bawaan tidak menangkapnya.
• Konsekuensi: periode pemodelan efektif hanya 1980, 1982–2014 (tahun dengan missing ≤50%).
3. Definisi Masalah
Unit prediksi: satu hari. Fitur dihitung dari data hingga hari t; target adalah kelas hujan hari t+1.
Kelas
Rentang (mm/hari)
Catatan
0 Tidak hujan
<1
ambang hari hujan WMO
1 Ringan
1 – <20

2 Sedang
20 – <50

3 Lebat+
≥50
gabungan lebat dan sangat lebat (≥100 mm hanya sekitar 0,3% data)
Ambang mengacu pada konvensi umum BMKG/WMO dan dapat diubah di satu tempat (class_definition.json); verifikasi ke ambang resmi BMKG sebelum publikasi.
Target tambahan: biner hujan/tidak (≥1 mm) untuk baseline.
Split kronologis (wajib): train 1980–2004 | val 2005–2009 | test 2010–2014. Baris yang tanggal targetnya menyeberang batas split dibuang.
4. Ruang Lingkup
Termasuk: audit data, pembersihan, rekayasa fitur dari riwayat hujan, baseline, 3 model (Logistic Regression, Random Forest, HistGradientBoosting), evaluasi, laporan.
Tidak termasuk: data eksternal (ENSO, SST, satelit, reanalysis), deep learning, stasiun lain, penyebaran (deployment).
5. Aturan Agent: Boleh dan Tidak Boleh
BOLEH
• Membaca data mentah langsung dari ZIP dan mengubah satuan (0,1 mm → mm), -9999 → NaN.
• Menandai (flag) nilai mencurigakan di kolom terpisah dan membuat kolom pemodelan sendiri, selama nilai asli tetap tersimpan.
• Membuat fitur dari data hari ≤ t (lag, jumlah bergulir, proporsi hari hujan, hari sejak hujan terakhir, musiman sin/cos).
• Memakai class_weight untuk ketidakseimbangan kelas dan menangani NaN di dalam pipeline model (imputer di-fit hanya pada data latih).
• Tuning hyperparameter dengan TimeSeriesSplit di data latih.
• Memilih threshold dan model di val.
• Menyimpan semua grafik ke figures/ dan semua hasil ke reports/.
• Melaporkan hasil buruk atau tidak lebih baik dari baseline apa adanya.
TIDAK BOLEH
• Shuffle acak atau K-fold biasa pada deret waktu.
• Memakai informasi setelah hari t sebagai fitur (data leakage), termasuk statistik yang dihitung dari seluruh periode.
• Mengisi curah hujan yang hilang dengan rata-rata/median/interpolasi, atau menghapus outlier secara diam-diam.
• Memakai SOUID atau Q_RR sebagai fitur.
• Memakai tahun dengan missing >50% untuk melatih atau menguji.
• Menyentuh test set di luar Minggu 5; membukanya lebih dari sekali; mengubah model, hyperparameter, atau threshold setelah melihat test.
• Menilai model hanya dari accuracy (kelas tidak seimbang).
• Menulis kode di file .py; semua kode ada di .ipynb.
• Membuat grafik tanpa judul, label sumbu, atau satuan.
• Mengklaim kemampuan di luar yang didukung data (mis. kesiapan peringatan dini).
6. Metrik Keberhasilan
Target absolut sengaja tidak dijanjikan: memprediksi hujan besok hanya dari riwayat hujan satu stasiun memang terbatas. Keberhasilan diukur relatif terhadap baseline.
Metrik
Dipakai untuk
Kriteria
Macro-F1 (4 kelas)
metrik utama
CI95% selisih terhadap persistensi dilaporkan; klaim «lebih baik» hanya jika CI tidak mencakup 0
Balanced accuracy
semua kelas
dilaporkan berdampingan dengan accuracy
Confusion matrix (jumlah + ternormalisasi)
diagnosis per kelas
wajib di Minggu 3, 4, 5
ROC-AUC, PR-AUC, Brier
deteksi hujan/tidak
dibandingkan dengan klimatologi
Recall kelas Lebat+
keselamatan
dilaporkan jujur beserta jumlah kejadian
Kalibrasi
kelayakan probabilitas
kurva kalibrasi + Brier
7. Rencana 6 Minggu dan Prompt Agent
Aturan umum (disematkan di setiap notebook):
Kamu adalah agen analisis data iklim untuk proyek “Prediksi Hujan Harian Semarang” (data SACA&D blended, STAID 133, 1980-2025). Aturan wajib di semua minggu:
- Seluruh pekerjaan ada di notebook .ipynb (bukan .py), dijalankan berurutan dari atas ke bawah tanpa error.
- Split KRONOLOGIS saja: train 1980-2004, val 2005-2009, test 2010-2014. Dilarang shuffle acak.
- Dilarang memakai informasi setelah hari t untuk memprediksi hari t+1 (data leakage).
- Dilarang imputasi curah hujan dengan rata-rata/median, dan dilarang menghapus outlier secara diam-diam; tandai dan catat.
- Test set hanya dibuka SEKALI, di Minggu 5.
- Semua grafik: judul, label sumbu, satuan (mm), dan disimpan ke ../figures/.
- Laporkan angka apa adanya; jika hasil jelek atau data kurang, katakan terus terang.
Minggu 1 — Audit & Pemahaman Data
Notebook: 01_minggu1_audit_data.ipynb | Visualisasi: 7 grafik (missing per tahun, heatmap kelengkapan, sumber data, distribusi hujan, klimatologi bulanan, total tahunan, scatter ekstrem)
PERAN: Analis data (audit kualitas data). MINGGU 1 - Audit & Pemahaman Data.
TUGAS:
1. Muat RR_STAID000133.txt langsung dari ZIP (lewati header 19 baris; -9999 -> NaN; RR/10 -> mm).
2. Validasi struktur: jumlah baris vs jumlah hari kalender, tanggal duplikat, rentang tanggal, sebaran SOUID dan Q_RR.
3. Hitung persentase data hilang per tahun dan per bulan; buat heatmap kelengkapan tahun x bulan.
4. Buat visualisasi: bar missing per tahun, histogram curah hujan (skala log), frekuensi hari hujan per bulan, boxplot bulanan, total hujan tahunan (hanya tahun >=90% lengkap), scatter nilai ekstrem.
5. Daftar semua nilai >=300 mm/hari beserta tanggal dan SOUID; beri komentar apakah masuk akal secara musim.
6. Putuskan tahun "layak pakai" (aturan: missing <=50%) dan simpan ke ../data/processed/year_quality.csv.
BOLEH: membaca, menghitung, memvisualisasikan, menulis kesimpulan.
DILARANG: mengubah/mengisi/menghapus data, membuat model apa pun.
SELESAI JIKA: semua sel berjalan, 7+ grafik tersimpan, tabel keputusan tahun layak ada, dan ringkasan 5 temuan utama tertulis di sel terakhir.
Minggu 2 — Pembersihan & Rekayasa Fitur
Notebook: 02_minggu2_pembersihan_fitur.ipynb | Visualisasi: komposisi kelas per split, missing per fitur, korelasi Spearman, peluang hujan per bulan
PERAN: Data engineer. MINGGU 2 - Pembersihan & Rekayasa Fitur.
TUGAS:
1. Baca year_quality.csv; pakai hanya tahun layak. Tandai outlier sebagai suspect (>=500 mm, atau >=300 mm pada Juni-September) di kolom terpisah; nilai asli TIDAK dihapus. Untuk pemodelan, buat kolom rr_model = NaN pada baris suspect.
2. Reindex ke kalender harian lengkap.
3. Target: kelas hujan hari t+1 (4 kelas: Tidak hujan <1 mm; Ringan 1-<20; Sedang 20-<50; Lebat+ >=50 mm) dan target biner hujan (>=1 mm).
4. Fitur untuk hari t (hanya data <= t): lag 0-6, jumlah hujan 3/7/30 hari, proporsi hari hujan 7/30 hari, hari sejak hujan terakhir (maks 30), sin/cos hari-dalam-tahun, bulan. SOUID dan Q_RR DILARANG jadi fitur.
5. Split kronologis dan buang baris yang tanggal target-nya melewati batas split.
6. Uji anti-leakage: hitung ulang fitur setelah memotong data pada tanggal t, hasil harus identik.
7. Simpan ../data/processed/features.csv dan class_definition.json. Visualisasi: distribusi kelas per split, missing per fitur, korelasi Spearman, peluang hujan per bulan.
DILARANG: imputasi rata-rata, memakai data masa depan, memakai test untuk memutuskan apa pun.
SELESAI JIKA: uji anti-leakage lulus dan jumlah baris per split tercetak.
Minggu 3 — Baseline & Klasifikasi Biner
Notebook: 03_minggu3_baseline_biner.ipynb | Visualisasi: confusion matrix (3 model), ROC, Precision-Recall, kalibrasi, kurva threshold
PERAN: ML engineer (baseline). MINGGU 3 - Baseline & Klasifikasi Biner (hujan besok >=1 mm).
TUGAS:
1. Muat features.csv; gunakan HANYA split train dan val.
2. Baseline A: persistensi (besok = hari ini). Baseline B: klimatologi (peluang hujan per bulan dari train). Model: Logistic Regression (imputer median + scaler, fit di train).
3. Pilih threshold keputusan di val dengan memaksimalkan balanced accuracy; terapkan cara yang sama pada semua model.
4. Metrik di val: accuracy, balanced accuracy, precision, recall, F1, ROC-AUC, PR-AUC, Brier score. Simpan ke ../reports/week3_metrics.csv.
5. Visualisasi: confusion matrix (jumlah dan ternormalisasi per baris) untuk 3 model, kurva ROC, kurva Precision-Recall, kurva kalibrasi, kurva threshold vs balanced accuracy.
6. Tulis interpretasi: apakah LR mengalahkan klimatologi? Berapa selisihnya?
DILARANG: menyentuh test, tuning threshold di train, mengklaim "akurat" hanya dari accuracy.
SELESAI JIKA: tabel metrik 3 model, confusion matrix, dan interpretasi jujur tersedia.
Minggu 4 — Model Intensitas Hujan 4 Kelas
Notebook: 04_minggu4_model_multikelas.ipynb | Visualisasi: confusion matrix 4 kelas (3 model), perbandingan model, stabilitas CV, permutation importance
PERAN: ML engineer (model multikelas). MINGGU 4 - Model Intensitas Hujan 4 Kelas.
TUGAS:
1. Muat features.csv (train dan val saja).
2. Model: Logistic Regression multinomial, Random Forest, HistGradientBoosting (class_weight='balanced', seed 42).
3. Tuning grid kecil dengan TimeSeriesSplit(4) di TRAIN saja, scoring macro-F1. Catat semua kombinasi di ../reports/week4_cv_results.csv.
4. Evaluasi di val: macro-F1, balanced accuracy, accuracy, log loss, MAE indeks kelas, classification report per kelas.
5. Confusion matrix 4 kelas (jumlah dan ternormalisasi) untuk tiap model; permutation importance model terbaik.
6. Pilih model terbaik berdasar macro-F1 val; simpan konfigurasinya ke ../models/best_config.json (nama model + hyperparameter), bukan memilih berdasarkan test.
7. Bahas kelas langka (Lebat+): berapa sampelnya, apakah model sanggup mendeteksinya.
DILARANG: menyentuh test, memilih model dari accuracy saja, oversampling yang bocor ke val.
SELESAI JIKA: best_config.json tersimpan dan analisis kelas langka tertulis.
Minggu 5 — Evaluasi Final di Test & Analisis Error
Notebook: 05_minggu5_evaluasi_test_error.ipynb | Visualisasi: confusion matrix final (vs persistensi), bootstrap + kalibrasi, performa per musim dan bulan
PERAN: Evaluator independen. MINGGU 5 - Evaluasi Final di Test & Analisis Error.
TUGAS:
1. Catat pembukaan test set ke ../reports/test_access_log.csv (timestamp). Test hanya boleh dibuka sekali sebagai evaluasi resmi.
2. Bangun ulang model dari best_config.json, fit di train+val, prediksi test 2010-2014.
3. Bandingkan dengan baseline persistensi dan klimatologi (klimatologi dihitung dari train+val).
4. Confusion matrix final (jumlah dan ternormalisasi), classification report, metrik biner turunan (P(hujan) = 1 - P(kelas 0)) beserta kalibrasi.
5. Moving-block bootstrap (blok 30 hari, 1000 ulangan) untuk interval kepercayaan 95% macro-F1 dan selisihnya terhadap klimatologi.
6. Evaluasi per musim (DJF, MAM, JJA, SON) dan error per bulan; tampilkan 10 kesalahan paling "yakin" beserta tanggalnya.
7. Tulis kesimpulan: apakah model layak dipakai? untuk kelas apa? di musim apa?
DILARANG: mengubah model/hyperparameter setelah melihat hasil test, memilih ulang threshold di test.
SELESAI JIKA: log akses test tercatat, CI bootstrap tersedia, dan kesimpulan jujur (termasuk jika model tidak lebih baik dari baseline).
Minggu 6 — Laporan Final, Model Card, Reproduksibilitas
Notebook: 06_minggu6_laporan_final.ipynb | Visualisasi: dashboard 4 panel
PERAN: Technical writer & reviewer. MINGGU 6 - Laporan Final, Model Card, Reproduksibilitas.
TUGAS:
1. Baca semua file di ../reports dan ../models; jangan menghitung ulang model.
2. Buat dashboard ringkas (4 panel): kelengkapan data per tahun, distribusi kelas, confusion matrix final ternormalisasi, perbandingan model vs baseline.
3. Hasilkan model card otomatis (tujuan, data, split, metrik, batasan, risiko penyalahgunaan) dengan angka diambil dari file hasil, bukan diketik manual.
4. Jalankan checklist kepatuhan otomatis: test dibuka tepat sekali, tidak ada fitur dari SOUID/Q_RR, tidak ada tahun missing >50% di data latih, seed tercatat.
5. Catat versi library dan tulis ../reports/ringkasan_hasil.md.
6. Tulis daftar batasan dan saran lanjutan (data 2015-2025 kosong, satu stasiun, tanpa prediktor atmosfer).
DILARANG: menyembunyikan hasil buruk, mengubah angka, menambah klaim yang tidak didukung data.
SELESAI JIKA: seluruh notebook 01-06 dapat dijalankan ulang dari awal dan ringkasan_hasil.md terbentuk.
8. Struktur Proyek
project/
  README.md  requirements.txt
  data/raw/SACA_blended_custom.zip     (dibaca langsung dari ZIP)
  data/processed/                      year_quality.csv, features.csv, class_definition.json
  notebooks/                           01 … 06 (.ipynb)
  figures/                             21 grafik
  reports/                             metrik, log akses test, model_card.md, ringkasan_hasil.md
  models/best_config.json
9. Hasil Awal (notebook sudah dijalankan)
• Dataset akhir 10.731 baris: train 7.172, val 1.756, test 1.803. Uji anti-leakage lulus.
• Validasi (Minggu 3, biner): Logistic Regression balanced accuracy 0,686 vs klimatologi 0,666; ROC-AUC 0,730 vs 0,713; selisih kecil tetapi konsisten.
• Model terpilih (Minggu 4): Random Forest, macro-F1 val 0,306 (ketiga model sangat dekat: 0,30–0,31).
• Test final (Minggu 5): macro-F1 0,311 (CI95% 0,285–0,335), accuracy 0,547. Selisih terhadap klimatologi +0,124, tetapi klimatologi modus pada dasarnya selalu menebak «tidak hujan» sehingga baseline ini lemah. Terhadap persistensi, selisihnya +0,005 (CI −0,024…+0,033): tidak terbukti lebih baik.
• Kelas Lebat+: recall 0% dari 51 kejadian; model tidak mampu mendeteksi hujan lebat.
• Kalibrasi: Brier model 0,259 lebih buruk daripada klimatologi 0,225 (efek class_weight); probabilitas model tidak boleh dibaca sebagai peluang hujan nyata.
• Kesimpulan jujur: dari riwayat hujan satu stasiun saja, kemampuan prediksi sangat terbatas. Model layak sebagai pembanding riset, bukan sistem peringatan operasional.
10. Risiko dan Mitigasi
Risiko
Dampak
Mitigasi
Data 2015–2025 hampir kosong
tidak ada validasi pada iklim terkini
batasi ke 1980–2014, tulis di model card, minta data BMKG
Outlier palsu berflag valid
merusak fitur dan target
tandai dan keluarkan dari pemodelan, verifikasi ke BMKG
Kelas Lebat+ sangat langka
metrik tidak stabil
laporkan jumlah kejadian, bootstrap, jangan klaim deteksi
Pergantian sumber data (3 SOUID)
pergeseran karakteristik
catat, pertimbangkan analisis sensitivitas
Kebocoran data
skor terlalu optimis
uji anti-leakage otomatis, split kronologis, log akses test
Satu stasiun, tanpa prediktor atmosfer
keterampilan prediksi rendah
saran lanjutan: ENSO/IOD, kelembapan, tekanan, stasiun tetangga
11. Keputusan yang Perlu Dikonfirmasi
1.  Apakah tujuan memang prediksi hujan harian 1 hari ke depan? Jika ingin target lain, minggu 2–5 disesuaikan.
2.  Ambang kelas intensitas: pakai usulan di atas atau ambang resmi BMKG yang Anda pegang?
3.  Apakah ada data 2015–2025 dari BMKG untuk melengkapi periode kosong?
4.  Apakah nilai ekstrem (≥300 mm) bisa diverifikasi ke sumbernya?
Kutipan wajib untuk data: van den Besselaar dkk., 2015. International Climate Assessment & Dataset (ICA&D): climate services across borders. Bull. Amer. Meteor. Soc., doi:10.1175/BAMS-D-13-00249.1.