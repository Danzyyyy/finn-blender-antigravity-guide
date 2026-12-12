# Template Prompt Full Scene

Pakai template ini hanya setelah test shot disetujui. Salin ke file `PROMPT_BLENDER_FULL.md` di folder project kamu, lalu ganti bagian dalam kurung siku.

```text
Pakai skill finn-x-blender-mcp modul [W04 untuk Minecraft / W05 untuk Ricks Clips].
Look test shot sudah disetujui. Lanjut ke full scene.

Project:
- Judul: [judul video]
- Format: vertikal 1080x1920, 30 fps
- Durasi final mengikuti voice: [durasi] detik. Jangan dipadatkan ke 60 detik.
- Jumlah shot: [misalnya 20] shot
- Setting bawaan 3840x2160 dari skill tidak dipakai untuk video ini.

Voice dan timing:
- File voice: [path voice]
- Timing: [path words.json / turn-timing.json / daftar timing]

Catatan perbaikan dari test shot:
- [catatan 1]
- [catatan 2]

Daftar shot:
1. [siapa, melakukan apa, ekspresi apa]
2. [siapa, melakukan apa, ekspresi apa]
3. [lanjutkan sampai shot terakhir]

Aturan:
- Ikuti timing voice untuk tiap shot.
- Buat camera marker untuk tiap shot.
- Wajah karakter harus terlihat di shot dialog penting.
- Benda penting tidak boleh tertutup karakter di shot kunci.
- Bagian bawah frame harus aman untuk caption.
- Simpan file .blend full.
- Render contact sheet berisi satu still dari tiap shot.
- Berhenti di contact sheet. Jangan render video penuh dulu.
- Laporkan frame range, resolusi, fps, samples, dan estimasi waktu render.
```

## Prompt singkat untuk ditempel ke Antigravity

```text
Look test shot disetujui. Lanjut full scene sesuai PROMPT_BLENDER_FULL.md.
Berhenti di contact sheet semua shot dan laporkan file .blend-nya.
Jangan render video penuh sebelum contact sheet disetujui.
```
