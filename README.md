<div align="center">

<br />

<img src="./apps/web/public/urbangrow-logo.png" alt="UrbanGrow Smart Aquaponic" height="72" />

<br /><br />

**Climate-Adaptive Urban Food Ecosystem Berbasis IoT & Predictive AI**

[![Moonrepo](https://img.shields.io/badge/Monorepo-Moonrepo_v2-111827?style=flat-square&logo=moonrepo&logoColor=white)](https://moonrepo.dev)
[![Bun](https://img.shields.io/badge/Runtime-Bun_1.3-0B2C1B?style=flat-square&logo=bun&logoColor=white)](https://bun.sh)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js_16-111827?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![ElysiaJS](https://img.shields.io/badge/Backend-ElysiaJS-165B39?style=flat-square&logo=elysia&logoColor=white)](https://elysiajs.com)
[![Flutter](https://img.shields.io/badge/Mobile-Flutter_3-0B2C1B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![FastAPI](https://img.shields.io/badge/AI_Engine-FastAPI_Python-165B39?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![TimescaleDB](https://img.shields.io/badge/Database-TimescaleDB-111827?style=flat-square&logo=postgresql&logoColor=white)](https://www.timescale.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-4EAB7C?style=flat-square)](https://opensource.org/licenses/MIT)

<br />

<p align="center">
  <b>Karya Ilmiah &amp; Inovasi Teknologi Pangan Perkotaan</b><br />
  <b>REGU MAWAR — SMK TELKOM SIDOARJO (2026/2027)</b><br />
  <sub>Reyjuno Al Cannavaro &bull; Gabriella Fajar Setiwan &bull; Marcellina Septya Safira</sub>
</p>

[Quickstart](#-panduan-instalasi--pengembangan-developer-quickstart) &bull; [Arsitektur Monorepo](#-struktur-monorepo-moonrepo) &bull; [Hardware & Simulator](#-arsitektur-perangkat-keras-iot--simulator) &bull; [API & AI](#-integrasi-api-ai--eden-treaty) &bull; [Panduan Kontribusi](#-panduan-kontribusi--alur-kolaborasi) &bull; [Roadmap Riset](#-roadmap--peluang-pengembangan-lanjutan) &bull; [Dokumentasi](#-katalog-dokumentasi-teknis-deep-dive)

</div>

---

<p align="center">
  <img src="./docs/social-preview.png" alt="UrbanGrow Smart Aquaponics" width="100%" />
</p>

---

## Ringkasan Inovasi

**UrbanGrow** adalah ekosistem pangan rumah tangga perkotaan adaptif terhadap perubahan iklim (*Climate Adaptive Urban Food Ecosystem*) yang mengintegrasikan budidaya akuaponik bertingkat, sensor telemetri **Internet of Things (IoT)**, dan **Predictive Artificial Intelligence (AI)**.

Berbeda dari *smart farming* konvensional yang bersifat **reaktif** (hanya memantau kondisi yang sedang terjadi), UrbanGrow hadir sebagai **Decision Support System yang prediktif dan antisipatif**. Seluruh pemilihan perangkat keras, sensor, algoritma machine learning, hingga pasangan biologis ikan dan sayuran dirumuskan berdasarkan metodologi **Evidence-Based Climate Adaptive Design (ECAD)** dengan rujukan standar internasional (IPCC, FAO, WHO).

### Tiga Pilar Kebaruan (Novelty)

| Pilar | Fokus Implementasi |
|---|---|
| **1. Evidence-Based Climate Adaptive Design (ECAD)** | Pemilihan modul catu daya ganda, spektrum fotosintesis LED, serta pasangan biologis ikan dan tanaman berbasis bukti ilmiah terhadap anomali cuaca ekstrem perkotaan (*heatwaves*). |
| **2. Climate Adaptive Predictive AI** | Pengolahan data deret waktu (*time-series*) 6 parameter sensor untuk prediksi laju biomassa tanaman, *Estimated Days to Harvest*, deteksi anomali dini, dan **Climate Adaptation Score**. |
| **3. Historical Analytics & Decision Support** | Dashboard eksekutif *Pine Botanical Agro-Tech* yang mentransformasi pengguna dari pemantau pasif menjadi pengambil keputusan berbasis data (*data-driven decision maker*). |

---

## Desain Ekologis: 4-Level Modular Aquaponic

Untuk memaksimalkan keterbatasan lahan perkotaan, infrastruktur fisik menggunakan rak vertikal bersusun 4 tingkat dengan manajemen gravitasi dan dinamika **Oksigen Terlarut (DO)**:

```text
┌────────────────────────────────────────────────────────────────────────┐
│ LEVEL 4 (PUNCAK): SAYURAN PAKCOY (Brassica rapa subsp. chinensis)      │
│ -> Akar renggang (less dense); memaksimalkan kelolosan oksigen (DO).   │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │ (Aliran Gravitasi)
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│ LEVEL 3: IKAN NILA (Oreochromis niloticus)                             │
│ -> Membutuhkan DO tinggi (>5-6 mg/L); menerima limpahan air paling     │
│    kaya oksigen dari Level 4 sebelum dikonsumsi tingkat di bawahnya.   │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │ (Limpahan Limbah Organik Amonia)
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│ LEVEL 2: SAYURAN KANGKUNG (Ipomoea aquatica)                           │
│ -> Perakaran masif dan rapat; bertindak sebagai biofilter amonia yang  │
│    sangat kuat, namun menyerap oksigen dalam aliran air.               │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │ (Aliran Rendah DO)
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│ LEVEL 1 (DASAR): IKAN LELE (Clarias sp.)                               │
│ -> Memiliki organ pernapasan tambahan (arborescent organ); sangat      │
│    toleran terhadap DO rendah dan air minim oksigen.                   │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │
           [Pompa Sirkulasi 12V DC] ─┴─> Resirkulasi Tertutup Kembali ke Level 4
```

---

## Arsitektur Perangkat Keras IoT & Simulator

* **Pusat Kendali Microcontroller**: ESP32 DevKit V1 (FreeRTOS, Hardware Watchdog Timer, NTP UTC timestamping, Wi-Fi 802.11 b/g/n).
* **Manajemen Daya Ganda (Dual Power)**: Adaptor 12V DC + Baterai Cadangan 12V 7Ah (mitigasi pemadaman listrik perkotaan) dengan modul DC-DC Step Down (jalur 12V aktuator, jalur 5V sensor).
* **6 Parameter Sensor (Input)**:
  1. **pH Sensor (PH-4502C)** — Kualitas keasaman air (target ideal `6.5 - 7.5`).
  2. **Analog TDS Meter** — Kepekatan nutrisi pupuk terlarut (target `400 - 800 ppm`).
  3. **DS18B20 Waterproof** — Suhu air kolam (target ideal `22 - 27°C`).
  4. **DHT22** — Suhu & kelembapan udara lingkungan sekitar rak.
  5. **BH1750 / LDR** — Intensitas pencahayaan fotosintesis (Lux).
  6. **Water Level Sensor** — Deteksi batas ketinggian air tandon utama.
* **4 Aktuator Relay (Output)**:
  1. Pompa Air Sirkulasi 12V DC
  2. Dual-Port Aerator (Injeksi Oksigen Terlarut / DO Booster)
  3. Automatic Fish Feeder (Pemberi pakan pelet terjadwal)
  4. Full-Spectrum LED Grow Light (Pencahayaan fotosintesis indoor)
* **Software Telemetry Simulator**: Modul simulator berbasis web ([`apps/iot-simulator`](./apps/iot-simulator)) untuk pengujian dan pengembangan frontend/backend tanpa memerlukan perangkat keras fisik.

---

## Struktur Monorepo (Moonrepo)

Repository ini dikelola menggunakan arsitektur monorepo yang diorkestrasi oleh **[Moonrepo v2](https://moonrepo.dev)**:

```text
urbangrow-workspace/
├── .moon/                          # Orkestrasi workspace Moonrepo & task caching
├── .agents/                        # AI Agent Rules, Manifest, & 28 domain-specific skills
├── apps/
│   ├── web/                        # Frontend Web Dashboard (Next.js 16, React 19, Tailwind CSS v4)
│   ├── mobile/                     # Mobile Control Center (Flutter 3.x, Riverpod, Material 3)
│   └── iot-simulator/              # IoT Hardware Simulator (Vite, React 19, Tailwind CSS v4)
├── services/
│   ├── backend/                    # Core API Gateway & Telemetry Stream (ElysiaJS, Bun, Drizzle ORM)
│   └── ai-engine/                  # Predictive ML Analytics Microservice (FastAPI, Python 3.11, XGBoost)
├── firmware/
│   ├── esp32_urbangrow/            # Firmware ESP32 utama (C++/Arduino, FreeRTOS, MQTT/HTTP)
│   └── SELARAS_IOT_POMPA_PlatformIO/ # Proyek firmware alternatif berbasis PlatformIO
├── docker/                         # Konfigurasi containerization (Mosquitto MQTT, TimescaleDB)
├── docs/                           # Dokumentasi arsitektur, SOP kalibrasi, & biologi akuaponik
└── scripts/                        # Skrip automasi operasional & helper AWS EC2
```

---

## Panduan Instalasi & Pengembangan (Developer Quickstart)

Panduan berikut ditujukan bagi pengembang maupun kontributor yang ingin menjalankan dan memodifikasi sistem UrbanGrow di komputer lokal (*local development*).

### Prasyarat Sistem
* **[Bun](https://bun.sh)** (v1.2+) — Runtime JavaScript/TypeScript utama.
* **[Node.js](https://nodejs.org)** (v20+) & **[Moonrepo CLI](https://moonrepo.dev)**:
  ```bash
  npm install -g @moonrepo/cli
  ```
* **[Python](https://www.python.org/)** (v3.11+) *(diperlukan untuk menjalankan `services/ai-engine`)*
* **[Flutter SDK](https://flutter.dev/)** (v3.24+) *(diperlukan jika mengembangkan `apps/mobile`)*
* **[Docker](https://www.docker.com/) & Docker Compose** *(opsional: untuk menjalankan TimescaleDB & Mosquitto lokal)*

### 1. Kloning Repository
```bash
git clone https://github.com/ReyCannavaro/urbangrow-eng.git
cd urbangrow-eng
```

### 2. Konfigurasi Environment Variables (`.env`)

#### a. Backend ElysiaJS (`services/backend`)
```bash
cp services/backend/.env.example services/backend/.env
```
Isi konfigurasi di dalam `services/backend/.env`:
```env
PORT=3000

# Google Gemini AI Key (Dapatkan gratis di https://aistudio.google.com/apikey)
# Mendukung multi-key pool (pisahkan dengan koma untuk rotasi otomatis):
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.5-flash-lite

# Endpoint Opsional
AI_ENGINE_URL=http://localhost:8000
MQTT_BROKER_URL=mqtt://localhost:1883
DATABASE_URL=postgres://urbangrow_admin:urbangrow_secret_2026@localhost:5432/urbangrow
```
> [!NOTE]
> Jika `DATABASE_URL` PostgreSQL tidak tersedia, backend secara otomatis beralih menggunakan **SQLite local database** (`services/backend/data/urbangrow.sqlite`) tanpa konfigurasi tambahan.

#### b. Frontend Web Next.js (`apps/web`)
```bash
cp apps/web/.env.example apps/web/.env.local
```
Biarkan `NEXT_PUBLIC_API_URL` kosong secara default agar Next.js menggunakan proxy bawaan ke `http://localhost:3000`.

#### c. Firmware ESP32 (`firmware/esp32_urbangrow`)
```bash
cp firmware/esp32_urbangrow/secrets.h.example firmware/esp32_urbangrow/secrets.h
```
Sesuaikan kredensial Wi-Fi dan IP lokal komputer Anda.

### 3. Instalasi Dependensi Seluruh Layanan

```bash
# 1. Install dependensi Backend, Web, dan Simulator
cd services/backend && bun install && cd ../..
cd apps/web && bun install && cd ../..
cd apps/iot-simulator && bun install && cd ../..

# 2. Setup environment AI Engine (Python)
cd services/ai-engine
python -m venv venv

# Windows PowerShell:
.\venv\Scripts\activate
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
cd ../..

# 3. Setup dependensi Mobile (Flutter) - Opsional
cd apps/mobile
flutter pub get
cd ../..
```

### 4. Menjalankan Sistem di Lingkungan Lokal

#### Opsi A: Menjalankan Per Layanan
* **Backend ElysiaJS** (Port `3000` — Healthcheck: `http://localhost:3000/health`):
  ```bash
  moon run backend:dev
  ```
* **Dashboard Web Next.js** (Port `3001` — URL: `http://localhost:3001`):
  ```bash
  moon run web:dev
  ```
* **IoT Hardware Simulator Web** (Port `5173` — URL: `http://localhost:5173`):
  ```bash
  moon run simulator:dev
  ```
* **AI Engine Microservice** (Port `8000` — Swagger UI: `http://localhost:8000/docs`):
  ```bash
  moon run ai-engine:dev
  ```
* **Aplikasi Mobile Flutter**:
  ```bash
  moon run mobile:dev
  ```

#### Opsi B: Menjalankan Semua Layanan Serentak
```bash
moon run :dev
```

#### Opsi C: Menjalankan TimescaleDB & MQTT via Docker
```bash
docker compose up -d timescaledb mosquitto
```

---

## Pengujian Tanpa Hardware Fisik (IoT Simulator & Stress Testing)

Pengembang yang tidak memiliki modul mikrokontroler ESP32 fisik tetap dapat menguji seluruh alur sistem:

1. **Dashboard Stress Test Injections**: Pada dashboard web (`http://localhost:3001`), buka panel simulasi untuk menginjeksi 4 skenario iklim ekstrem (*Normal Balance*, *Drop pH 5.8*, *Heatwave 30°C*, *TDS Overdose*).
2. **IoT Simulator App (`apps/iot-simulator`)**: Memancarkan payload telemetri real-time dengan noise acak (*Gaussian jitter*) menuju endpoint WebSocket/REST backend.

---

## Integrasi API, AI & Eden Treaty

UrbanGrow menerapkan arsitektur *Zero-Drift Contract Synchronization*:

* **Eden Treaty Type Sharing**: Definisi skema API diekspor langsung dari backend ElysiaJS (`export type App = typeof app`) dan dikonsumsi oleh frontend tanpa duplikasi manual tipe TypeScript.
* **Protokol Telemetri Real-Time**:
  * `GET /api/telemetry/live` — Streaming telemetri sensor tiap 5 detik melalui **Server-Sent Events (SSE)**.
  * `POST /api/telemetry` — Ingest data dari ESP32 / Simulator.
  * `POST /api/actuators/control` — Kendali status relai aktuator (Pompa, Aerator, Pakan, Grow Light) dengan validasi interlock.
  * `POST /api/ai/chat` — Konsultasi budidaya cerdas (*AgriBot*) ditenagai Google Gemini AI dengan konteks telemetri live.
* **AI Engine Inference Endpoints** (FastAPI):
  * `POST /predict/anomaly` — Deteksi anomali multi-variat deret waktu (*Isolation Forest*).
  * `POST /predict/harvest` — Estimasi hari panen berdasarkan *Growing Degree Days (GDD)* dan biomassa.
  * `POST /score/climate-adaptation` — Penghitungan metrik skor ketahanan iklim (`0–100`).

---

## Panduan Kontribusi & Alur Kolaborasi

Kontribusi terbuka bagi pengembang, peneliti, maupun pegiat pertanian perkotaan.

### Standar Branching
* `main` — Branch stabil untuk deployment produksi.
* `dev` — Branch integrasi aktif untuk pengembangan fitur baru.
* `feature/<nama-fitur>` — Branch penambahan fitur spesifik (misal: `feature/turbidity-sensor`).
* `fix/<nama-bug>` — Branch perbaikan bug (misal: `fix/telemetry-reconnect`).

### Alur Pembuatan Pull Request (PR)
1. **Fork** repository ini ke akun GitHub Anda.
2. Buat branch baru dari `dev`:
   ```bash
   git checkout -b feature/nama-fitur-anda
   ```
3. Pastikan modifikasi mematuhi **Prinsip Anti-Regresi** (tanpa placeholder/TODO) dan standar **ECAD**.
4. Jalankan pengujian dan linter:
   ```bash
   cd services/backend && bun test
   cd ../../apps/web && bun run lint
   ```
5. Commit menggunakan standar **Conventional Commits**:
   ```bash
   git commit -m "feat(telemetry): integrasikan sensor kekeruhan air turbidity analog"
   ```
6. Push branch ke repository fork Anda dan ajukan **Pull Request (PR)** ke branch **`dev`**.

---

## Roadmap & Peluang Pengembangan Lanjutan

Berdasarkan evaluasi riset dan masukan panel juri pada kompetisi karya ilmiah, berikut adalah area terbuka yang sangat potensial untuk dikembangkan bersama:

- [ ] **Integrasi Sensor Curah Hujan & Atap Geser Otomatis**: Penambahan sensor tetes hujan yang terhubung ke motor servo/stepper untuk menutup kanopi kolam secara otomatis guna mencegah fluktuasi pH akibat hujan asam perkotaan.
- [ ] **Sensor Kekeruhan Air (*Turbidity Sensor*)**: Pemantauan akumulasi sisa pakan dan feses ikan untuk memicu notifikasi *backwash* biofilter secara proaktif.
- [ ] **Otomasi Dosing Pump (Auto Chemical Balancer)**: Penambahan mini *peristaltic pump* untuk menstabilkan pH (*pH Down / pH Up*) dan nutrisi AB Mix secara mikro.
- [ ] **Push Notification & Integrasi Mobile FCM**: Pengiriman peringatan dini anomali kritis langsung ke aplikasi mobile Android/iOS.
- [ ] **Fine-Tuning Dataset AI Panen Iklim Tropis**: Pengumpulan data panen aktual jangka panjang untuk meningkatkan akurasi regresi XGBoost.

---

## Katalog Dokumentasi Teknis (Deep-Dive)

Dokumentasi arsitektur, kimia air, dan petunjuk operasional lengkap tersedia pada direktori [`docs/`](./docs/):

| Dokumen | Deskripsi & Cakupan |
|---|---|
| [ARCHITECTURE_DEEP_DIVE.md](./docs/ARCHITECTURE_DEEP_DIVE.md) | Blueprint arsitektur monorepo, topologi jaringan IoT, dan alur streaming data. |
| [API_REFERENCE.md](./docs/API_REFERENCE.md) | Katalog lengkap endpoint REST API, payload request/response, dan event WebSocket. |
| [CIRCUIT_DIAGRAM_SPECS.md](./docs/CIRCUIT_DIAGRAM_SPECS.md) | Skematik rangkaian elektronik ESP32, pinout ADC, relay module, dan jalur catu daya. |
| [SENSOR_CALIBRATION_SOP.md](./docs/SENSOR_CALIBRATION_SOP.md) | Prosedur Standar Operasional (SOP) kalibrasi 2 titik buffer pH dan TDS meter. |
| [WATER_CHEMISTRY_GUIDE.md](./docs/WATER_CHEMISTRY_GUIDE.md) | Panduan siklus nitrogen (Amonia -> Nitrit -> Nitrat), buffer bikarbonat, dan DO. |
| [BIOLOGICAL_PAIRING_GUIDE.md](./docs/BIOLOGICAL_PAIRING_GUIDE.md) | Rujukan biologis simbiosis Ikan Nila, Ikan Lele, Kangkung, dan Pakcoy. |
| [DEPLOYMENT_RUNBOOK.md](./docs/DEPLOYMENT_RUNBOOK.md) | Panduan deployment server produksi ke AWS EC2 Ubuntu, Nginx reverse proxy, dan Vercel. |
| [DESIGN.md](./docs/DESIGN.md) | Sistem desain visual *Pine Executive & Scandinavian Botanical Agro-Tech* dan standar UI. |
| [MOBILE-DEV.md](./docs/MOBILE-DEV.md) | Panduan arsitektur Flutter 3.x, Riverpod state management, dan UI mobile app. |
| [ENERGY_MANAGEMENT_SPEC.md](./docs/ENERGY_MANAGEMENT_SPEC.md) | Spesifikasi konsumsi daya modul dual-power (12V DC Adapter + 12V 7Ah SLA Battery). |
| [SECURITY_INCIDENT_RUNBOOK.md](./docs/SECURITY_INCIDENT_RUNBOOK.md) | SOP mitigasi insiden keamanan jaringan IoT, fail-safe relay, dan software watchdog. |
| [ACTUATOR_LATENCY_OPTIMIZATION.md](./docs/ACTUATOR_LATENCY_OPTIMIZATION.md) | Pengujian dan optimasi latensi respon aktuator jaringan lokal vs cloud. |

---

## Lisensi & Hak Cipta

Proyek ini dilisensikan di bawah lisensi open-source **[MIT License](https://opensource.org/licenses/MIT)**.  
Hak Cipta © 2026 **Regu Mawar — SMK Telkom Sidoarjo**.

Dikembangkan dengan dedikasi untuk memajukan penelitian, kemandirian pangan, dan inovasi teknologi adaptif terhadap perubahan iklim di Indonesia.
