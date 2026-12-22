# Zero-Cost Studio MCP v2.0 (Production-Hardened)

1 MCP Server Modular Monolith untuk produksi **Film (16:9, 24 fps)** dan **Video Marketing / Shorts (9:16, 30 fps)** skala besar bermodal **Rp0**, aman komersial, dan bebas *watermark*.

## Perbaikan Utama di v2.0
1. **Unifikasi Skema Kanonis `blocks` + `outputs` (`schema_version: 2.0`):** Seluruh modul membaca kontrak data yang sama dan mendukung metode *1 Konsep Jadi 5 Aset Video* serta migrasi otomatis dari v1.0.
2. **Hard QC Gate 5 Pilar Tanpa Hardcode (`modules/qc_gate.py`):** Pengukuran aktual Integrated Loudness (`-14 ± 1.5 LUFS`) dan True Peak (`<= -1.0 dBTP`) via FFmpeg `loudnorm=print_format=json`, aturan `dead_air_strict` per-output (ketat untuk 9:16, longgar untuk jeda dramatis 16:9), serta audit piksel alpha Safe Zone 9:16 via Pillow.
3. **Konektor ComfyUI Async Lengkap (`modules/visual_bridge.py`):** Injeksi dinamis berbasis `_meta.title` (`MCP_POSITIVE_PROMPT`, `MCP_NEGATIVE_PROMPT`, `MCP_SEED`, `MCP_KEYFRAME_IMAGE`) + `visual_poll_comfyui_job` untuk *polling* dan *auto-download* ke `01_raw_assets/`.
4. **Mode Ganda Waktu (`vo_driven` & `beat_sfx_driven`):** Mendukung narasi Piper TTS sekaligus adegan komedi/film non-verbal berbasis BPM x ketukan.
5. **Zero-Canva Local Overlay Engine (`modules/graphics_local.py`):** Mencetak judul kinetik dan tombol CTA PNG transparan 1080x1920 secara lokal di dalam Safe Zone (Canva tetap didukung secara opsional).
6. **DaVinci Resolve Free `.otio` Pure-Python Emitter (`modules/davinci_bridge.py`):** Menghasilkan file OpenTimelineIO 1.0 valid 6 track (`V1-V3`, `A1-A3`) tanpa kendala kompilasi C++.

## Instalasi & Uji Cepat
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v
python dry_run_prj001.py
```

## Menjalankan Server MCP
- **Mode Lokal (`stdio`):** `python server.py`
- **Mode Remote/Tim (`streamable-http`):** `MCP_TRANSPORT=streamable-http MCP_PORT=8000 python server.py`
