# K3Guard AI

**K3Guard AI** adalah sistem pendukung keselamatan kerja dan praktikum laboratorium/bengkel yang menggabungkan **Computer Vision (YOLO11 & Pose Estimation)**, **Chatbot AI berbasis dokumen SOP (RAG)**, **Dashboard Web Dua Peran**, dan **Notifikasi Darurat Telegram**.

Sistem ini dirancang sebagai alat bantu pengawasan untuk membantu Petugas K3 memantau kepatuhan Alat Pelindung Diri (APD), mendeteksi indikasi kecelakaan terjatuh secara *near real-time*, serta memudahkan mahasiswa memahami prosedur keselamatan (SOP) sebelum dan selama praktikum.

> **Disclaimer:** K3Guard AI berfungsi sebagai sistem pendukung keputusan (*decision support*). Sistem tidak menggantikan peran Petugas K3, instruktur, SOP resmi, maupun prosedur tanggap darurat, serta tidak melakukan pengenalan wajah atau identifikasi biometrik.

---

## Fitur Utama

### 1. Deteksi Kelengkapan APD & Pakaian Praktikum
- Memantau area praktikum secara *near real-time* melalui webcam, RTSP IP camera, atau video uji.
- Menggunakan model deteksi objek **YOLO11** (`best.pt`) untuk 9 kelas:
  - Status orang: `person_safe`, `person_danger`
  - Kepala: `helmet`, `no_helmet`
  - Badan: `coverall`, `no_coverall`
  - Kaki/celana: `jeans`
  - Alas kaki: `safety_shoes`, `no_safety_shoes`
- Menggunakan **YOLO11-pose** (`yolo11n-pose.pt`) untuk pelacakan individu (`track_id`) dan asosiasi zona tubuh (`head`: 0–30%, `body`: 15–65%, `legs`: 45–90%, `feet`: 80–100%).
- Penentuan status (`COMPLIANT`, `NON_COMPLIANT`, `UNVERIFIED`) memakai *sliding window voting* (default 15 frame, rasio 0,60) dan durasi pelanggaran minimal (`violation_seconds: 5`) untuk mengurangi *false positive*.

### 2. Deteksi Indikasi Jatuh (*Fall Detection*)
- Menggabungkan dua sinyal yang saling melengkapi:
  - **Sinyal Pose (`YOLO11-pose` keypoints):** Menghitung sudut kemiringan bahu–pinggul terhadap sumbu vertikal, kecepatan penurunan pinggul (`hip_drop_speed`), dan rasio lebar/tinggi bounding box (`lying_ratio`) melalui mesin status `NORMAL` → `FALLING` → `LYING` → `ALERT` (kembali `NORMAL` bila tegak `< 40°` selama `≥ 1` detik).
  - **Sinyal Model (`person_danger`):** Deteksi visual orang terjatuh/terbaring yang dicocokkan ke individu melalui IoU dengan jendela voting 3 detik (rasio `≥ 60%`).
- Kondisi `ALERT` harus bertahan (`hold_seconds: 5`) sebelum memicu kejadian `fall_detected` dan notifikasi dengan *cooldown* 60 detik per individu.

### 3. Notifikasi Real-Time (Dashboard & Telegram)
- Setiap kejadian pelanggaran APD maupun indikasi jatuh dicatat otomatis ke database SQLite (`k3guard.db`) beserta cuplikan foto bukti (`backend/data/media/`).
- Dashboard menerima pembaruan kejadian secara langsung (termasuk WebSocket `/api/ws/notifications`).
- Kejadian darurat jatuh (`fall_detected`) mengirimkan foto cuplikan dan pesan peringatan ke **Telegram Bot** secara asinkron apabila token dan chat ID telah diatur.

### 4. Chatbot Asisten SOP K3 (RAG)
- Menjawab pertanyaan seputar K3 hanya berdasarkan dokumen SOP resmi yang diunggah petugas (mendukung format **PDF**, **DOCX**, dan **TXT**).
- Dokumen dipecah (*chunking* 600 token, *overlap* 100 token) dan diindeks menggunakan model *embedding* multibahasa `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` ke *vector store* berbasis NumPy di SQLite.
- Pertanyaan di luar cakupan dokumen SOP (skor kemiripan di bawah `min_score: 0.35`) ditolak secara otomatis agar tidak menghasilkan jawaban karangan, lalu dicatat untuk ditinjau oleh Petugas K3.
- Mendukung tiga penyedia LLM melalui `backend/config.yaml` (`rag.llm_provider`):
  - **Ollama** (lokal/gratis, default `llama3.2:3b`)
  - **Google Gemini** (`GEMINI_API_KEY`, default `gemini-2.5-flash`)
  - **Anthropic Claude** (`ANTHROPIC_API_KEY`, default `claude-opus-5-5`)

### 5. Dashboard Web Dua Peran & Kontrol Akses (RBAC)
Otorisasi ditegakkan di backend melalui `backend/k3guard/rbac.py` menggunakan JWT:
- **Petugas K3 (`officer`):**
  - Pemantauan kamera langsung & status kepatuhan tiap individu.
  - Daftar dan detail riwayat kejadian lengkap dengan foto bukti, verifikasi kejadian (valid / *false alarm*), dan catatan tindak lanjut.
  - Statistik pelanggaran dan monitoring pertanyaan chatbot yang belum terjawab.
  - Manajemen dokumen SOP (unggah, perbarui, hapus, *reindex*) dan aturan APD per area.
  - Pengaturan ambang deteksi, sensitivitas jatuh, *cooldown*, dan konfigurasi Telegram langsung dari UI tanpa perlu restart server (disimpan ke `backend/data/settings.json`).
- **Mahasiswa (`student`):**
  - Dashboard ringkasan praktikum.
  - Chatbot Asisten SOP K3.
  - Melihat dan mengunduh dokumen SOP resmi serta daftar perlengkapan wajib per area.
  - Informasi kontak Petugas K3.
  - *Privasi:* Mahasiswa tidak memiliki akses ke feed kamera langsung, foto kejadian, maupun riwayat pelanggaran.

---

## Arsitektur Sistem

```mermaid
flowchart LR
    Cam["Kamera / RTSP / Video"] --> Pipe["Pipeline CV (YOLO11 PPE + YOLO11-pose)"]
    Pipe --> PPE["Evaluasi APD & Zona Tubuh"]
    Pipe --> Fall["Fall State Machine + DangerVote"]
    PPE --> DB[("SQLite + Media Snapshot")]
    Fall --> DB
    Fall -->|"fall_detected"| TG["Telegram Bot Alert"]
    DB --> API["FastAPI REST & WebSocket (/api)"]
    SOP["Dokumen SOP (PDF/DOCX/TXT)"] --> RAG["RAG Engine (MiniLM + Ollama/Gemini/Claude)"]
    RAG --> API
    API --> UI["Dashboard React (Petugas K3 & Mahasiswa)"]
```

---

## Teknologi yang Digunakan

| Lapisan | Teknologi |
|---|---|
| **Computer Vision & ML** | Ultralytics YOLO11 (`yolo11s` custom + `yolo11n-pose`), PyTorch (CUDA 12.4), OpenCV |
| **Backend API** | Python 3.12, FastAPI, Uvicorn, PyJWT, bcrypt, PyYAML, httpx, SQLite |
| **RAG & LLM** | `sentence-transformers`, `pypdf`, `python-docx`, Ollama / Google Gemini / Anthropic Claude |
| **Frontend** | React 18, TypeScript, Vite 6, Tailwind CSS v4, React Router v6, TanStack React Query, Axios, Framer Motion, Three.js (`@react-three/fiber`, `@react-three/drei`), Lucide React |
| **Testing** | Pytest (backend & RBAC), ESLint & TypeScript (`tsc -b`) |

---

## Struktur Proyek

```text
K3-Guard-AI/
├── backend/
│   ├── run.py                  # Entry point server FastAPI + pipeline kamera + static frontend
│   ├── config.yaml             # Konfigurasi model, kamera, ambang APD/jatuh, area, dan RAG
│   ├── requirements.txt        # Dependensi Python backend
│   ├── test_camera.py          # Pengujian pipeline deteksi kamera tanpa dashboard
│   ├── .env.example            # Contoh environment variable untuk Telegram
│   ├── k3guard/
│   │   ├── api.py              # Endpoint REST API (/api/*) & WebSocket notifikasi
│   │   ├── config.py           # Loader konfigurasi YAML & path direktori data
│   │   ├── db.py               # Manajemen database SQLite & CLI pembuat akun
│   │   ├── fall.py             # State machine & ekstraksi fitur pose untuk deteksi jatuh
│   │   ├── notify.py           # Formatter & pengirim notifikasi dashboard + Telegram
│   │   ├── pipeline.py         # Pipeline CV satu kamera (YOLO PPE + YOLO-pose + event)
│   │   ├── ppe.py              # Asosiasi zona tubuh & voting status kepatuhan APD
│   │   ├── rag.py              # Ekstraksi dokumen, chunking, embedding, retrieval, & LLM
│   │   ├── rbac.py             # Definisi izin & dependency guard berbasis peran
│   │   └── settings.py         # Pengaturan runtime yang dapat diubah lewat dashboard
│   ├── tests/
│   │   ├── test_logic.py       # Unit test logika PPE, deteksi jatuh, & RAG
│   │   └── test_rbac.py        # Pengujian hak akses endpoint per peran
│   └── data/                   # Dibuat otomatis: k3guard.db, media/, sop/, settings.json
├── ml/
│   ├── train.py                # Skrip pelatihan model YOLO & evaluasi pada split test
│   ├── data.yaml               # Definisi dataset Roboflow (ml-k3 v2, 9 kelas)
│   └── runs/detect/k3guard/weights/best.pt   # Bobot model terlatih yang digunakan backend
├── frontend/
│   ├── package.json            # Dependensi & skrip React/Vite/TypeScript
│   ├── .env.example            # Contoh konfigurasi VITE_API_URL
│   ├── public/                 # Aset publik & ilustrasi APD
│   ├── dist/                   # Hasil build frontend yang disajikan langsung oleh backend
│   └── src/
│       ├── pages/
│       │   ├── public/         # LandingPage (interaktif dengan Three.js)
│       │   ├── auth/           # LoginPage
│       │   ├── officer/        # Dashboard, Monitoring, Events, EventDetail, Stats, SOP, Unanswered, Settings
│       │   ├── student/        # StudentDashboard, SOPView, EquipmentInfo, ContactOfficer
│       │   └── shared/         # ChatbotPage
│       ├── services/           # Klien API Axios & definisi kontrak endpoint
│       ├── contexts/           # AuthContext
│       ├── routes/             # ProtectedRoute berdasarkan peran
│       ├── three/              # Komponen & scene 3D Three.js
│       └── types/              # Definisi tipe TypeScript API & domain
└── docs/
    ├── PRD_K3Guard_AI.md       # Product Requirements Document lengkap
    ├── RBAC.md                 # Matriks izin & endpoint RBAC
    └── SOP_K3_Bengkel_Mesin.txt # Contoh dokumen SOP K3 Bengkel Mesin
```

---

## Panduan Instalasi (Windows / GPU NVIDIA)

### 1. Prasyarat
- **Python 3.12**
- **Node.js & npm** (untuk membangun atau mengembangkan frontend)
- **GPU NVIDIA dengan CUDA 12.4** (opsional tetapi direkomendasikan; ubah `model.device` di `backend/config.yaml` menjadi `"cpu"` jika menjalankan tanpa GPU)
- **Ollama** (jika menggunakan provider LLM lokal `ollama` sesuai pengaturan default di `backend/config.yaml`)

### 2. Setup Environment & Dependensi

```powershell
# Buat virtual environment Python 3.12 (disarankan di luar folder yang tersinkron cloud)
py -3.12 -m venv C:\Users\<user>\.venvs\k3guard
C:\Users\<user>\.venvs\k3guard\Scripts\activate

# Pasang PyTorch CUDA 12.4
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124

# Pasang dependensi backend
pip install -r backend\requirements.txt

# Pasang dependensi frontend
cd frontend
npm install
cd ..
```

### 3. Konfigurasi Environment Variable (Opsional)
- **Notifikasi Telegram:** Salin `backend/.env.example` menjadi `backend/.env`, lalu isi `TELEGRAM_BOT_TOKEN` dan `TELEGRAM_CHAT_ID` (atau isi langsung dari menu **Pengaturan** di dashboard Petugas K3).
- **Penyedia LLM Chatbot:** Atur `rag.llm_provider` pada `backend/config.yaml`:
  - `ollama` *(default)*: Pastikan aplikasi Ollama berjalan dan model sudah diunduh (`ollama pull llama3.2:3b`).
  - `gemini`: Set `$env:GEMINI_API_KEY = "..."` di terminal sebelum menjalankan backend.
  - `claude`: Set `$env:ANTHROPIC_API_KEY = "sk-ant-..."` di terminal sebelum menjalankan backend.

---

## Pelatihan Model (Opsional)

Bobot model terlatih sudah tersedia di `ml/runs/detect/k3guard/weights/best.pt`. Jika ingin melatih ulang model:
1. Unduh dataset YOLOv8 dari Roboflow (`ml-k3` versi 2, lihat `ml/data.yaml`) ke folder `ml/` (`ml/train/`, `ml/valid/`, `ml/test/`).
2. Jalankan pelatihan atau evaluasi:

```powershell
cd ml
python train.py                # Latih yolo11s, 100 epoch, batch 16
python train.py --eval-only    # Evaluasi metrik per kelas pada split test
```

---

## Menjalankan Sistem

```powershell
# 1. Build frontend (sekali saja, atau setiap ada perubahan di frontend)
cd frontend
npm run build
cd ..

# 2. Jalankan backend (sekaligus menyajikan frontend build di port 8000)
cd backend
python run.py                          # Menggunakan kamera sesuai backend/config.yaml
python run.py --source video_uji.mp4   # Mode putar ulang video uji
python run.py --no-camera              # Hanya dashboard & chatbot tanpa kamera
```

Buka **`http://127.0.0.1:8000`** di browser.

Untuk mode pengembangan frontend dengan *hot-reload*:
```powershell
cd frontend
npm run dev
```
Frontend berjalan di `http://localhost:5173` dengan backend tetap di port `8000` (konfigurasi API pada `frontend/.env.example`).

---

## Akun Demo & Penggunaan Awal

| Peran | Username | Password |
|---|---|---|
| **Petugas K3** | `petugask3` | `123` |
| **Mahasiswa** | `mahasiswa` | `123` |

> **Catatan keamanan:** Password `123` hanya untuk keperluan demo lokal. Untuk menambah akun baru:
> ```powershell
> cd backend
> python -m k3guard.db "Nama Lengkap" username password student
> # atau untuk petugas:
> python -m k3guard.db "Nama Lengkap" username password officer
> ```

### Mengaktifkan Chatbot SOP
1. Login sebagai **Petugas K3** (`petugask3`).
2. Buka menu **Dokumen SOP** lalu unggah dokumen SOP (misalnya `docs/SOP_K3_Bengkel_Mesin.txt` atau file PDF/DOCX lainnya).
3. Pada proses *indexing* pertama kali, model *embedding* (~470 MB) akan diunduh otomatis.

---

## Ringkasan API Endpoint

Seluruh endpoint REST berada di bawah prefix `/api` (didefinisikan di `backend/k3guard/api.py`, rincian izin akses di `docs/RBAC.md`):

- **Autentikasi:** `POST /api/auth/login`, `GET /api/auth/me`
- **Monitoring & Kamera:** `GET /api/status`, `GET /api/frame/{camera_id}`, `GET /api/stream/{camera_id}`, `POST /api/monitoring/stream/{camera_id}/start|stop`
- **Kejadian & Statistik:** `GET /api/events`, `GET /api/events/{event_id}`, `PATCH /api/events/{event_id}/verify`, `PATCH /api/events/{event_id}/note`, `GET /api/stats`, `GET /storage/{name}`
- **Chatbot & SOP:** `POST /api/chat`, `GET /api/chat/unanswered`, `GET /api/sop`, `GET /api/sop/{doc_id}/download`, `POST /api/sop`, `PUT /api/sop/{doc_id}`, `DELETE /api/sop/{doc_id}`, `POST /api/sop/reindex`
- **Area & Pengaturan:** `GET /api/areas`, `POST /api/areas`, `PUT /api/areas/{area_id}/rules`, `GET /api/settings/thresholds`, `PUT /api/settings/thresholds`
- **Notifikasi Real-Time:** WebSocket `/api/ws/notifications`

---

## Pengujian

```powershell
# Pengujian logika & RBAC backend
cd backend
python -m pytest tests -q

# Pengujian lint & type-check frontend
cd ..\frontend
npm run lint
npm run build
```

---

## Catatan Teknis & Keterbatasan Prototipe

- **Single-camera pipeline:** Arsitektur MVP berjalan untuk satu kamera aktif pada satu area praktikum. Pengaturan *"Maksimal stream paralel"* di UI hanya tersimpan sebagai konfigurasi.
- **Polling frame live:** Tampilan kamera langsung di frontend menggunakan polling JPEG (`/api/frame/{id}`) agar ringan dan stabil di browser.
- **Cakupan dataset:** Dataset awal berasal dari pengambilan gambar pada satu ruangan dan kondisi pencahayaan yang seragam, sehingga metrik evaluasi pada split uji berpotensi terlalu optimistis. Untuk implementasi produksi, lakukan perekaman ulang di lokasi target dengan variasi pencahayaan dan pakaian, pelabelan ulang, serta pemisahan video uji.
- **Tampilan live mahasiswa:** Backend sudah mengizinkan peran `student` mengakses endpoint `/api/status` dan `/api/frame/{id}`, namun halaman monitoring live khusus mahasiswa belum diaktifkan pada antarmuka frontend.
