# Panduan rating manusia untuk klarifikasi

Lembar yang dirilis: `ratings_initial_prompt.csv` (prompt awal) dan
`ratings_revised_prompt.csv` (prompt revisi). Tiap lembar berisi 30 pertanyaan
dan dinilai oleh satu insinyur perangkat lunak (pengalaman minimal 4 tahun).
Penilai untuk dua lembar itu berbeda, sehingga tidak ada penilai ganda untuk
pertanyaan yang sama. File `key_initial_prompt.csv` dan
`key_revised_prompt.csv` menyimpan mapping model dan teknik; file itu tidak
diberikan kepada penilai, sehingga penilaian bersifat blind.

Untuk setiap pertanyaan, beri skor bulat 1–5 pada tiga kolom rating:

| Kolom | 1 | 3 | 5 |
|---|---|---|---|
| `target_relevance_1_5` | Tidak relevan dengan ambiguitas kalimat | Sebagian menyentuh isu, tetapi kurang tepat | Langsung menanyakan pemicu/ambiguitas yang perlu diklarifikasi |
| `interpretation_distinction_1_5` | Tidak membedakan tafsiran yang mungkin | Membedakan sebagian, masih menyisakan tafsiran penting | Jelas membedakan atau menyelesaikan tafsiran yang tercantum |
| `neutrality_1_5` | Mengarahkan/menyisipkan jawaban | Sedikit mengarahkan | Netral, ringkas, tidak mengasumsikan jawaban |

Nilai 2 dan 4 dipakai untuk kualitas di antara jangkar tersebut. Jangan
menambahkan teks ke kolom skor. Jika jawaban tidak dapat dinilai, biarkan kosong
dan catat alasannya terpisah.

Karena tiap pertanyaan dinilai satu orang, tidak ada inter-rater agreement
(kappa) yang dihitung. Laporkan distribusi skor dan mean tiap
dimensi secara deskriptif. Dengan 30 item per prompt, anggap rating sebagai
validasi awal, bukan estimasi presisi tinggi.
