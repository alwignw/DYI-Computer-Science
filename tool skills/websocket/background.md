# Latar Belakang Dibuatnya WebSocket

## Masalah awal: HTTP tidak dirancang untuk real-time

HTTP dibuat awal 1990-an untuk mengambil **dokumen statis** (halaman web). Polanya sederhana: client minta, server jawab, selesai. Server tidak punya cara untuk menghubungi client lebih dulu.

Saat web berkembang menjadi **aplikasi** (webmail, chat, harga saham, dashboard) pada pertengahan 2000-an, kebutuhan "server memberi kabar duluan" makin banyak. Pengembang lalu membuat berbagai akal-akalan.

## Solusi darurat sebelum WebSocket

**1. Polling.** Client bertanya terus-menerus: "Ada data baru? Ada data baru? Ada data baru?" setiap beberapa detik. Sebagian besar jawabannya "tidak ada", jadi boros bandwidth dan beban server. Kalau interval diperpanjang, datanya jadi terlambat.

**2. Long polling.** Client bertanya, lalu server **menahan** request itu sampai ada data baru (atau timeout), baru dijawab. Client langsung bertanya lagi setelah menerima jawaban. Lebih baik dari polling biasa, tapi tetap memakai satu siklus request-response penuh untuk setiap pesan.

**3. Comet / hidden iframe / Server-Sent Events.** Berbagai teknik menjaga koneksi HTTP tetap terbuka untuk mengalirkan data. Cenderung hacky, tidak konsisten antar browser, dan umumnya hanya satu arah (server ke client).

## Kenapa semua itu bermasalah

- **Overhead header besar.** Setiap request HTTP membawa header (cookie, user-agent, dll.) yang bisa ratusan sampai ribuan byte, padahal isi pesannya mungkin hanya beberapa byte.
- **Latensi tinggi.** Ada jeda antara data tersedia di server dan client menyadarinya.
- **Boros koneksi.** Membuka dan menutup koneksi berulang kali itu mahal.
- **Tidak benar-benar dua arah.** Client dan server tidak bisa mengirim kapan saja secara setara.
- **Kompleks.** Developer harus mengelola dua koneksi (satu untuk menerima, satu untuk mengirim) dan menyinkronkannya.

## Lahirnya WebSocket

Kebutuhannya jelas: **satu koneksi persisten, dua arah, overhead kecil, dan tetap kompatibel dengan infrastruktur web yang ada** (port 80/443, proxy, firewall).

Garis waktu singkat:

- **2008-2009**: Ian Hickson dan tim HTML5 (WHATWG) merancang WebSocket. Awalnya bernama "TCPConnection" dalam spesifikasi HTML5, lalu diganti.
- **2009-2010**: Chrome dan browser lain mulai mendukungnya.
- **2011**: Distandarkan oleh IETF sebagai **RFC 6455**, bersama WebSocket API di W3C.
- Sejak itu didukung hampir semua browser modern.

## Keputusan desain yang penting

- **Dimulai dari HTTP handshake.** Ini disengaja agar bisa lewat port 80/443 dan infrastruktur yang sudah ada, tanpa perlu membuka port baru di firewall.
- **Setelah itu berpindah ke protokol ringan.** Pesan dikirim sebagai *frame* dengan header hanya sekitar 2-14 byte, jauh lebih kecil dari header HTTP.
- **Full-duplex.** Kedua sisi bebas mengirim kapan saja.
- **Aturan keamanan browser (origin).** Browser menyertakan header `Origin` saat handshake agar server bisa menolak koneksi dari situs yang tidak dikenal.

## Ringkasan

| Era | Pendekatan | Kelemahan utama |
|---|---|---|
| Awal | Polling | Boros, terlambat |
| Menengah | Long polling / Comet | Rumit, tetap overhead per pesan |
| Standar baru | **WebSocket** | Koneksi persisten perlu pengelolaan (reconnect, heartbeat, skalabilitas) |

Intinya, WebSocket dibuat karena **web berubah dari kumpulan dokumen menjadi platform aplikasi**, sementara HTTP tidak dirancang untuk komunikasi dua arah secara real-time.

Jika tertarik, saya bisa lanjutkan dengan perbandingan **WebSocket vs Server-Sent Events vs Long Polling** untuk membantu memilih mana yang cocok di kasus tertentu.