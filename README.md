# Zero-Cost Studio MCP

> **Status: kerangka/rancangan — belum ada kode server di repositori ini.**
> Isi `main` saat ini hanya dokumen rancangan, contoh konfigurasi, template
> workflow ComfyUI, dan contoh data proyek `PRJ_001`. Belum ada
> `server.py`, modul `modules/*.py`, atau tes yang bisa dijalankan, jadi
> repositori ini **bukan** perangkat lunak production-ready dan klaim
> "aman komersial" / bebas watermark **belum terbukti** dari isi repo.
> Repositori ini juga **belum memiliki LICENSE**: ketersediaan publiknya
> tidak memberikan hak penggunaan, penyalinan, atau distribusi apa pun.

Bagian dari payung [StrategyG](https://github.com/StrategyG) — repositori
terpisah per produk, antara lain
[RusaAi](https://github.com/StrategyG/RusaAi),
[Verity Business Intelligence MCP](https://github.com/StrategyG/Verity-Business-Intelligence-Domain-Intelligence-MCP),
dan [Reviewers](https://github.com/StrategyG/Reviewers).

## Isi repositori saat ini

| Path | Isi |
| :--- | :--- |
| `mcp_config.example.json` | Contoh konfigurasi klien MCP (path placeholder, bukan konfigurasi siap pakai) |
| `requirements.txt` | Daftar dependensi rancangan (`mcp`, `pillow`, `piper-tts`, `uvicorn`) |
| `workflows/comfyui_keyframe_template.json` | Template workflow ComfyUI dengan prompt placeholder |
| `workspace/PRJ_001/` | Contoh manifest proyek + style bible |
| `workspace/job_queue.json`, `workspace/performance_ledger.json` | Contoh skema antrean job dan ledger performa (kosong) |
| `modules/`, `workflows/` | Folder kosong (`.gitkeep`) |

## Rancangan yang didokumentasikan (belum terimplementasi di repo ini)

Rancangan awal ("v2.1") membayangkan satu MCP server modular untuk produksi
film 16:9 dan video pendek 9:16 bermodal Rp0, dengan antara lain:

- skema kanonis `blocks` + `outputs` (`schema_version: 2.0`);
- hard QC gate (loudness/true-peak via FFmpeg, deteksi black frame,
  safe-zone 9:16);
- konektor ComfyUI async dan mode waktu `vo_driven` / `beat_sfx_driven`;
- overlay lokal, emitter `.otio` untuk DaVinci Resolve Free;
- publish kit lintas platform, analitik closed-loop berbasis CSV, dan
  meta-gateway "Dot-Ready" dengan persetujuan HITL dua langkah.

Semua butir di atas adalah **rencana**, bukan fitur yang tersedia. Perintah
instalasi/menjalankan server dari README lama dihapus karena berkas yang
dirujuknya (`server.py`, `server_dot_gateway.py`, `tests/`,
`dry_run_prj001.py`) tidak ada di repositori ini.

## Verifikasi

CI **belum aktif** di repositori ini. Berkas workflow yang diusulkan
(validasi struktur/dokumen: berkas standar wajib ada, semua JSON terparse,
tidak ada pola rahasia terkomit) dilampirkan pada pull request
standardisasi StrategyG dan perlu ditambahkan ke `.github/workflows/ci.yml`
oleh pemilik dengan akses workflow. Validasi yang sama sudah dijalankan
lokal terhadap isi repo dan lulus, tetapi itu **bukan** bukti adanya
server yang berjalan.

Lihat `SECURITY.md` untuk pelaporan kerentanan dan `CONTRIBUTING.md` untuk
aturan kontribusi.
