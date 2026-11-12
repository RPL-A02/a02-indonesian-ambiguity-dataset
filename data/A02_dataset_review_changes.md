# Perubahan v2 → v3 (`dataset_skpl_id_v3_EARS.csv`)

Sumber anotasi: `annotated.xlsx`, sheet `annotator-1` (360 baris; sheet per kelas hanya tampilan ulang dari sheet ini). Kolom `risiko` dan `status` dibuang; sisanya mengikuti kolom v2. Nilai dasar tiap baris diambil dari v2, lalu anotasi diterapkan.

**Ringkasan:** 360 → 343 baris. 17 baris dibuang (merah), 7 kalimat diganti, 22 kelas berubah (19 di antaranya Clean → ambigu).

## 1. Baris dibuang (merah = bukan requirement / sangat tidak jelas)

| id | kelas v2 | kalimat | alasan (catatan_human) |
|---|---|---|---|
| LEX-014 | Leksikal | Kualitas teks: ejaan dan tata bahasa pada konten teks harus memadai sehingga tidak mengganggu keterbacaan. | bukan req.  + guideline konten, bukan req sistem |
| LEX-015 | Leksikal | Pemilihan panjang halaman yang sesuai: panjang halaman harus dipilih agar mendukung tujuan dan penggunaan utama halaman. | bukan req.  + guideline desain halaman, bukan req |
| LEX-017 | Leksikal | Web Store harus menjadi sarana yang cepat dan mudah untuk menyiapkan dan mengoperasikan toko daring. | bukan req.  + statement tujuan/marketing |
| LEX-026 | Leksikal | Penyimpanan basis data harus sangat efisien dalam mengelola dan menghindari ruang kosong yang tidak terpakai, dengan defragmentasi yang tepat secara berkala. | lebih ke urusan DBA/maintenance, bukan req sistem |
| LEX-029 | Leksikal | Sistem harus memungkinkan basis data ini diperbarui dengan mudah untuk menyediakan jangkauan pencarian yang lebih luas. | tanpa catatan; ditandai merah oleh anotator |
| LEX-031 | Leksikal | Dengan semua fitur ini digabungkan dalam satu layar, perangkat lunak harus lebih fleksibel dan penggunaannya mudah dan sederhana. | ini rationale/manfaat, bukan req |
| LEX-035 | Leksikal | Sistem harus sangat portabel melalui flash disk USB. | tanpa catatan; ditandai merah oleh anotator |
| LEX-050 | Leksikal | Aplikasi harus ringan. | sangat singkat untuk dijadikan requirement  + terlalu singkat |
| SEM-009 | Semantik | Program akan memberikan perhatian maksimum pada formulir dan tabel ini, karena menjadi transaksi vital yang harus dicatat. | Bukan requirement yang bisa diuji; frasa 'memberikan perhatian maksimum' dan 'formulir dan tabel ini' tidak jelas maksud teknisnya. |
| ERR-005 | Syntax | Sistem harus memungkinkan penjual menggunakan fitur untuk. | Kalimat terpotong parah, fiturnya aja nggak disebut. Ending 'berinteraksi dengan pelanggan' murni karangan AI, nggak ada dasar dari teks. Bukan req yg bisa dipakai, harus balik ke stakeholder. |
| ERR-035 | Syntax | Sistem harus memungkinkan Admin Bioskop dan. | Kalimat terpotong parah: aktor kedua & aksinya hilang semua. Ending 'Manajemen Bioskop melihat laporan penjualan tiket harian dan bulanan' 100% karangan AI. Bukan req yang bisa dipakai. |
| PRA-018 | Pragmatik | Seiring ditetapkannya standar tambahan, standar tersebut harus diterima dan diterapkan. | Bukan requirement perangkat lunak yang bisa dikontrakkan/diuji karena mewajibkan standar masa depan yang belum ada. |
| PRA-023 | Pragmatik | Secara umum, sistem harus menyediakan lingkungan yang stabil, mengotomatisasi keputusan, merampingkan alur kerja, dan menerapkan praktik pengodean dan dokumentasi standar industri. | Deskripsi tujuan proyek tingkat tinggi ("Secara umum..."), bukan requirement sistem yang dapat diuji. |
| CLN-037 | Clean | Sistem harus mengenkripsi semua data pelanggan di dalam basis data. | semua data pelanggan dienkripsi di DB terlalu luas & nggak praktis (search/index jadi susah); lebih masuk akal data sensitif aja |
| CLN-045 | Clean | Nilai pemicu harus berada di dalam berkas inisialisasi. | bukan req user, detail implementasi; 'nilai pemicu' tanpa konteks nggak jelas maksudnya |
| CLN-046 | Clean | Perangkat lunak COE harus dikualifikasi melalui uji validasi formal terhadap persyaratan tingkat SRS. | bukan req sistem, ini kriteria proses QA/qualification |
| CLN-047 | Clean | Sistem pendukung OM harus mampu mengagregasi data. | terlalu pendek, 'OM' dan 'agregasi data' apa nggak jelas |

## 2. Kalimat diganti (cyan = perubahan kalimat dari anotator)

`kalimat_asli` tidak diubah; `modifikasi_EARS` diset `ya`.

| id | sebelum (v2) | sesudah (v3) |
|---|---|---|
| LEX-013 | Sistem harus menyediakan fungsi Pengguna Akhir dan Administrator yang mudah digunakan dan intuitif di seluruh bagian. | Sistem harus menyediakan fungsi end-user dan Administrator yang mudah digunakan dan intuitif di seluruh bagian. |
| LEX-016 | Sistem harus menyediakan waktu respons yang memadai untuk fungsi yang umum dijalankan, baik pada kondisi standar maupun beban puncak. | Sistem harus memiliki response time yang memadai untuk fungsi-fungsi yang umum dijalankan, baik dalam kondisi normal maupun saat peak load. |
| LEX-019 | Sistem harus menampilkan pesan kesalahan yang ramah dan mudah dibaca kepada pelanggan. | Sistem harus menampilkan error message yang ramah pengguna dan mudah dipahami oleh pelanggan. |
| LEX-025 | Sistem harus mudah dipelajari oleh pengguna dengan keterampilan komputer minimal melalui buku panduan langkah demi langkah yang sederhana. | Sistem harus mudah dipelajari oleh pengguna dengan keterampilan komputer minimal melalui panduan langkah demi langkah yang sederhana. |
| LEX-034 | Sistem harus menyediakan kemampuan pencarian kepada pengguna agar dapat dengan cepat menemukan materi topik tertentu melalui alat bantuan daring. | Sistem harus menyediakan fitur pencarian agar pengguna dapat menemukan materi topik tertentu dengan cepat. |
| CLN-023 | Sistem harus memungkinkan Layanan Pelanggan mengubah detail pengiriman pada pesanan yang sudah ada jika diperlukan. | Sistem harus memungkinkan Layanan Pelanggan mengubah detail pengiriman pada pesanan yang sudah ada selama status pesanan belum dikirim. |
| CLN-026 | Manajemen inventaris harus memungkinkan penempatan produk ke dalam kategori bertingkat. | Manajemen inventaris harus memungkinkan penempatan produk ke dalam kategori bertingkat (kategori dan subkategori). |

**Kelas Syntax (kalimat sengaja rusak):** kalimat tetap rusak, yang diganti adalah rekonstruksi di `interp_a` (dan kutipan di `clarification_question`) dengan usulan anotator: ERR-001, ERR-003, ERR-024, ERR-033, ERR-043.

**Cyan tapi usulan TIDAK dipakai (kalimat tetap seperti v2):**

- LEX-046: usulan (filter umur/jarak/kapasitas) menghilangkan kata ambigu "bagus", jadi baris tak lagi ambigu. Perlu keputusan: pakai usulan lalu jadikan Clean, atau pertahankan.
- CLN-040: usulan masih berisi placeholder `[x]`.

## 3. Kelas berubah

Aturan: kelas utama = label pertama di `kelas_koreksi`. v2 hanya punya satu kolom `kelas`, jadi label kedua tidak masuk CSV dan dicatat di bawah.

| id | v2 | v3 | kelas_koreksi (anotator) |
|---|---|---|---|
| LEX-021 | Leksikal | Semantik | Semantik, Leksikal |
| LEX-023 | Leksikal | Semantik | Semantik, Leksikal |
| LEX-047 | Leksikal | Semantik | Semantik, Leksikal |
| CLN-001 | Clean | Semantik | Semantik, Leksikal |
| CLN-002 | Clean | Semantik | Semantik, Leksikal |
| CLN-008 | Clean | Leksikal | Leksikal |
| CLN-010 | Clean | Leksikal | Leksikal |
| CLN-011 | Clean | Leksikal | Leksikal |
| CLN-012 | Clean | Leksikal | Leksikal |
| CLN-014 | Clean | Leksikal | Leksikal |
| CLN-016 | Clean | Leksikal | Leksikal |
| CLN-017 | Clean | Pragmatik | Pragmatik |
| CLN-019 | Clean | Leksikal | Leksikal |
| CLN-021 | Clean | Leksikal | Leksikal |
| CLN-023 | Clean | Pragmatik | Pragmatik, Leksikal |
| CLN-026 | Clean | Semantik | Semantik |
| CLN-029 | Clean | Semantik | Semantik |
| CLN-034 | Clean | Semantik | Semantik |
| CLN-035 | Clean | Pragmatik | Pragmatik |
| CLN-040 | Clean | Semantik | Semantik |
| CLN-041 | Clean | Pragmatik | Pragmatik |
| CLN-048 | Clean | Semantik | Semantik |

Baris Clean → ambigu otomatis `gt_biner` 0 → 1.

**Label kedua pada baris yang tetap (tidak masuk CSV):**

| id | kelas_koreksi |
|---|---|
| LEX-012 | Leksikal, Pragmatik |
| LEX-038 | Leksikal, Pragmatik |
| LEX-039 | Leksikal, Semantik |
| LEX-041 | Leksikal, Semantik |
| SYN-002 | Sintaksis, Semantik |
| SYN-004 | Sintaksis, Leksikal |
| SYN-006 | Sintaksis, Leksikal |
| SYN-009 | Sintaksis, Semantik |
| SYN-011 | Sintaksis, Leksikal |
| SYN-028 | Sintaksis, Leksikal |
| SYN-035 | Sintaksis, Leksikal |
| SYN-036 | Sintaksis, Pragmatik |
| SYN-045 | Sintaksis, Semantik |
| SEM-005 | Semantik, Leksikal |
| SEM-010 | Semantik, Sintaksis |
| SEM-026 | Semantik, Leksikal |
| SEM-038 | Semantik, Pragmatik |
| SEM-053 | Semantik, Leksikal |
| ERR-012 | Syntax, Leksikal |
| ERR-014 | Syntax, Leksikal |
| ERR-016 | Syntax, Leksikal |
| ERR-026 | Syntax, Sintaksis |
| ERR-036 | Syntax, Leksikal |
| ERR-039 | Syntax, Leksikal |
| ERR-042 | Syntax, Leksikal |
| PRA-004 | Pragmatik, Leksikal |
| PRA-005 | Pragmatik, Leksikal |
| PRA-022 | Pragmatik, Leksikal |

## 4. Pemicu / interpretasi / pertanyaan diubah

Dasar: kolom `cek_*` = False dan `catatan_perbaikan`.

| id | kolom | sebelum | sesudah | alasan |
|---|---|---|---|---|
| LEX-002 | pemicu | terkini; secara real-time | terkini (latest); secara real-time | terkini & real-time redundan, cukup satu; perlu SLA delay |
| LEX-005 | pemicu | secara tepat waktu | secara tepat waktu; informasi penting | Pemicu juga mencakup 'informasi penting' (siapa yang menentukan penting). |
| LEX-016 | interp_b | Waktu tunggu yang tidak terasa oleh pengguna | Rata-rata atau persentil (mis. p95) waktu respons di bawah batas tertentu | Interp b ('tidak terasa') bukan interpretasi terukur; lebih tepat: b = rata-rata/percentile (p95) di bawah batas tertentu. |
| LEX-020 | pemicu | mudah diperbarui | mudah diperbarui, perbaikan | terlalu tidak jelas req, untuk perbaikan apa dll,  + terlalu umum, perbaikan apa, siapa yang update (dev/ops/user) |
| LEX-021 | pemicu | mudah dipindahkan | dipindahkan atau dicadangkan | Pemicu: 'dipindahkan atau dicadangkan' (objek tidak jelas). Pertanyaan: Apa yang dipindahkan/dicadangkan via USB — aplikasi, data, atau keduanya? |
| LEX-021 | clarification_question | Apa ukuran 'mudah dipindahkan': jumlah langkah, waktu, atau tanpa instalasi ulang? | Apa yang dipindahkan/dicadangkan via USB: aplikasi, data, atau keduanya? | Pemicu: 'dipindahkan atau dicadangkan' (objek tidak jelas). Pertanyaan: Apa yang dipindahkan/dicadangkan via USB — aplikasi, data, atau keduanya? |
| LEX-025 | pemicu | keterampilan komputer minimal | mudah dipelajari; sederhana; keterampilan komputer minimal | Pemicu sebaiknya juga mencakup 'mudah dipelajari' dan 'sederhana'. |
| LEX-028 | interp_a | Satu klik tanpa dialog konfirmasi | Admin dapat menambah/menghapus grup lewat antarmuka tanpa bantuan developer | Interp a (satu klik tanpa konfirmasi) kurang realistis; lebih tepat: a = bisa dilakukan admin lewat UI tanpa bantuan dev, b = sedikit langkah (≤ N klik). |
| LEX-028 | interp_b | Melalui antarmuka yang sama (dengan konfirmasi) | Penambahan/penghapusan selesai dalam sedikit langkah (maks. N klik) | Interp a (satu klik tanpa konfirmasi) kurang realistis; lebih tepat: a = bisa dilakukan admin lewat UI tanpa bantuan dev, b = sedikit langkah (≤ N klik). |
| LEX-038 | interp_b | Hanya menampilkan opsi/logo kartu kredit | Mendukung banyak jenis kartu dan beberapa payment gateway sekaligus | Interp b (hanya tampil logo) tidak realistis. Ambiguitas utama: cakupan jenis kartu & integrasi. Pertanyaan: Jenis kartu kredit apa saja yang harus didukung dan melalui payment gateway apa? |
| LEX-038 | clarification_question | Apakah 'mendukung' berarti memproses transaksi kartu atau hanya menampilkan opsi? | Jenis kartu kredit apa saja yang harus didukung dan melalui payment gateway apa? | Interp b (hanya tampil logo) tidak realistis. Ambiguitas utama: cakupan jenis kartu & integrasi. Pertanyaan: Jenis kartu kredit apa saja yang harus didukung dan melalui payment gateway apa? |
| LEX-039 | pemicu | lama | mengelola; lama | Pemicu utama juga 'mengelola' (scope aksi tidak jelas), tidak hanya 'lama'. Tambah pertanyaan: aksi apa saja yang termasuk mengelola dan oleh siapa? |
| LEX-039 | clarification_question | 'Lama' mengacu pada tahun terbit atau lamanya tidak dipinjam? | Aksi apa saja yang termasuk 'mengelola' dan siapa aktornya? Dan 'lama' mengacu pada tahun terbit atau lamanya tidak dipinjam? | Pemicu utama juga 'mengelola' (scope aksi tidak jelas), tidak hanya 'lama'. Tambah pertanyaan: aksi apa saja yang termasuk mengelola dan oleh siapa? |
| LEX-041 | pemicu | dengan cepat | dengan cepat; menyinkronkan | Tambahkan ambiguitas 'menyinkronkan' (satu arah atau dua arah, real-time atau batch). |
| LEX-041 | clarification_question | 'Dengan cepat' berarti latensi per transaksi atau durasi sinkronisasi massal, dan berapa batasnya? | 'Dengan cepat' berarti latensi per transaksi atau durasi sinkronisasi massal, dan berapa batasnya? Apakah 'menyinkronkan' satu arah atau dua arah? | Tambahkan ambiguitas 'menyinkronkan' (satu arah atau dua arah, real-time atau batch). |
| LEX-045 | pemicu | besar | besar; memberi tahu | Pemicu juga 'memberi tahu' (bentuk dan detail pemberitahuan tidak jelas). |
| LEX-046 | pemicu | bagus | bagus; perjalanan jauh | Pemicu juga 'perjalanan jauh' (seberapa jauh). |
| LEX-049 | interp_a | Seribu atau lebih pengguna aktif | Puluhan pengguna internal bersamaan | Interp a/b sama-sama mengarang angka 'seribu' dan hampir tidak berbeda. Lebih tepat: a = puluhan pengguna internal bersamaan, b = ribuan pengguna publik bersamaan. |
| LEX-049 | interp_b | Seribu atau lebih sesi terautentikasi | Ribuan pengguna publik bersamaan | Interp a/b sama-sama mengarang angka 'seribu' dan hampir tidak berbeda. Lebih tepat: a = puluhan pengguna internal bersamaan, b = ribuan pengguna publik bersamaan. |
| LEX-056 | pemicu | spesial | spesial; mengelola | Pemicu juga 'mengelola' (aksi apa saja: tambah, edit, hapus, jadwal tampil). |

- Kalimat Syntax terpotong (ERR-010, ERR-015, ERR-020, ERR-025, ERR-030, ERR-040, ERR-045, ERR-050, ERR-055, ERR-060): rekonstruksi AI ditolak ("leading question", ujung kalimat karangan AI) → `interp_a` = `-`, `clarification_question` jadi open question "Kalimat terpotong setelah 'X'. Apa kelanjutan lengkap kebutuhan ini?".
- LEX-002 dan LEX-020: `pemicu` mengikuti versi di xlsx (anotator menambah "(latest)" dan "perbaikan").
- Teks `interp_a`/`interp_b` baru di LEX-028, LEX-038, LEX-049 (dan pertanyaan LEX-021/038/039/041) saya susun dari arahan `catatan_perbaikan`, bukan kutipan langsung; mohon dicek.

## 5. Clean → ambigu: kolom belum lengkap

`pemicu` diambil dari `catatan_perbaikan`. `interp_a`, `interp_b`, `clarification_question` **dikosongkan** karena anotasi tidak menyediakannya (hanya ada catatan human). Perlu diisi sebelum dipakai.

| id | kelas baru | pemicu |
|---|---|---|
| CLN-001 | Semantik | laporan analisis inventaris; tren penjualan dan pergerakan stok |
| CLN-002 | Semantik | mengelola proses penilaian |
| CLN-008 | Leksikal | mengelola pemesanan |
| CLN-010 | Leksikal | secara detail |
| CLN-011 | Leksikal | solusi dan integrasi khusus |
| CLN-012 | Leksikal | secara langsung |
| CLN-014 | Leksikal | periodik; performa gudang |
| CLN-016 | Leksikal | laporan kemajuan dan kinerja proyek |
| CLN-017 | Pragmatik | sistem broker utama |
| CLN-019 | Leksikal | interaktif |
| CLN-021 | Leksikal | mengelola pesanan |
| CLN-023 | Pragmatik | jika diperlukan |
| CLN-026 | Semantik | kategori bertingkat |
| CLN-029 | Semantik | mengambil 200 produk per detik |
| CLN-034 | Semantik | memulihkan 1000 rekaman per detik |
| CLN-035 | Pragmatik | memvalidasi kartu kredit terhadap penipuan |
| CLN-040 | Semantik | chip RAM Flash 4GB |
| CLN-041 | Pragmatik | harus sudah masuk (login) |
| CLN-048 | Semantik | memverifikasi formulir klaim yang digunakan klien |

## 6. Dipertahankan walau kuning/oranye

Hanya merah yang dibuang. Kuning ("masih dipertimbangkan req, tapi aneh") dan oranye ("perubahan kelas") tetap masuk. Beberapa kuning catatannya "bukan req sistem" (mis. LEX-032, LEX-033, SYN-017): kandidat dibuang berikutnya jika ingin lebih ketat.

Kuning (47): LEX-012, LEX-020, LEX-030, LEX-032, LEX-033, SYN-012, SYN-015, SYN-017, SYN-018, SYN-021, SYN-045, SYN-050, SEM-004, SEM-007, SEM-011, SEM-013, SEM-018, SEM-044, ERR-010, ERR-015, ERR-020, ERR-025, ERR-030, ERR-040, ERR-041, ERR-045, ERR-050, ERR-054, ERR-055, ERR-060, PRA-001, PRA-009, PRA-014, PRA-020, PRA-031, PRA-045, CLN-001, CLN-002, CLN-011, CLN-016, CLN-023, CLN-026, CLN-029, CLN-034, CLN-035, CLN-040, CLN-041

Oranye (11): LEX-021, LEX-023, LEX-047, CLN-008, CLN-010, CLN-012, CLN-014, CLN-017, CLN-019, CLN-021, CLN-048

## 7. Diabaikan

- xlsx menghapus tanda kutip awal pada banyak `interp_*`/`clarification_question` (mis. `'Terdekat'` → `Terdekat'`); artefak Excel, v2 dipakai.
- LEX-027: xlsx menulis "GetReal", v2 "Get Real" (sesuai teks sumber); tanpa warna/catatan, v2 dipakai.
- Kolom `risiko` (LEX-012 Sedang → Tinggi di xlsx) tidak relevan karena kolom dibuang.
