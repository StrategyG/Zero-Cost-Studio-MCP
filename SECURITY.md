# Keamanan — Zero-Cost Studio MCP

Repositori ini berstatus kerangka/rancangan (belum ada kode server) dan
belum memiliki LICENSE; dokumen ini tidak memberikan hak penggunaan apa
pun atas isinya.

## Melaporkan kerentanan

- Laporkan secara privat ke pemilik repositori (StrategyG) melalui kanal
  kontak yang disepakati. Jangan membuka issue publik berisi detail
  eksploitasi, kredensial, atau data pribadi.
- Sertakan: berkas/komponen terdampak, langkah reproduksi tanpa data
  nyata, dampak yang diamati, dan saran mitigasi bila ada.
- Jangan menguji terhadap sistem/akun pihak lain dan jangan melakukan
  pengujian yang mengganggu layanan (DoS, spam, brute-force) tanpa izin
  tertulis sebelumnya.

## Praktik operator (ringkas)

- Jangan commit rahasia: `.env`, API key, token, password, atau private
  key. Pola `.gitignore` membantu, tetapi bukan pengganti pemeriksaan
  sebelum commit.
- Contoh konfigurasi (`mcp_config.example.json`) hanya berisi placeholder;
  nilai nyata (path lokal, token gateway, URL layanan) tetap di mesin
  operator dan tidak masuk repositori.
- Dugaan kebocoran kredensial = rotasi segera, lalu laporkan secara privat.
