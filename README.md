# Latihan Automasi CI/CD (Minggu 12)

Repositori praktik penerapan automasi CI/CD berlapis menggunakan **Pre-commit Hook (Ruff)**, **GitHub Actions**, **Black**, dan **Pytest Coverage Gate**.

## 👤 Identitas Mahasiswa

- **Nama:** Febri Dwi Hardiyono
- **NIM:** E41251208
- **Kelas:** Golongan D
- **Mata Kuliah:** Standarisasi Coding — Minggu 12

## 🚀 Cara Menjalankan Lint, Format, & Test Secara Lokal

Aktifkan virtual environment lalu jalankan pemeriksaan berikut:

```bash
# Lint dengan Ruff
python -m ruff check .

# Cek formatting dengan Black
python -m black --check .

# Jalankan unit test dengan coverage gate minimal 80%
python -m pytest --cov=. --cov-report=term-missing --cov-fail-under=80

# Jalankan pre-commit hook pada seluruh file
python -m pre_commit run --all-files
```

## ⚙️ Ringkasan Pipeline CI (`.github/workflows/ci.yml`)

Pipeline otomatis berjalan pada event `push` dan `pull_request` ke branch `main`:
1. **Checkout & Setup Python 3.11** (dengan cache `pip`)
2. **Install Dependencies** dari `requirements.txt` (`ruff==0.1.6`, `black==23.11.0`, `pytest==7.4.3`, `pytest-cov==4.1.0`, `pre-commit==3.5.0`)
3. **Lint (Ruff)**: `ruff check .`
4. **Format Check (Black)**: `black --check .`
5. **Test & Coverage Gate**: `pytest --cov=. --cov-report=xml --cov-fail-under=80`
6. **Upload Coverage (Opsional Codecov)**: mengunggah `coverage.xml` apabila secret `CODECOV_TOKEN` dikonfigurasi

## 📊 Threshold Coverage

- **Threshold wajib pada CI:** minimal **80%** (`--cov-fail-under=80`)
- **Capaian lokal saat ini:** **100%** pada `main.py` (`test_tambah`, `test_kurang` — 2 passed)
