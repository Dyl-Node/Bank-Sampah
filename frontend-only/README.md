# Frontend Bank Sampah

Folder ini berisi berkas frontend saja: HTML, CSS, JavaScript, dan aset statis.
Tidak ada kode backend atau konfigurasi CodeIgniter di folder ini.

Frontend memanggil API pada path relatif `api/...`, sehingga fitur yang
membutuhkan data tidak berjalan hanya dengan membuka `index.html` atau
meng-host folder ini sebagai situs statis. Jalankan bersama backend CodeIgniter
dengan origin yang sama agar pemanggilan API berfungsi.

Tidak diperlukan proses build untuk berkas frontend ini.
