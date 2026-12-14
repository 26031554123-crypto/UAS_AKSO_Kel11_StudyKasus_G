# UAS AKSO - Studi Kasus G: Simulasi RAID

Simulasi RAID 0, 1, dan 5 (plus RAID 10 sebagai eksplorasi) di memori memakai NumPy.
Yang diukur: kapasitas efektif, waktu tulis/baca/rebuild, pemulihan saat satu disk rusak,
dan eksplorasi dua disk rusak sekaligus.

## Isi folder
| File | Fungsi |
| --- | --- |
| UAS_StudiKasus_G_RAID.ipynb | Notebook utama (jalankan di Colab dan di laptop) |
| raid_sim.py | Kode yang sama dalam bentuk script (dipakai Docker) |
| Dockerfile, requirements.txt | Untuk menjalankan ulang di laptop lain |

## Parameter
Ubah di bagian atas kode: `N` (3 digit terakhir NIM ketua kelompok). `N` dipakai sebagai
seed acak (`default_rng(N)`) dan ukuran data (N MB).

## Cara menjalankan
**Colab:** upload notebook, lalu Runtime > Run all.

**Laptop (Docker)**, di dalam folder ini:

    docker build -t uas-raid .
    docker run --rm -v ${PWD}/output:/app/output uas-raid

Hasil (CSV dan grafik PNG) ada di folder `output`, dengan nama file memuat hostname.

**Laptop (tanpa Docker):**

    pip install -r requirements.txt
    python raid_sim.py

## Catatan
- Waktu mencerminkan CPU dan memori, bukan kecepatan disk fisik (disk disimulasikan di RAM).
- Di Docker, spesifikasi yang terbaca adalah milik VM Linux Docker Desktop. Catat spesifikasi laptop asli dari Task Manager.
- Setiap pengukuran diulang 3 kali dan dirata-rata. Kebenaran data dicek dengan SHA-256.
