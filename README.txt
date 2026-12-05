JV TASK 3.0 — PAKEJ LENGKAP

Kandungan folder:
1. index.html
   Aplikasi utama JV Task 3.0.

2. manifest.webmanifest
   Tetapan pemasangan aplikasi sebagai PWA pada telefon.

3. sw.js
   Service worker untuk cache/offline dan kemas kini versi 3.0.

4. README.txt
   Panduan ringkas pemasangan dan kemas kini.

CARA KEMAS KINI REPOSITORY GITHUB SEDIA ADA
1. Buat backup JV Task yang sedang digunakan terlebih dahulu.
2. Buka repository: mishiytees-lang/JV-Task
3. Gantikan fail index.html dengan index.html daripada pakej ini.
4. Gantikan fail sw.js dengan sw.js daripada pakej ini.
5. Kekalkan manifest.webmanifest dan README.txt; jika mahu, gantikan dengan versi dalam pakej ini juga.
6. Pastikan semua fail berada di root repository (aras yang sama), bukan di dalam folder tambahan.
7. Commit changes.
8. Tunggu GitHub Pages selesai deploy.
9. Buka semula laman JV Task. Jika masih memaparkan versi lama, tutup tab dan buka semula selepas beberapa minit.

PENTING TENTANG DATA
- Aplikasi menyimpan data secara setempat dalam browser/peranti.
- Buat Backup data sebelum kemas kini.
- Bayaran perlu dipautkan kepada task.
- Rekod bayaran lama yang belum mempunyai task akan dipaparkan sebagai belum dipautkan. Edit rekod tersebut dan pilih task yang betul.
- Jangan padam data browser atau clear website data jika belum mempunyai backup.

PENGIRAAN
- Baki belum terima task = Nilai task - jumlah bayaran diterima bagi task itu.
- Baki tunai task = bayaran diterima - bayaran dibuat bagi task itu.
- Kumulatif semua task memaparkan jumlah nilai task, jumlah diterima, jumlah dibuat, jumlah belum terima dan baki tunai keseluruhan.
- Baki belum terima dan baki tunai ialah dua ukuran berbeza.

PEMASANGAN PWA
Selepas GitHub Pages diterbitkan:
1. Buka URL JV Task melalui Safari pada iPhone.
2. Tekan Share.
3. Pilih Add to Home Screen.
4. Namakan JV Task dan tekan Add.
