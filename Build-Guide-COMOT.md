## Build guide untuk comot 

1. Install `pyinstaller` dalam environment python anda (contoh: dalam `bioma`): `pip install pyinstaller`
2. Pastikan environment aktif, masuk ke folder `app/`, kemudian: `pyinstaller --onefile --noconsole app.py`
3. Masuk ke folder `dist/` dan cari file `app.exe`, jalankan. 