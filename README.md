# Klasifikasi FAQ & Pengarahan Layanan Akademik (Kelompok 2) - Sprint 1

Core logic (`core.py`) yang membaca pesan mahasiswa (KRS, cuti kuliah, transkrip, surat keterangan,
jadwal administrasi) lalu menghasilkan JSON: `topik_layanan`, `kebutuhan_utama`,
`kelengkapan_informasi`, `unit_tujuan`. Hasil hanya bantuan pemilahan; staf akademik tetap
memverifikasi berkas dan keputusan resmi.

## Cara menjalankan

1. Clone repositori
   ```
   git clone <URL_REPOSITORI_TIM>
   cd layanan-akademik
   ```
2. Buat dan aktifkan virtual environment
   - Windows: `python -m venv .venv` lalu `.venv\Scripts\activate`
   - macOS/Linux: `python3 -m venv .venv` lalu `source .venv/bin/activate`
3. Pasang dependensi
   ```
   pip install -r requirements.txt
   ```
4. Salin `.env.example` menjadi `.env` (Windows: `copy .env.example .env`, macOS/Linux: `cp .env.example .env`),
   lalu isi `GEMINI_API_KEY` milik Anda sendiri. Jangan pernah commit file `.env`.
5. Jalankan
   ```
   python core.py
   ```
   Ketik pesan mahasiswa, JSON hasil akan tercetak di terminal. Ketik `keluar` untuk berhenti.

## Struktur
- `core.py` - otak sistem, fungsi `analisis_tiket(keluhan) -> dict`
- `catatan_uji.md` - hasil 3 kasus uji (U1-U3)
- `app.py` - dikosongkan, UI ditunda ke Sprint 2
