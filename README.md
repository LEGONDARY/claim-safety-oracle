# claim-safety-oracle

Oracle keamanan klaim berbasis **GenLayer**: sebuah Intelligent Contract yang memakai validator AI untuk menilai apakah sebuah klaim aman dicairkan, perlu ditinjau manual, atau harus ditolak.

## Masalah

Kontrak pintar biasa hanya bisa memeriksa aturan yang kaku dan terstruktur. Padahal keamanan klaim — misalnya klaim asuransi, refund, atau reward — bergantung pada bukti yang tidak terstruktur: deskripsi kejadian, tautan bukti, riwayat pengaju, dan sinyal kecurangan. Penilaian seperti itu butuh penalaran, bukan sekadar perbandingan angka.

## Cara kerja di GenLayer

1. Pengaju mengirim klaim beserta bukti (deskripsi, tautan dokumen/foto, dan nilai klaim) ke Intelligent Contract.
2. Kontrak meminta validator AI GenLayer menilai bukti tersebut secara non-deterministik: konsistensi cerita, kelengkapan bukti, dan indikasi penipuan.
3. Para validator mencapai konsensus melalui mekanisme Optimistic Democracy GenLayer, sehingga keputusan tidak bergantung pada satu model AI saja.
4. Kontrak mencatat hasil akhir sebagai salah satu status: `SAFE` (aman dicairkan), `REVIEW` (perlu tinjauan manual), atau `REJECT` (ditolak), lengkap dengan skor risiko dan alasan singkat.

## Fitur utama

- Penilaian bukti klaim yang tidak terstruktur langsung di dalam kontrak.
- Skor risiko dan alasan keputusan yang transparan dan dapat diaudit on-chain.
- Ambang batas nilai klaim: klaim besar otomatis diarahkan ke tinjauan manual.
- Riwayat keputusan per pengaju untuk mendeteksi pola klaim berulang yang mencurigakan.

## Status

Proyek ini adalah rancangan Intelligent Contract GenLayer. Implementasi kontrak dan antarmuka pengguna akan ditambahkan pada tahap berikutnya.
