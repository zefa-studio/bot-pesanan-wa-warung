# Bot Pesanan WA Warung

> n8n WhatsApp ordering bot and Google Sheets logger for food stalls

🎬 **Video demo:** [demo/promo.mp4](demo/promo.mp4)

## Masalah
Pemilik warung makan dan katering sering kewalahan mencatat pesanan pelanggan yang masuk lewat WhatsApp secara bersamaan. Akibatnya, pesanan sering ada yang terlewat, salah catat, atau membuat pemilik kehabisan waktu di malam hari hanya untuk membuat rekap manual.

## Solusi
Sistem otomatisasi berbasis n8n yang mengelola pesanan WhatsApp secara instan, mencatat data ke Google Sheets, dan mengirimkan rekap harian secara otomatis.

## Fitur
- Otomatis membalas pesan masuk dan mengenali format pesanan pelanggan.
- Mencatat detail pesanan secara real-time langsung ke Google Sheets.
- Mengirimkan konfirmasi pesanan otomatis ke nomor WhatsApp pembeli.
- Menyusun dan mengirim rekap omzet serta daftar pesanan harian ke pemilik.
- Mengelompokkan status pesanan dari masuk, diproses, hingga selesai.

## Cara Kerja
1. Pelanggan mengirim pesan pesanan melalui WhatsApp.
2. n8n workflow mendeteksi pesan masuk dan memproses format pesanan.
3. Sistem mencatat detail pesanan secara real-time ke Google Sheets.
4. Sistem mengirimkan pesan konfirmasi otomatis ke WhatsApp pembeli.
5. Sistem menyusun dan mengirim rekap harian kepada pemilik warung.

## Teknologi
- n8n
- WhatsApp API
- Google Sheets

## English Summary
Home-cooked catering and local food stalls often struggle with manual WhatsApp order tracking, leading to missed items and tedious nightly bookkeeping. I built an automated workflow using n8n and Google Sheets to instantly log incoming WhatsApp orders and send daily summaries to the business owner. The result is an efficient ordering system that saves hours of manual work and eliminates human error for small food businesses.

---

Dibuat oleh **Zefa Studio**, otomasi AI & web app untuk UMKM.
Mau sistem ini di usahamu? DM kata kunci **PESAN** atau kunjungi https://lynk.id/zefa_studio
