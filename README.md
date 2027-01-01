# LatihanDataUnderstanding

Latihan mengenal dan memahami data dengan Python (Pandas), memakai data Olimpiade dan transaksi SPBU. Dari pelatihan AI KOMINFO 2021.

## Isi proyek

- `tugas-6-2-05124873121-15.ipynb`: notebook utama dengan jawaban kedua tugas
- `Tugas_6_2_template.ipynb`: kerangka soal yang masih kosong
- `Deskripsi-tugas-1-2-data-understanding.txt`: soal lengkap
- `dataset-data-understanding-tugas-2/`: data transaksi SPBU, yaitu pelanggan, SPBU, produk, transaksi, dan pemakaian per bulan
- `athlete_events.csv`, `noc_regions.csv`: data atlet Olimpiade
- `Harry Potter Spells.csv`: data mantra Harry Potter

## Pertanyaan yang dijawab

1. Siapa lima pelanggan dengan nilai transaksi terbesar?
2. SPBU mana yang nilai transaksinya terbesar?
3. Produk apa yang nilai transaksinya terbesar?
4. Bagaimana ringkasan statistik transaksi tiap hari?
5. Kapan SPBU paling ramai?
6. Apa tujuan analisis ini dari sisi bisnis?

## Kebutuhan

Python 3 dengan pandas dan JupyterLab. Notebook ini terakhir dijalankan dengan Python 3.8.

## Cara menjalankan

```bash
git clone https://github.com/adammb86/LatihanDataUnderstanding.git
cd LatihanDataUnderstanding
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install jupyterlab pandas
jupyter lab
```

Buka `tugas-6-2-05124873121-15.ipynb`. Untuk mencoba sendiri, mulai dari `Tugas_6_2_template.ipynb`.

Semua data sudah ada di repo ini, jadi sel yang mengunduh dari Kaggle boleh dilewati. Kalau ingin mengunduh ulang, pasang package `kaggle` dan siapkan API token dari akun Kaggle Anda sendiri sesuai [panduan Kaggle](https://www.kaggle.com/docs/api).

## Sumber data

- [Data transaksi SPBU](https://github.com/hackathonBI/CCS)
- [120 years of Olympic history](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)
- [Harry Potter spells](https://www.kaggle.com/datasets/juliasays/harry-potter-spells)
