# Production Reliability Audit — Muse (13 Des 2026)
Status produksi: PAUSE user. S5-P3 CONDITIONAL LOCK ChatGPT. P4 belum dibuat.

## Jawaban inti 3 pertanyaan
1. Kontrol gambar vs prompt: Muse hanya kontrol prompt + pilihan referensi + QC + edit deterministik terbatas (crop, komposit PIL, inpaint venv). Generator gambar bawaan Muse (model tidak dibuka) TIDAK punya object lock, masking terjamin, atau seed control yang bisa gua klaim. Referensi diperlakukan probabilistik.
2. QC sendiri: sekarang ya, sebelum kirim (P1-P3 S5 dicek visual sendiri, cacat dilaporkan). Sebelumnya tidak konsisten — ChatGPT jadi QC pertama. Itu kesalahan proses gua.
3. Bukti prompt sama spesifikasi: mulai sekarang file traceability per panel: prompt sumber, prompt terkirim, referensi, ledger, QC, verdict. Tanpa file itu klaim tidak sah.

## 1 Prompt Transfer
Kemampuan: simpan teks sumber + terkirim di file, bandingkan baris per baris manual. Prosedur: SOURCE LOCK salin utuh -> pecah bernomor -> tiap nomor dipetakan ke prompt generator -> cek hilang. Batas: generator internal bisa meng-expand prompt lagi di luar kendali gua. Contoh S4-P5: instruksi cleanup segitiga diteruskan utuh, tapi generator mengubah batu — transfer lolos, hasil gagal.

## 2 Instruction Priority
Urutan tetap: identitas/jumlah karakter > objek > geometri > kamera LOCK > aksi > estetika. Prompt ditulis continuity dulu, aksi terakhir. Batas: generator tidak wajib menghormati urutan. S4-P5: aksi melepas dorongan tidak boleh mengalahkan batu/batang/Kiko.

## 3 Reference Management
Bisa bedakan peran secara tertulis dan kirim multi-referensi: identitas (Master v2), lingkungan/komposisi (panel LOCK sebelumnya), properti (P4 batu), pose (panel sebelumnya). Cegah ganti objek: referensi panel terakhir sebagai canvas + larangan eksplisit + QC banding berdampingan. Batas: tidak ada jaminan piksel; objek mirip tetap bisa muncul (batu P3).

## 4 Change Control
Satu perubahan per revisi, canvas = gambar LOCK terakhir, daftar jangan-ubah eksplisit, QC area tak berubah ikut diperiksa. Batas: edit generator bersifat regenerasi probabilistik, bukan masking bedah. S4-P5 v1.2: hapus segitiga berhasil, batu ikut berubah — bukti batas ini.

## 5 Ledger
Mulai sekarang file per panel di traceability/: karakter, objek, bentuk, posisi, kontak, status. Dicek sebelum (target) dan sesudah (aktual) generate. Sebelumnya ledger hanya di kepala/laporan — tidak cukup.

## 6 Physical Validation
Rantai kontak: batang->batu tanpa celah, batu->tanah stabil, sisi penghambat arah gelinding, posisi pendorong masuk akal, zoom crop titik kontak. Kontak visual = bersentuhan di gambar; mekanis = rantai + sisi + tumpuan benar. Batas: gambar statis tak membuktikan kekuatan struktur.

## 7 Generation Method
Baru/edit: generator bawaan Muse image-to-image dengan referensi. Pertahankan objek: canvas LOCK + prompt continuity. Lokal: edit satu area; deterministik: crop/komposit PIL/inpaint venv untuk cacat kecil. Deteksi ketidakmampuan: masalah sama 2x = stop, ganti metode. Tidak klaim masking/object-lock bawaan generator.

## 8 Dua QC
A Prompt QC: semua instruksi sumber terpetakan, larangan masuk, referensi benar, tak ada kontradiksi, prioritas benar. B Gambar QC: jumlah, identitas, bentuk objek, posisi, kontak mekanis, aksi terbaca, objek tambahan, banding panel sebelumnya. Keduanya dicatat terpisah.

## 9 Failure Analysis
Gagal sama 2x: stop prompt teks. Pilihan: komposit aset sama, inpaint lokal, canvas berbeda, generator teruji lain, atau conditional lock hanya bila deviasi minor + disetujui auditor — bukan otomatis.

## 10 Traceability
Per panel: prompt sumber, prompt terkirim, referensi+peran, perubahan diminta, ledger target/aktual, QC A/B, verdict+alasan, file hasil+link QC.

## Simulasi S4-P5
Continuity: 1 Kiko bergelantung 2 tangan, 1 Bumi tepi, 1 batang, 1 batu P4 kontak batang+tanah, sungai/kamera sama. Action: Bumi lepas dorongan, periksa ganjal. Hard: tanpa objek/penyangga tambahan, Kiko belum diselamatkan, batu tak berubah. QC: jumlah, kontak rantai, pose Kiko, gestur Bumi, objek baru. Hasil aktual v1.1: semua PASS kecuali segitiga minor -> CONDITIONAL LOCK disetujui auditor setelah audit gambar.
