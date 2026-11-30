# VIBE_DYNAMICISLAND# 

VIBE adalah island desktop native Windows berbasis Python dan PyQt6. Tidak menggunakan Electron atau WebView.

## Menjalankan

Python 3.10 atau lebih baru diperlukan. Dari folder `vibe`, siapkan environment dan dependensi:

```bat
py -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Jalankan `run.bat` untuk membuka aplikasi tanpa jendela terminal, atau jalankan `.venv\Scripts\python.exe app.py` saat ingin melihat keluaran debug.

Saat aplikasi VIBE aktif, tekan `Ctrl+Q` untuk keluar sepenuhnya. Tombol **Nonaktifkan VIBE** juga tersedia di pengaturan dan meminta konfirmasi sebelum keluar.

## Fitur

- Island transparan, frameless, always-on-top, dengan mode ringkas, expanded, peek bar, animasi, dan auto-hide.
- Panel baterai memakai `psutil`; ketersediaan informasi baterai mengikuti dukungan perangkat dan Windows.
- Tab Sistem menampilkan dial interaktif CPU dan RAM; metrik diperbarui hanya saat tab tersebut terbuka di panel expanded.
- Jadwal Subuh, Dzuhur, Ashar, Maghrib, dan Isya dihitung lokal secara offline dari koordinat kota. Ini perkiraan astronomis; metode resmi setempat dapat menghasilkan beberapa menit perbedaan.
- Kalender dan tugas harian serta riwayat notifikasi tersimpan di `data.json`; pilihan kota dan auto-hide tersimpan di `config.json`.
- System tray menyediakan tampil/sembunyi, pengaturan, dan keluar.

Kota yang tersedia: Jakarta, Bandung, Surabaya, Yogyakarta, Medan, Makassar, Denpasar, dan Jayapura. Interval auto-hide dapat dipilih dari nonaktif sampai 1 menit; nilai awal 10 detik.
