# Analisis Version Control System dan Praktik Commit Message

**Tugas 2 - Standarisasi Coding**

- Nama: Afreiza Danda Alfalah
- NIM: E41250276
- Kelas: D-4 Teknik Informatika, Golongan A

## Pendahuluan

Version control system (VCS) digunakan untuk melacak perubahan sumber kode, mengelola versi, serta memudahkan kolaborasi antarpengembang. Dua model utama yang dikenal adalah centralized VCS (CVCS) dan distributed VCS (DVCS).

## Perbandingan CVCS dan DVCS

| Aspek | CVCS | DVCS |
|---|---|---|
| Penyimpanan | Satu server pusat menyimpan riwayat utama | Setiap klien memiliki salinan repository lengkap |
| Kerja offline | Terbatas; sebagian besar operasi memerlukan server | Dapat commit dan melihat riwayat secara lokal |
| Kegagalan server | Berpotensi menghentikan kerja tim | Klien lain dapat menjadi cadangan repository |
| Kecepatan | Banyak operasi bergantung pada jaringan | Operasi lokal umumnya lebih cepat |
| Contoh | SVN, CVS, Perforce | Git, Mercurial, Bazaar |

CVCS cocok untuk lingkungan yang membutuhkan kontrol akses terpusat dan alur kerja sederhana. DVCS lebih sesuai untuk proyek modern yang membutuhkan cabang, integrasi eksternal, kerja offline, dan kolaborasi tinggi.

## Mengapa Git Lebih Populer daripada SVN

1. **Terdistribusi:** setiap pengembang memiliki riwayat lengkap sehingga tidak sepenuhnya bergantung pada server.
2. **Branching cepat:** cabang Git ringan dan efisien untuk pengembangan fitur atau perbaikan terpisah.
3. **Performa:** commit, log, diff, dan branch banyak dilakukan secara lokal.
4. **Ekosistem luas:** GitHub, GitLab, dan Bitbucket menyediakan hosting serta kolaborasi yang terintegrasi.
5. **Integritas data:** objek Git menggunakan hash SHA untuk mendeteksi perubahan dan menjaga konsistensi.
6. **Komunitas besar:** dokumentasi, tutorial, IDE, dan perangkat CI/CD mendukung Git secara luas.
7. **Digunakan pada proyek besar:** penggunaan Git pada pengembangan Linux membuktikan skalabilitasnya.

## Contoh Commit Message yang Baik

| No | Commit Message | Alasan |
|---|---|---|
| 1 | `feat(auth): add Google OAuth login` | Tipe feat menunjukkan fitur baru dan scope auth menjelaskan area perubahan |
| 2 | `fix(api): handle null response on /users` | Tipe fix jelas dan deskripsi menjelaskan kondisi bug serta endpoint |
| 3 | `docs(readme): update installation steps` | Tipe docs tepat untuk dokumentasi dan scope menjelaskan dokumen |
| 4 | `refactor(utils): simplify email validator` | Tipe refactor menjelaskan penyederhanaan tanpa mengubah perilaku |
| 5 | `test(auth): add unit test for login` | Tipe test jelas serta scope dan tindakan pengujian spesifik |

Format commit yang disarankan adalah `<type>(<scope>): <description>`. Gunakan imperative mood, panjang subject sekitar maksimal 50 karakter, dan jangan akhiri subject dengan titik.

## Kesimpulan

CVCS menggunakan server pusat, sedangkan DVCS memberikan salinan repository lengkap kepada setiap klien. Git menjadi pilihan populer karena distribusi, branching cepat, performa lokal, ekosistem luas, integritas data, dan dukungan komunitas. Commit message yang konsisten mempermudah pembacaan riwayat dan kolaborasi.

## Referensi

- Chacon, Scott dan Ben Straub. *Pro Git*.
- Dokumentasi resmi Git: https://git-scm.com/doc
- Conventional Commits: https://www.conventionalcommits.org/
