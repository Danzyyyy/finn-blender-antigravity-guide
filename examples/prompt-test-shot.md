# Template Prompt Test Shot

Salin template ini ke file `PROMPT_BLENDER_TEST.md` di folder project kamu, lalu ganti bagian dalam kurung siku.

```text
Pakai skill finn-x-blender-mcp modul [W04 untuk Minecraft / W05 untuk Ricks Clips].
Kerjakan test shot saja. Jangan lanjut ke full scene.

Project:
- Judul: [judul video]
- Format: vertikal 1080x1920, 30 fps
- Durasi final mengikuti voice: [durasi] detik. Jangan dipadatkan ke 60 detik.
- Jumlah shot final nanti: [misalnya 20] shot
- Setting bawaan 3840x2160 dari skill tidak dipakai untuk video ini.

Voice dan timing:
- File voice: [path voice]
- Timing: [path words.json / turn-timing.json / daftar timing]

Test shot yang dibuat:
- Shot nomor: [misalnya 13]
- Momen hero: [jelaskan satu momen paling penting]
- Karakter: [nama dan ciri karakter]
- Benda penting yang harus terlihat: [item / monster / bangunan]
- Ekspresi: [ekspresi tiap karakter]
- Referensi gaya: [path gambar referensi, kalau ada]

Aturan:
- Bangun satu adegan hero saja.
- Render 3 still: sebelum, puncak, dan sesudah momen hero.
- Wajah karakter harus terlihat jelas.
- Benda penting tidak boleh tertutup karakter.
- Bagian bawah frame harus aman untuk caption.
- Simpan file .blend test shot.
- Laporkan waktu render per still.
- Berhenti setelah test shot dan tunggu persetujuan look.
```

## Prompt singkat untuk ditempel ke Antigravity

```text
Pakai skill finn-x-blender-mcp modul W04 adaptasi Minecraft.
Baca dan kerjakan PROMPT_BLENDER_TEST.md sampai habis.
Berhenti setelah test shot dan laporkan 3 still plus waktu render per still.
Jangan lanjut ke full scene sebelum look disetujui.
```
