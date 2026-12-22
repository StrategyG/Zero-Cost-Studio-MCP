# Zero-Cost Studio MCP v2.1 (Production-Hardened + Closed-Loop & Dot-Ready)

1 MCP Server Modular Monolith untuk produksi **Film (16:9, 24 fps)** dan **Video Marketing / Shorts (9:16, 30 fps)** skala besar bermodal **Rp0**, aman komersial, bebas *watermark*, lengkap dengan **Publish Kit lintas platform**, **Closed-Loop Analytics CSV tanpa OAuth**, dan **Dot-Ready Meta-Gateway**.

## Fitur Inti v2.0 (Fondasi Produksi)
1. **Unifikasi Skema Kanonis `blocks` + `outputs` (`schema_version: 2.0`):** Mendukung metode *1 Konsep Jadi 5 Aset Video* (16:9 ke 9:16) serta migrasi otomatis dari v1.0.
2. **Hard QC Gate 5 Pilar Tanpa Hardcode (`modules/qc_gate.py`):** Pengukuran aktual Integrated Loudness (`-14 ± 1.5 LUFS`) & True Peak (`<= -1.0 dBTP`) via FFmpeg `loudnorm`, aturan `dead_air_strict` per output, deteksi black frame, Commercial License Guard, serta audit piksel alpha Safe Zone 9:16 via Pillow.
3. **Konektor ComfyUI Async Lengkap (`modules/visual_bridge.py`):** Injeksi dinamis berbasis `_meta.title` (`MCP_*`) + `visual_poll_comfyui_job` untuk *polling* dan *auto-download* ke `01_raw_assets/`.
4. **Mode Ganda Waktu (`vo_driven` & `beat_sfx_driven`):** Narasi Piper TTS offline + `.srt` per output, sekaligus adegan non-verbal berbasis BPM × ketukan.
5. **Zero-Canva Local Overlay Engine (`modules/graphics_local.py`):** Overlay PNG transparan 1080x1920 di Safe Zone 9:16 (Canva tetap didukung opsional).
6. **DaVinci Resolve Free `.otio` Pure-Python Emitter (`modules/davinci_bridge.py`):** OpenTimelineIO 1.0 valid 6 track (`V1-V3`, `A1-A3`) tanpa kompilasi C++.

## Ekstensi Baru di v2.1
1. **Modul Publish Kit Native-First (`modules/publish_kit.py`):** Tool `publish_build_kit` hanya aktif jika output lulus QC (`READY_TO_PUBLISH`) dan menghasilkan `workspace/{PRJ_ID}/04_final_export/PUBLISH_KIT.json` (`schema_version: "2.1"`) untuk 5 platform (**YouTube Long-Form 16:9**, **YouTube Shorts**, **TikTok**, **Instagram & FB Reels**, **Shopee Video**) tanpa bot auto-post agar fitur native (keranjang kuning/oranye, trending audio, cover frame, related video) tetap 100% utuh.
2. **Closed-Loop Analytics CSV Tanpa OAuth (`modules/analytics_inbox.py`):** Tool `analytics_ingest_csv_report` mengurai ekspor CSV mingguan dari `workspace/analytics_inbox/` ke log append-only `workspace/performance_ledger.json`, lalu `analytics_recommend_next_batch` meranking varian hook (`H1`/`H2`/`H3`), slot jam tayang WIB terbaik, serta memicu peringatan *kill-switch review*.
3. **Cross-Project Pulse Aggregator (`core/pulse_aggregator.py`):** Resource `studio://workspace/pulse` (< 200 ms) dan `studio://analytics/summary` untuk ringkasan instan lintas proyek, saldo kuota, status antrean job, dan performa hook.
4. **Dot-Ready Meta-Gateway (`modules/dot_facade.py` & `server_dot_gateway.py`):** 4 Meta-Intent Tools (`studio_get_pulse`, `studio_plan_project`, `studio_dispatch_pipeline`, `studio_approve_publish`) dengan *Voice-Safe Response Payload* (maks. 2 kalimat natural), *Anti Cross-Project Bleed* (wajib `project_id` eksplisit), *Zero Secret in LLM Context* (auth Remote MCP wajib lewat HTTP Header), *Async Job Queue* (`workspace/job_queue.json`), dan *2-Step HITL Approval*.

## Instalasi & Uji Cepat
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v
python dry_run_prj001.py
```

## Menjalankan Server MCP
- **Server Inti Lokal (`stdio`):** `python server.py`
- **Server Inti Remote (`streamable-http`):** `MCP_TRANSPORT=streamable-http MCP_PORT=8000 python server.py`
- **Dot-Ready Meta-Gateway (`stdio` / `streamable-http`):**
  - Lokal: `python server_dot_gateway.py`
  - Remote: `MCP_TRANSPORT=streamable-http MCP_PORT=8001 STUDIO_GATEWAY_TOKEN=<token> python server_dot_gateway.py`
