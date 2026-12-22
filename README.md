# Zero-Cost Studio MCP (`v1.0.0`)

**Arsitektur 1 Server MCP (Modular Monolith — Single Entrypoint)** untuk produksi **Film / Animasi (16:9, 24 fps)** dan **Video Marketing (9:16, 30 fps)** skala besar dengan biaya operasional **Rp0**, presisi milidetik, dan keamanan lisensi komersial penuh.

---

## Empat Prinsip Inti Arsitektur

1. **Single Source of Truth (SSOT):** Seluruh aplikasi tidak terhubung langsung satu sama lain, melainkan membaca dan menulis ke tiga kontrak data JSON terpusat (`project_manifest.json`, `style_bible.json`, dan `quota_ledger.json`).
2. **Audio-First Timecode Lock:** Voiceover diproduksi lebih dulu memakai **Piper TTS** offline, durasinya diukur hingga milidetik oleh `ffprobe`, lalu mengunci durasi klip video, animasi gambar, serta timestamp subtitle `.srt`.
3. **Rumus Efisiensi 80/20 + ComfyUI Overflow:** Saldo harian **Google Flow (50 kredit/hari, bebas watermark, aman komersial)** dikhususkan untuk **20% adegan berdampak tinggi** (hook 0–3 detik & klimaks/hero demo). Sebanyak **80% adegan pendukung** memakai gambar gratis komersial yang dianimasikan otomatis via **FFmpeg** (smooth zoom/pan), dengan **ComfyUI Headless (Keyframe-First)** sebagai katup overflow otomatis saat kuota harian habis.
4. **Deterministic Hard QC Gate & Commercial License Guard:** Aset dari sumber gratis non-komersial atau ber-watermark (`dreamina_free`, `pixverse_free`, `vidu_free`, `suno_free`, `elevenlabs_free`) otomatis ditolak saat ingesti, dan seluruh ekspor akhir wajib lulus **Audit QC 5 Pilar** sebelum berstatus `READY_TO_PUBLISH`.

---

## Katalog 2 Resource & 13 Tool Inti MCP

| Tipe | Nama | Modul | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| **Resource** | `studio://quota/today` | `core/quota_ledger.py` | Membaca saldo kuota harian seluruh provider + auto-reset saat berganti tanggal |
| **Resource** | `studio://project/{project_id}/manifest` | `core/manifest.py` | Membaca status penuh proyek, Style Bible, adegan, timing milidetik, & laporan QC |
| **Tool 1** | `project_init` | `modules/creative.py` | Membuat folder proyek `01–04`, mengunci mode (`film`/`marketing`), dan `style_bible.json` |
| **Tool 2** | `creative_build_storyboard` | `modules/creative.py` | Memecah naskah menjadi shot 3–8 detik (mendukung metode Cross-Format *1 Konsep Jadi 5 Aset*) |
| **Tool 3** | `quota_allocate_scenes` | `modules/quota_router.py` | Alokasi otomatis 20% Google Flow Video, 80% gambar + FFmpeg, dan overflow ComfyUI |
| **Tool 4** | `audio_synthesize_vo` | `modules/audio_sync.py` | Piper TTS offline + `ffprobe` milidetik + generator `.srt` & master VO |
| **Tool 5** | `visual_export_prompt_batch` | `modules/visual_bridge.py` | Menyuntikkan Style Bible & Center-Safe Framing ke `PROMPT_SHEET_FLOW.json` |
| **Tool 6** | `visual_dispatch_comfyui_job` | `modules/visual_bridge.py` | Mengirim workflow Keyframe-First / I2V async ke ComfyUI HTTP API (`POST /prompt`) |
| **Tool 7** | `visual_ingest_and_verify` | `modules/visual_bridge.py` | Memindai `01_raw_assets/`, menegakkan License Guard, dan verifikasi metadata `ffprobe` |
| **Tool 8** | `assembly_render_clips` | `modules/assembly_engine.py` | Animasi zoom/pan FFmpeg + normalisasi non-destruktif (`libx264`, `yuv420p`, `aac`, `-14 LUFS`) |
| **Tool 9** | `bridge_sync_canva_assets` | `modules/canva_bridge.py` | Sinkronisasi aset grafis Canva Brand Kit (`01_raw_assets/gfx/`) ke track `V3` + Safe Zone |
| **Tool 10** | `bridge_build_capcut_pack` | `modules/capcut_bridge.py` | Mengemas `03_capcut_ready/` (klip bernomor, master audio ducking `-20 dB`, `.srt`, panduan) |
| **Tool 11** | `davinci_export_otio_timeline` | `modules/davinci_bridge.py` | Mencetak timeline frame-accurate `.otio` (`V1–V3`, `A1–A3`) untuk DaVinci Resolve Free |
| **Tool 12** | `qc_run_five_pillar_audit` | `modules/qc_gate.py` | Audit otomatis 5 pilar: spec ekspor, black frame, dead air `>1s`, `-14 LUFS`, lisensi & safe zone |
| **Tool 13** | `quota_consume_and_log` | `modules/qc_gate.py` | Memotong saldo kredit terpakai di `quota_ledger.json` dan mencatat histori produksi |

---

## Prasyarat & Instalasi

- **Python 3.11+**
- **FFmpeg & FFprobe** tersedia di `PATH`
- *(Opsional)* **Piper TTS** (`piper` binary + model `.onnx` di folder `models/`) untuk voiceover lokal offline

```bash
pip install -r requirements.txt
```

## Menjalankan MCP Server

### 1. Mode Lokal (Solo Operator — `stdio`)
```bash
python server.py
```

### 2. Mode Remote / Tim (`streamable-http`)
```bash
python server.py --transport streamable-http --host 127.0.0.1 --port 8080
```

## Menjalankan Uji Otomatis (End-to-End Pipeline & FFmpeg QC)

```bash
python -m unittest discover -s tests -v
```

---

## Struktur Direktori

```text
zero-cost-studio-mcp/
├── server.py
├── requirements.txt
├── pyproject.toml
├── core/
│   ├── config.py
│   ├── manifest.py
│   ├── quota_ledger.py
│   └── license_guard.py
├── modules/
│   ├── creative.py
│   ├── quota_router.py
│   ├── audio_sync.py
│   ├── visual_bridge.py
│   ├── assembly_engine.py
│   ├── canva_bridge.py
│   ├── capcut_bridge.py
│   ├── davinci_bridge.py
│   └── qc_gate.py
├── tests/
│   └── test_studio_pipeline.py
├── audio_vault/
├── models/
└── workspace/
```
