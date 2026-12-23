# Kontribusi — Zero-Cost Studio MCP

Repositori ini **belum memiliki LICENSE** dan berstatus
kerangka/rancangan. Ketersediaan publiknya tidak memberikan lisensi, hak,
atau izin penggunaan, penyalinan, modifikasi, atau distribusi apa pun.
Ini **bukan** proyek open source.

## Siapa yang boleh berkontribusi

Hanya pihak yang memiliki izin tertulis sebelumnya dari StrategyG.
Kontribusi tanpa izin tersebut tidak diterima dan tidak menimbulkan hak
apa pun.

## Aturan bagi kontributor berizin

1. Kerja lewat branch + pull request; jangan push langsung ke `main`,
   jangan merge/deploy tanpa persetujuan eksplisit pemilik.
2. Jangan commit rahasia (`.env`, API key, token, password, private key),
   data pribadi, atau media/aset berhak cipta tanpa izin.
3. Loloskan validasi struktur/dokumen, parse JSON, dan pemindaian pola
   rahasia (CI diusulkan pada pull request standardisasi StrategyG dan
   belum aktif sampai berkas workflow ditambahkan pemilik). Bila kode
   server ditambahkan, CI wajib diperluas dengan tes nyata untuk kode itu
   — jangan mengarang tes untuk kode yang belum ada.
4. Klaim status harus jujur dan terbukti dari isi repositori: bedakan
   rancangan, kerangka, pilot, dan production-ready. Jangan menulis
   klaim "production-hardened"/"aman komersial" sebelum ada bukti
   implementasi + pengujian yang bisa diverifikasi.
5. Jangan mengubah atau menetapkan lisensi tanpa keputusan eksplisit
   pemilik.
