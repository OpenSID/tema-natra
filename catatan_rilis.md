Catatan Rilis v2611.0.0 :

### KOMPATIBILITAS :
1. Penyesuaian kompatibilitas OpenSID 2611: 27 view baru di-port dari Esensi v2610 (laporan bulanan, laporan perkembangan, pengumuman, widget video, sidenav statistik, data-tamu, apbdes, artikel, komentar, headline, widget area/posisi, dan 14 commons) — paritas view 100% dengan Esensi.
2. Template kini memakai commons/header, commons/footer, dan loading_screen baru; sticky share di halaman detail artikel.
3. Verifikasi live di OpenSID v2611.0.2: homepage, artikel, laporan bulanan, laporan perkembangan, statistik, pembangunan, peta, dan pengaduan semua 200.

### PERBAIKAN :
1. Versi footer diperbarui ke v2611.0.0 (fallback THEME_VERSION di commons/meta.blade.php + theme.json; core tidak mendefinisikan THEME_VERSION, jadi footer mengikuti nilai fallback — sebelumnya hardcode v2409.0.0 yang salah).
2. Gambar Bsre di footer 404 (path ganda assets/assets/) — diperbaiki.
3. Include corona-widget/corona-local yang tidak ada filenya — dihapus.
4. Peta: PENGATURAN_WILAYAH dan PENGATURAN_INFRASTRUKTUR tampil sebagai string 'Array' sehingga layer default tidak aktif — kini @json, checkbox layer tercentang benar.
5. Kolom cari double-escape (a"b tampil a&amp;quot;b) — diperbaiki.
6. Token CSRF (anti-csrf.js + jquery.cookie) ke-load 2x di tiap halaman — kini 1x.
7. Peta: label marker kantor kini 'Kantor {sebutan_desa}' (argumen ke-6 set_marker_desa_content, mengikuti Esensi 2611.1.0 / #12214) — sebelumnya label default 'Kantor Desa' meski sebutan desa bukan Desa.

### KEAMANAN :
1. Pesan flash notifikasi (success/error/warning/information) di pengaduan kini escaped — sebelumnya raw.
2. Nama menu dinamis kini escaped — sebelumnya raw.

### TEKNIS :
1. Hapus 6 file mati tanpa referensi: partials/footer_top, footer_bottom, menu_head, header, header2, widgets/jadwal_sholat.
2. Menu Pengaduan lokal ditambah sebagai fixture uji (verifikasi form + flash pengaduan live).

Catatan Rilis v2409.0.0 :

### TEKNIS :
1. Penyesuaian halaman statis.
2. Penyesuaian halaman 404.
3. Penyesuaian judul halaman statistik.
