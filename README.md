# MISTERFIX — Pakej prototaip PWA

Pakej ini mengekalkan reka bentuk prototaip semasa dan menyediakan struktur Progressive Web App (PWA) untuk ujian pemasangan melalui pelayar.

## Kandungan
- `index.html` — prototaip Customer / Technician / Admin (interaksi demo).
- `manifest.webmanifest` — metadata pemasangan PWA.
- `service-worker.js` — cache asas untuk pemuatan semula luar talian bagi fail demo.
- `icons/` — ikon aplikasi 192px dan 512px.

## Cara menjalankan
1. Hoskan keseluruhan folder ini pada hosting yang menggunakan HTTPS (contoh: domain atau hosting web). Service worker/PWA biasanya tidak aktif apabila fail dibuka terus melalui `file://`.
2. Buka URL tersebut menggunakan Chrome pada Android atau Safari pada iPhone.
3. Android: pilih menu browser > Install app / Add to Home screen.
4. iPhone: Safari > Share > Add to Home Screen.

## Had versi ini — penting
Ini masih prototaip/demo PWA, bukan sistem produksi. Data, quotation, tugasan, transaksi dan komisen belum disambungkan kepada backend/database sebenar. GPS langsung, push notification, live chat, pembayaran, refund, escrow/payout, pengesahan identiti dan warranty belum berfungsi sebagai servis produksi.

Pakej ini **belum** menghasilkan fail Android `.aab` atau iOS `.ipa`, dan belum dimuat naik ke Google Play atau Apple App Store. Penerbitan memerlukan pembangunan native/wrapper yang mematuhi polisi kedai aplikasi, backend produksi, ujian keselamatan, akaun developer dan bahan listing.

## Spesifikasi projek semasa
- Nama: MISTERFIX
- Pemilik: Individu
- Bahasa sasaran: Bahasa Melayu dan English
- Kawasan sasaran: Malaysia
- Komisen platform: 10%
- Bahagian penyedia servis: 90% (daripada nilai kerja yang layak; tertakluk kepada terma transaksi dan caj payment gateway)
- Peranan demo: Customer, Technician, Admin
GitHub connected to Vercel - MISTERFIX deployment test.
