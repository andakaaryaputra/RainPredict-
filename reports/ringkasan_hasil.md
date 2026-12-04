# Model Card - Prediksi Hujan Harian Semarang

**Tujuan:** memprediksi kelas curah hujan hari berikutnya (4 kelas) di Stasiun Klimatologi Semarang dari riwayat hujan stasiun tersebut.
**Data:** SACA&D blended STAID 133, 1980-2025; dipakai hanya tahun dengan data hilang <=50% (1980, 1982-2014).
**Split:** train 1980-2004 | val 2005-2009 | test 2010-2014 (kronologis).
**Model:** Random Forest (dipilih di val berdasarkan macro-F1; hyperparameter: {'randomforestclassifier__max_depth': 12, 'randomforestclassifier__min_samples_leaf': 5}).

## Hasil di test (n=1,803)
- Macro-F1 0.311 (CI95% 0.285-0.335); balanced accuracy 0.336; accuracy 0.547.
- Selisih macro-F1 vs klimatologi +0.124 (CI +0.103..+0.146); vs persistensi +0.005 (CI -0.024..+0.033).
- Deteksi hujan/tidak (turunan): ROC-AUC 0.722 vs klimatologi 0.707.
- Recall kelas Lebat+: 0% dari 51 kejadian.
- Kalibrasi: Brier model 0.259 vs klimatologi 0.225 (lebih kecil = lebih baik); probabilitas model tidak boleh dibaca sebagai peluang hujan nyata bila Brier lebih buruk.
- Baseline klimatologi (modus) pada dasarnya selalu menebak 'tidak hujan'; pembanding yang bermakna adalah persistensi.

## Batasan
- Satu stasiun; hanya riwayat hujan sebagai prediktor (tanpa angin, kelembapan, SST, ENSO, citra satelit).
- Data 2015-2025 hampir kosong sehingga tidak ada validasi pada periode terkini; kondisi iklim bisa bergeser.
- Beberapa nilai ekstrem (>=300 mm) mencurigakan dan dikeluarkan dari pemodelan.
- Kelas Lebat+ sangat langka; metrik kelas ini tidak stabil.
- Data blended dari 3 sumber; ketidakkonsistenan antar sumber tidak sepenuhnya dapat dikoreksi.

## Penggunaan
- Layak: pembanding riset, bahan belajar metodologi.
- TIDAK layak: peringatan dini banjir/operasional tanpa validasi tambahan dan data prediktor lain.

## Checklist kepatuhan
| pemeriksaan                          | lulus   | detail                                  |
|:-------------------------------------|:--------|:----------------------------------------|
| Test dibuka tepat 1 kali             | YA      | 1x                                      |
| Tidak ada SOUID/Q_RR di fitur        | YA      | 16 fitur                                |
| Tidak ada tahun missing >50% di data | YA      | tahun terpakai 1980-2014; pelanggar: [] |
| Split kronologis (train<val<test)    | YA      |                                         |
| Seed tercatat                        | YA      | seed=42                                 |
| Model dipilih di VAL (bukan test)    | YA      | val macro-F1                            |