MODAL & MARGIN — PWA

Isi paket:
- index.html          Aplikasi utama (unggah sebagai index.html)
- manifest.json       Identitas dan konfigurasi PWA
- service-worker.js   Cache offline dan pembaruan versi
- icon-192.png        Ikon PWA
- icon-512.png        Ikon PWA

CARA MEMPERBARUI GITHUB PAGES
1. Sebelum mengganti file, buka aplikasi lama dan pilih Riwayat & Backup > Ekspor backup JSON.
2. Buka repository GitHub yang sebelumnya dipakai untuk Modal & Margin.
3. Unggah/ganti kelima file di atas pada folder utama repository. Pastikan nama index.html, manifest.json, service-worker.js, icon-192.png, dan icon-512.png tepat.
4. Commit perubahan dan tunggu GitHub Pages selesai menerbitkan.
5. Buka URL aplikasi lama. Jika tampilan belum berubah, tutup aplikasi, muat ulang halaman, atau hapus cache situs lalu buka kembali.
6. Data localStorage pada origin/domain yang sama biasanya tetap tersedia. Jangan menghapus data situs/browser. Jika data kosong, gunakan Impor backup JSON.
7. Setelah aplikasi baru terbuka, ekspor backup sekali lagi sebagai cadangan.

CATATAN DATA
- Data utama disimpan lokal di browser/perangkat, bukan sinkronisasi cloud.
- Pembaruan ini mempertahankan key localStorage lama: modalMarginDB dan modalMarginDraft.
- Selalu simpan backup JSON sebelum mengganti perangkat, browser, domain, atau menghapus data situs.
- Kurs mata uang yang dipakai pada batch disimpan sebagai snapshot kurs saat pembelian dicatat.
- Konversi kurs otomatis memerlukan internet; aplikasi dan data lokal tetap dapat dibuka offline.
