# Panduan review draf AI DATASET-A02

Lembar ini membantu ahli memeriksa usulan AI dengan cepat. ID asli, kelas AI, kalimat, dan draf klarifikasi ditampilkan agar item bisa dicari dan dikelompokkan menurut kelas. Penilai tidak perlu menentukan dari awal mana item leksikal atau semantik.

## Cara mengisi

Untuk setiap baris:

1. Periksa `kelas_ai`. Isi `cek_kelas` dengan `OK` jika benar atau `TIDAK` jika salah. Jika salah, isi `kelas_koreksi` dengan kelas yang benar.
2. Periksa setiap draf AI: `pemicu_ai`, `interp_a_ai`, `interp_b_ai`, dan `pertanyaan_klarifikasi_ai`. Isi kolom cek yang berpasangan dengan `OK` atau `TIDAK`.
3. Jika ada jawaban `TIDAK`, tulis nama bagian dan koreksi atau kekurangannya di `catatan_perbaikan`. Contoh: `pemicu_ai: yang ambigu adalah “secara real-time”; interp_b_ai: belum menggambarkan tafsir kedua yang masuk akal.` Jika semua benar, catatan boleh dikosongkan.

Jangan mengubah `id`, `kelas_ai`, `kalimat`, atau kolom yang berakhiran `_ai`. Isi jawaban hanya di kolom cek, `kelas_koreksi`, dan `catatan_perbaikan`.

## Pilihan kelas

Gunakan salah satu ejaan berikut di `kelas_koreksi`:

| Kelas | Arti singkat |
|---|---|
| `Leksikal` | Kata atau frasa memiliki lebih dari satu makna yang masuk akal. |
| `Sintaksis` | Struktur atau cakupan kalimat memungkinkan lebih dari satu pembacaan. |
| `Semantik` | Hubungan makna, referen, kuantitas, atau kondisi dapat dibaca lebih dari satu cara. |
| `Syntax` | Kalimat rusak atau tidak lengkap sehingga maksudnya tidak dapat dipulihkan dengan andal. |
| `Pragmatik` | Makna bergantung pada konteks, maksud, atau peran yang tidak disebutkan. |
| `Clean` | Tidak ada ambiguitas bermakna yang perlu diklarifikasi. |

`Sintaksis` berarti struktur kalimat masih memungkinkan beberapa tafsir. `Syntax` berarti teksnya bermasalah atau tidak lengkap.

## Yang dinilai

- **Pemicu:** bagian kalimat yang benar-benar menimbulkan ketidakjelasan.
- **Interpretasi A dan B:** keduanya masuk akal dari kalimat dan menunjukkan perbedaan yang perlu dipastikan.
- **Pertanyaan klarifikasi:** netral, menanyakan perbedaan utama, dan jawabannya membantu memilih interpretasi.

Kelas AI adalah saran awal, bukan label final. Simpan salinan yang sudah diisi dengan nama berbeda dari template kosong, lalu kirimkan secara terpisah kepada pengelola.
