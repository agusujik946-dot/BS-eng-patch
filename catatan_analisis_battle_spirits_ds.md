# Catatan analisis ROM Battle Spirits Digital Starter (JP) - BB4J

## Struktur NDS
- Header: kode game BB4J. ARM9 di 0x4000 (ukuran 0x820CC), ARM7 di 0xDBE00.
- FNT di 0x102400, FAT di 0x102600 (hanya 15 file).
- Isi utama: files.brp (ID 9, offset 0x103400, 32.653.824 byte), filesSub.brp (ID 11, offset 0x2027800, 14.192.640 byte), sound_data.sdat (ID 12).

## Arsip BNRP (files.brp)
- Header "BNRP" (16 byte), lalu blok "RBNL" di 0x10 (ukuran 0x8530, 8515 entri; tampaknya daftar hash nama, terurut).
- Blok "RBAC" di 0x8540: jumlah 8515, lalu tabel offset u32 (relatif ke awal arsip, bukan ke RBAC). Offset tidak terurut; ukuran file = selisih ke offset terdekat berikutnya. Data dimulai ~0x19000, rata 0x200.
- Ditemukan 1103 chunk "\x1bLuaQ" (Lua 5.1).

## Skrip Lua
- Sebagian chunk polos (bytecode Lua 5.1 standar, mis. lua/stage/battlefield/noticedispportal.lua, mengandung string seperti ISRUN, YIELD, RAMGET).
- Sebagian chunk terkompresi dengan skema mirip LZSS: byte flag (8 item, MSB dulu, 1 = token 2 byte, 0 = literal) dan token yang tampaknya berisi panjang di nibble atas byte pertama dan offset 12 bit. Titik awal aliran dan aturan panjang/offset BELUM terkonfirmasi.
- Contoh potongan yang berhasil dibaca (flag 00/82/08/...): literal "ode_p", "be", "com", "LUA", "VAL", "UEGET", "ARGV01", "effectid", "card", "PLAYER", "engin".
- Pencarian teks Shift-JIS/UTF-8 di seluruh arsip tidak menemukan teks bersih; semua hasil berupa noise. Jadi teks (nama kartu, efek, menu) ada di data terkompresi.

## Yang masih dibutuhkan
1. Algoritma kompresi yang tepat (cek rutin dekompresi di ARM9 memakai Ghidra atau debugger emulator).
2. Lokasi dan format tabel teks setelah didekompresi.
3. Cek font (glyph Latin) dan lebar kotak teks.
4. Penyusunan ulang arsip dan pembuatan patch xdelta, lalu uji di emulator.
