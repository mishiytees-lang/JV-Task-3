JV TASK 3.0 — INTERFACE BAHARU

Fail dalam pakej:
- index.html — aplikasi utama dengan menu Dashboard, Task, Bayaran, Dokumen dan Backup.
- manifest.webmanifest — nama aplikasi untuk pemasangan pada telefon.
- sw.js — cache versi interface dan modul dokumen baharu.
- README.txt — panduan ini.

PERUBAHAN
- Navigasi menu bawah untuk paparan telefon.
- Dashboard ringkas dengan jumlah nilai task, bayaran diterima, bayaran dibuat, baki belum terima dan baki tunai bersih.
- Senarai task dan pecahan kewangan setiap task.
- Rekod bayaran diterima/dibuat yang dipautkan kepada task.
- Tiada menu kategori atau pengurusan kategori.
- Klien boleh ditaip terus dalam maklumat task.
- Menu Dokumen untuk PO, PV, Quotation (QT), Invoice (INV), Receipt (RCP) dan Delivery Order (DO).
- Nombor dokumen automatik mengikut jenis dan tahun.
- Profil perniagaan boleh dikosongkan, diisi atau diubah kemudian melalui Backup & Tetapan.
- Cetak dokumen melalui dialog cetakan telefon/komputer dan pilih Save as PDF jika tersedia.
- Backup JSON merangkumi dokumen dan profil perniagaan.

CARA KEMAS KINI REPOSITORY JV-Task-3
1. Buat backup daripada aplikasi semasa jika sudah ada rekod.
2. Buka repository mishiytees-lang/JV-Task-3.
3. Gantikan index.html, manifest.webmanifest, sw.js dan README.txt dengan fail daripada pakej ini.
4. Pastikan ketiga-tiga fail berada di root repository.
5. Commit changes dan tunggu GitHub Pages selesai deploy.
6. Buka semula aplikasi. Jika masih paparan lama, tutup aplikasi sepenuhnya dan buka semula.

DATA
- Versi ini menyimpan data di localStorage dengan kunci khusus JV Task 3.0.
- Semasa kemas kini pertama, ia membuat salinan sekali sahaja daripada kunci data versi semasa ke storan khusus baharu. Data asal tidak dipadam.
- Selepas itu data JV Task 3.0 tidak berkongsi kunci dengan aplikasi JV Task lama.
- Data disimpan pada browser/peranti ini. Backup secara berkala.

PENGIRAAN
- Baki belum terima = nilai task - bayaran diterima yang dipautkan kepada task.
- Baki tunai bersih = jumlah bayaran diterima - jumlah bayaran dibuat.
- Bayaran dibuat tidak menolak baki belum terima.

NOTA MODUL DOKUMEN
- Dokumen disimpan berasingan daripada transaksi bayaran. Mencipta Receipt atau PV pada versi ini tidak secara automatik mencipta transaksi kewangan; rekodkan transaksi di menu Bayaran juga.
- Template dokumen ialah template operasi umum. Semak keperluan cukai, kontrak dan e-Invois yang terpakai sebelum digunakan sebagai dokumen rasmi.
- Nombor dokumen tidak direka untuk dipadam dan digunakan semula; elakkan memadam data dokumen daripada storan.
