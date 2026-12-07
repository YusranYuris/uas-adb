# Metodologi Tiasta Kitchen

Sumber: riwayat_transaksi.xlsx, sheet sheet1; HPP_Tiasta_Kitchen.xlsx,
sheet HPP_Produk dan Mapping_Nama. Kedua PDF UTS menjadi acuan rancangan, bukan hasil penelitian.
HPP digunakan sesuai konfirmasi pengguna bahwa angka telah dicrosscheck dengan manajemen.
HPP satu nilai per produk diterapkan konstan sepanjang periode. Kontribusi setelah HPP bukan laba bersih;
cakupan HPP mengikuti berkas (bahan dan kemasan, belum tenaga kerja dan overhead).

## Pembersihan dan cakupan
Risol SBC digabung ke Risoles, Mayo Smoked Beed Cheese. Kue Diskon, rekap bazar/omzet,
kemasan/jasa dan transaksi batal dikeluarkan. Minuman resale disertakan: False.
Snack resale disertakan: False. Paket/hampers beridentitas jelas tetap satu SKU;
isinya tidak dipecah atau ditebak. Penjualan toko diidentifikasi dari baris produk POS yang tersisa;
data tidak memiliki penanda saluran yang cukup untuk memastikan setiap baris adalah pembelian walk-in.
Angka pendapatan adalah cakupan produk analisis, bukan seluruh omzet toko.
Duplikat identik dihapus: False. Default dipertahankan karena mungkin scan
item berulang yang sah; basket biner tetap hanya menghitung satu kehadiran produk per struk.
Nama varian tetap terpisah kecuali alias dalam Mapping_Nama. Ini menjaga HPP dan rekomendasi spesifik SKU.
Qty neto = jumlah produk - jumlah dibatalkan. Subtotal POS sudah menyesuaikan pembatalan.
Pendapatan neto = Total POS; nilai diskon POS sudah nominal rupiah meskipun tipe bertuliskan %.
Diskon tidak dihitung ulang. Identitas basket = outlet + tanggal + nomor struk.

## Profitabilitas dan ECM
CM unit = (jumlah pendapatan neto - jumlah qty neto x HPP) / jumlah qty neto.
Harga unit = rata-rata neto tertimbang kuantitas. ECM_i = jumlah P(j|i) x CM_j untuk semua j != i.
TCM_i = CM_i + ECM_i, memperbaiki tanda minus pada persamaan 3.3 laporan UTS.
ECM/TCM adalah indeks berbasis satu unit per jenis produk, bukan laba tambahan aktual atau efek kausal.
Jangan menjumlahkan TCM lintas produk menjadi laba toko. Tabel juga memuat rata-rata margin basket
kondisional berdasarkan kuantitas aktual, sehingga konteks pesanan banyak unit tetap terlihat.
Menu engineering memakai pangsa unit >= 70% pangsa merata dan margin >= rata-rata tertimbang qty.
Label Star/Plowhorse/Puzzle/Dog bersifat relatif; kategori tidak otomatis menentukan penghapusan menu.

## Apriori dua item
Apriori: hitung frequent singleton -> gabungkan kandidat dari singleton frequent -> hitung
kemunculan bersama -> pangkas pasangan di bawah minimum. Dibatasi max_len=2 sesuai proposal.
Support = nAB/N; confidence A ke B = nAB/nA; lift = nAB*N/(nA*nB).
Basket = struk dengan minimal satu produk dalam cakupan; satu produk dihitung sekali walau qty banyak.
Minimum global: 15 struk bersama; lift >= 1.5.
Minimum confidence = 0.0 (0 berarti hanya dilaporkan, bukan penyaring).
Jika confidence > 0, kandidat pasangan lolos ketika setidaknya satu arah memenuhi ambang.
Pilihan threshold adalah parameter analisis awal, bukan ambang yang telah ditetapkan dosen atau terbukti optimal.
Uji sensitivitas count dan lift disimpan; hasil kosong tetap dilaporkan, ambang tidak diturunkan otomatis.

## Stabilitas temporal
Bulan utama: 2025-12, 2026-01, 2026-02, 2026-03, 2026-04, 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10. Bulan yang dicakup penuh oleh rentang tanggal sumber dan memiliki
>= 30 basket dipakai. Ini tidak membuktikan tidak ada hari yang hilang dari ekspor.
Bulan parsial tetap ada di tren tetapi tidak menjadi denominator stabilitas utama.
Ambang bulanan: >= 3 struk bersama, lift >= 1.5, confidence >= 0.0.
Stability score = bulan lolos / seluruh bulan yang layak dinilai. Stabil jika >= 0.5.
Bulan tanpa penjualan salah satu produk dihitung tidak lolos, bukan dibuang untuk menaikkan skor.
Data stok/ketersediaan tidak tersedia, sehingga tidak ada klaim bahwa produk pasti tersedia sepanjang waktu.
Kolom bulan_kedua_produk_terjual menunjukkan cakupan observasi, bukan ketersediaan stok.
Uji sensitivitas stabilitas memakai kandidat global utama yang sama (bukan penambangan ulang semua kandidat).
Persistensi dinilai dalam sampel; ini bukan validasi prediktif pada data baru. Satu siklus tahunan belum
cukup membuktikan pola musiman berulang. Stabilitas rendah memerlukan pemeriksaan pola waktu dan konteks bisnis.

## Rekomendasi dan skenario
Margin paket = CM_A + CM_B untuk satu unit masing-masing. Jangan memakai TCM_A + TCM_B.
Profitabilitas tinggi = margin paket positif dan >= median margin kandidat global; aturan relatif ini
terbuka untuk revisi dosen. Stabil + tinggi -> kandidat bundling rutin; tidak stabil + tinggi -> uji periode
tertentu; stabil + rendah -> cross-selling tanpa diskon dan tinjau margin; lainnya -> prioritas rendah.
Margin <= 0 selalu diarahkan ke evaluasi margin. Rekomendasi merupakan kandidat uji, bukan jaminan kenaikan omzet.
Tabel cross-selling menyajikan dua arah; struk A tanpa B adalah peluang historis, bukan jumlah pembeli
yang pasti menerima penawaran. Confidence adalah frekuensi bersyarat historis, bukan tingkat konversi promosi.
Skenario diskon menggunakan harga neto historis rata-rata 1 A + 1 B; bukan harga katalog atau persetujuan promo.
Kebutuhan tambahan volume = margin sebelum diskon / margin sesudah diskon - 1, jika kedua margin positif.
Perhitungan ini mempertahankan kontribusi total, bukan memprediksi kenaikan permintaan; belum menghitung
kanibalisasi, biaya promosi, kapasitas, dan kemasan tambahan paket. TCM tidak dipakai sebagai laba skenario.
Uji toko berikutnya: bandingkan kelompok/periode yang sebanding, pantau AOV, attach rate, kontribusi
per struk, volume paket dan biaya diskon sebelum memperluas strategi.

## Referensi implementasi
Pandas read_excel: https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html
Dokumentasi Apriori untuk pembanding konsep frequent itemsets:
https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/apriori/
Implementasi di paket ini tidak memerlukan mlxtend karena hanya menambang itemset ukuran 1 dan 2.
