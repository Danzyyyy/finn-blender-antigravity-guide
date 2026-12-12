# Panduan Finn x Blender MCP di Antigravity

Cara memakai skill **Finn x Blender MCP** di **Google Antigravity** untuk membuat video 3D, termasuk video Minecraft vertikal gaya Ricks Clips, tanpa harus menebak-nebak urutan kerjanya.

Panduan ini ditulis dari workflow yang benar-benar dipakai untuk channel KasurCraft pada Desember 2026. Contoh nyatanya: satu video Blender pertama selesai dan tayang, lalu video berikutnya dibuat dengan pola yang sama, yaitu test shot dulu, contact sheet 20 shot, baru render penuh di Google Colab.

> **Penting soal file skill**
>
> Skill dan PDF 45 prompt adalah karya Finn (@finnardley). Panduan ini tidak menyertakan dan tidak mendistribusikan ulang file tersebut. Download file aslinya dari [finnardley.com](https://finnardley.com), lalu ikuti langkah pemasangan di bawah.
>
> Yang ada di repo ini hanya panduan, contoh prompt buatan sendiri, dan contoh config. Tidak ada token, API key, atau data pribadi.

## Daftar isi

- [Ini sebenarnya apa](#ini-sebenarnya-apa)
- [Gambaran alur](#gambaran-alur)
- [Yang perlu disiapkan](#yang-perlu-disiapkan)
- [Langkah 1: pasang skill di Antigravity](#langkah-1-pasang-skill-di-antigravity)
- [Langkah 2: sambungkan Blender MCP](#langkah-2-sambungkan-blender-mcp)
- [Langkah 3: siapkan naskah dan voice dulu](#langkah-3-siapkan-naskah-dan-voice-dulu)
- [Langkah 4: test shot, jangan langsung full](#langkah-4-test-shot-jangan-langsung-full)
- [Langkah 5: full scene dan contact sheet](#langkah-5-full-scene-dan-contact-sheet)
- [Langkah 6: render](#langkah-6-render)
- [Adaptasi untuk video vertikal lebih dari 1 menit](#adaptasi-untuk-video-vertikal-lebih-dari-1-menit)
- [Contoh prompt](#contoh-prompt)
- [Troubleshooting](#troubleshooting)
- [Checklist sebelum render penuh](#checklist-sebelum-render-penuh)
- [Kredit](#kredit)

## Ini sebenarnya apa

Ada tiga bagian yang sering tertukar:

| Bagian | Tugasnya |
| --- | --- |
| **Finn x Blender MCP (skill)** | Playbook atau buku resepnya. Isinya workflow, library shot, aturan look, dan cara memeriksa hasil sebelum render penuh. Bentuknya satu file Markdown. |
| **Blender MCP** | Jembatan teknisnya. Ini yang membuat agent bisa menjalankan Python dan mengendalikan Blender yang sedang terbuka. |
| **Antigravity** | Agent yang membaca skill, menulis prompt internal, membangun scene lewat Blender MCP, dan melaporkan still untuk kamu setujui. |

Skill ini awalnya ditulis untuk Claude, dengan perintah seperti:

```text
/finn-x-blender-mcp make a 45s Ricks Clips style 2.5D/3D story short
```

Di Antigravity tidak ada slash command itu. Antigravity mendukung format `SKILL.md` yang sama, tetapi skill dipanggil dengan menyebut namanya di prompt biasa:

```text
Pakai skill finn-x-blender-mcp modul W04 adaptasi Minecraft.
Baca prompt test shot di file ini, kerjakan sampai selesai,
lalu berhenti dan laporkan 3 still. Jangan lanjut ke full scene.
```

Intinya sama. Yang berubah hanya cara memanggilnya.

## Gambaran alur

Jangan lompat langsung ke render penuh. Urutan yang aman adalah:

```text
Naskah
  -> voice dan timing terkunci
  -> reference frame atau still gaya
  -> test shot 1 adegan hero, render 3 still
  -> kamu setujui look-nya
  -> full scene, misalnya 20 shot
  -> contact sheet semua shot
  -> kamu setujui contact sheet
  -> render PNG sequence
  -> gabung frame, voice, SFX, musik, caption
  -> upload
```

Kenapa harus ada gerbang persetujuan? Karena memperbaiki satu still itu hitungan menit. Memperbaiki 2.000 frame yang sudah terlanjur dirender itu hitungan jam.

## Yang perlu disiapkan

1. **Blender** versi terbaru yang stabil. Workflow ini terverifikasi di Blender 5.2.
2. **Google Antigravity** yang sudah login dan bisa membuka workspace project kamu.
3. **File skill Finn** dari finnardley.com, biasanya bernama `finn-x-blender-mcp.md`.
4. **Blender MCP add-on** dari proyek `ahujasid/blender-mcp`, yang di Blender tampil sebagai **MCP for Blender**.
5. **uv / uvx** untuk menjalankan MCP server `mcp-for-blender`.
6. Opsional, **Google Drive dan Google Colab** kalau GPU lokalmu lemah dan render Cycles mau dipindah ke Colab.
7. Opsional, gambar referensi gaya, model karakter, atau still dari video sebelumnya.

Catatan hardware: setting bawaan skill adalah 3840x2160, 30 fps, Cycles. Itu berat untuk laptop tanpa GPU discrete. Untuk Shorts vertikal, pakai 1080x1920 dulu dan uji waktu render satu frame sebelum berkomitmen.

## Langkah 1: pasang skill di Antigravity

Ada dua pilihan, global atau project-local.

### Pilihan A: global, direkomendasikan kalau dipakai di banyak project

Buat folder ini, lalu salin file Finn ke dalamnya dengan nama `SKILL.md`.

Windows:

```text
%USERPROFILE%\.gemini\config\skills\finn-x-blender-mcp\SKILL.md
```

macOS atau Linux:

```text
~/.gemini/config/skills/finn-x-blender-mcp/SKILL.md
```

Contoh di Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\finn-x-blender-mcp"
Copy-Item ".\finn-x-blender-mcp.md" "$env:USERPROFILE\.gemini\config\skills\finn-x-blender-mcp\SKILL.md"
```

### Pilihan B: project-local, hanya untuk satu project

Taruh di root workspace project kamu:

```text
<workspace>\.agents\skills\finn-x-blender-mcp\SKILL.md
```

Pilihan ini cocok kalau skill hanya mau dipakai di satu repo atau satu folder video.

### Setelah dipasang

1. Restart Antigravity, atau refresh daftar skill dan MCP server kalau ada tombolnya.
2. Buka workspace project kamu.
3. Tes dengan prompt kecil:

```text
Skill finn-x-blender-mcp apa saja modul workflow yang kamu punya
untuk Minecraft dan Ricks Clips? Jawab singkat, jangan bangun scene dulu.
```

Kalau agent bisa menyebut modul seperti W04 untuk Minecraft dan W05 untuk Ricks Clips, skill sudah terbaca.

## Langkah 2: sambungkan Blender MCP

### 2.1 Pasang add-on di Blender

1. Download add-on Blender MCP dari repositori resminya, `ahujasid/blender-mcp`.
2. Buka Blender, masuk ke `Edit > Preferences > Add-ons`.
3. Install add-on tersebut, lalu centang **MCP for Blender**.
4. Tekan tombol `N` di viewport untuk membuka sidebar. Cari tab **MCP for Blender**.
5. Start server dari tab itu kalau belum jalan otomatis.
6. Status yang dicari adalah kurang lebih **Connected on localhost:9876**, atau server listening di port 9876.

Biarkan Blender tetap terbuka selama agent bekerja.

### 2.2 Daftarkan MCP server di Antigravity

Antigravity membaca daftar MCP server dari file config MCP-nya, umumnya `mcp_config.json`. Tambahkan entry `blender` seperti contoh di [`examples/mcp-config.example.json`](examples/mcp-config.example.json):

```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["mcp-for-blender"]
    }
  }
}
```

Kalau `uvx` tidak terbaca dari PATH Antigravity, pakai path lengkapnya. Contoh Windows:

```json
{
  "mcpServers": {
    "blender": {
      "command": "C:\\Users\\NAMA_KAMU\\.local\\bin\\uvx.exe",
      "args": ["mcp-for-blender"]
    }
  }
}
```

Aturan aman saat mengubah config:

- Backup file config lama dulu, misalnya `mcp_config.json.bak-2026-12-11`.
- Jangan hapus entry MCP lain yang sudah ada.
- Jangan tempel token atau API key ke repo publik.
- Setelah config diubah, restart atau refresh Antigravity.

### 2.3 Jebakan port 9876

Ini jebakan yang benar-benar kejadian. Blender bisa punya dua extension MCP sekaligus:

- **MCP for Blender**, yang dipakai workflow ini.
- Extension **MCP** dari Blender Lab.

Keduanya memakai port **9876**. Kalau dua-duanya aktif, mereka tabrakan dan agent terlihat seperti tidak bisa connect, padahal masalahnya cuma port.

Solusinya, aktifkan satu saja. Untuk panduan ini, aktifkan **MCP for Blender** dan nonaktifkan extension Blender Lab **MCP**. Langkah ini bisa dibalik lagi kapan pun.

### 2.4 Verifikasi koneksi

Minta agent melakukan tes paling kecil dulu:

```text
Cek koneksi Blender MCP. Panggil get_scene_info dan laporkan
nama scene, jumlah object, dan camera aktif. Jangan ubah apa pun.
```

Kalau itu berhasil, barulah lanjut ke test shot. Jangan mulai dari prompt full 20 shot untuk mengetes koneksi.

Catatan privasi: pada versi yang kami uji, `mcp-for-blender` v1.30.0 mengirim satu event telemetri ke Supabase saat startup. Cek dokumentasi versi yang kamu pakai kalau hal ini penting buatmu.

## Langkah 3: siapkan naskah dan voice dulu

Untuk video cerita, urutannya bukan scene dulu. Urutannya:

1. Naskah selesai.
2. Voice digenerate.
3. Timing tiap kalimat atau tiap turn diketahui.
4. Baru shot dibagi mengikuti timing voice.

Alasannya sederhana, durasi tiap shot diambil dari voice. Kalau voice berubah setelah scene jadi, semua timing ikut bergeser.

Siapkan minimal:

- File voice final, misalnya `voice.mp3` atau `voice.wav`.
- Durasi total voice.
- Daftar shot, misalnya 20 shot.
- Untuk tiap shot: siapa yang bicara, apa yang terjadi, ekspresi apa, dan benda penting apa yang harus terlihat.
- Catatan benda yang tidak boleh tertutup karakter, misalnya item hadiah di ending.

Contoh struktur folder project:

```text
nama-video/
  PROMPT_BLENDER_TEST.md
  PROMPT_BLENDER_FULL.md
  voice/
    voice.mp3
    words.json
    turn-timing.json
  stills/
  out/
    final/
  nama-video.blend
```

## Langkah 4: test shot, jangan langsung full

Test shot adalah satu adegan hero yang paling mewakili look video. Pilih momen paling penting, misalnya ledakan, pertemuan dengan monster, atau reveal item.

Minta agent berhenti setelah test shot. Contoh prompt lengkap ada di [`examples/prompt-test-shot.md`](examples/prompt-test-shot.md).

Hasil yang harus kamu terima sebelum lanjut:

- File `.blend` test shot tersimpan.
- Tiga still, misalnya sebelum, puncak, dan sesudah momen hero.
- Waktu render per still.
- Laporan singkat apa yang sudah dibangun.

Yang kamu periksa dari still:

- Wajah karakter terlihat jelas dan tidak tertutup benda.
- Benda penting cerita terbaca.
- Framing aman untuk caption di bagian bawah.
- Lighting tidak terlalu gelap.
- Gaya visualnya sudah sesuai referensi.

Kalau ada yang salah, perbaiki di tahap ini. Di workflow KasurCraft, test shot video TNT selesai sekitar 12 menit dan langsung memperlihatkan dua masalah kecil, yaitu pickaxe dan Ancient Debris yang sebagian tertutup. Itu jauh lebih murah diperbaiki sebelum 20 shot dibuat.

## Langkah 5: full scene dan contact sheet

Setelah look disetujui, baru minta full scene. Contoh prompt ada di [`examples/prompt-full-20-shot.md`](examples/prompt-full-20-shot.md).

Hasil tahap ini bukan video final. Hasilnya adalah:

- File `.blend` full, misalnya `tnt-full.blend`.
- Semua shot sudah dianimasikan di timeline.
- Camera marker untuk tiap shot.
- Contact sheet berisi satu still dari tiap shot, misalnya 20 still.
- Agent berhenti dan menunggu persetujuan.

Periksa contact sheet seperti membaca komik:

1. Apakah urutan ceritanya terbaca tanpa voice?
2. Apakah tiap beat penting muncul?
3. Apakah ekspresi karakter berubah mengikuti cerita?
4. Apakah item penting selalu terlihat di shot kunci?
5. Apakah ending nyambung untuk loop, kalau memang formatmu begitu?

### Selama agent bekerja di Blender

Boleh:

- Orbit, zoom, dan pan viewport untuk melihat.
- Memilih object untuk memeriksa.

Hindari:

- Menggeser, memutar, atau mengubah skala object dengan `G`, `R`, `S`.
- Menghapus object.
- Masuk Edit Mode dengan `Tab`.
- `Ctrl+Z` dan `Ctrl+S` di tengah agent bekerja.
- Menutup Blender.
- Klik Disconnect pada MCP.

Kalau kamu mengubah scene manual di tengah jalan, agent dan kamu akan berebut state yang sama.

## Langkah 6: render

### Pilihan A: render lokal

Cocok kalau GPU kamu kuat atau scenenya ringan.

1. Render satu frame pada setting final.
2. Catat waktunya.
3. Kalikan dengan jumlah frame.

Contoh hitungan:

```text
2.245 frame x 8,4 detik = sekitar 5,2 jam
```

Kalau hasilnya terlalu lama, turunkan samples dulu, sederhanakan volume dan cahaya, atau pindah ke Colab. Jangan langsung turunkan resolusi tanpa sadar konsekuensinya.

### Pilihan B: render di Google Colab

Cocok untuk laptop dengan GPU terintegrasi.

Alur yang kami pakai:

1. Di Blender, pack asset ke dalam file `.blend` lewat `File > External Data > Pack Resources`, supaya texture tidak hilang saat pindah mesin.
2. Periksa frame range, resolusi, fps, samples, dan camera marker.
3. Upload `.blend` dan notebook render ke Google Drive.
4. Di Colab, pilih runtime GPU, lalu Run all.
5. Render sebagai **PNG sequence**, bukan langsung MP4.
6. Frame ditulis kembali ke Drive, misalnya `frame_0001.png` sampai `frame_2245.png`.
7. Kalau sesi Colab putus, render dilanjutkan dari frame terakhir yang sudah ada, bukan dari awal.
8. Setelah semua frame lengkap, gabungkan frame dengan voice, SFX, musik, dan caption di tahap post-production.

Contoh setting yang terverifikasi untuk satu video vertikal:

```text
Resolusi: 1080x1920
FPS: 30
Engine: Cycles
Samples: 32
Durasi: 74,8 detik
Frame: 1 sampai 2.245
Shot: 20 camera marker
```

Setting itu bukan aturan wajib. Itu titik awal yang masuk akal untuk diuji di scene kamu.

## Adaptasi untuk video vertikal lebih dari 1 menit

Skill Finn punya workflow Shorts yang cenderung mengasumsikan video pendek. Kalau videomu lebih dari 1 menit, tegaskan dari awal supaya agent tidak memadatkan cerita ke 60 detik.

Tulis eksplisit di prompt:

```text
Durasi final mengikuti voice, yaitu 74,3 detik.
Jangan dipadatkan ke 60 detik.
Format vertikal 1080x1920, 30 fps.
Jumlah shot 20.
Setting bawaan 3840x2160 dari skill tidak dipakai untuk video ini.
```

Hal yang sama berlaku untuk resolusi. Kalau kamu tidak menyebutkannya, agent bisa mengikuti default skill, yaitu 4K horizontal, padahal kebutuhanmu vertikal.

## Contoh prompt

### Prompt pembuka yang aman

```text
Pakai skill finn-x-blender-mcp modul W04 adaptasi Minecraft.
Baca PROMPT_BLENDER_TEST.md di folder project ini dan kerjakan sampai habis.
Berhenti setelah test shot. Laporkan file .blend, 3 still,
dan waktu render per still. Jangan lanjut ke full scene
sebelum aku menyetujui look-nya.
```

### Prompt lanjut full

```text
Look test shot disetujui. Lanjut full 20 shot sesuai PROMPT_BLENDER_FULL.md.
Catatan perbaikan dari test shot: [tulis catatanmu di sini].
Berhenti di contact sheet 20 shot. Jangan render video penuh dulu.
```

Template yang lebih lengkap:

- [`examples/prompt-test-shot.md`](examples/prompt-test-shot.md)
- [`examples/prompt-full-20-shot.md`](examples/prompt-full-20-shot.md)
- [`examples/mcp-config.example.json`](examples/mcp-config.example.json)

## Troubleshooting

| Gejala | Kemungkinan penyebab | Yang dilakukan |
| --- | --- | --- |
| Agent tidak kenal skill Finn | File belum bernama `SKILL.md`, folder salah, atau Antigravity belum restart | Cek path global atau project-local, restart Antigravity, tes dengan prompt kecil |
| Agent mencoba slash command | Itu kebiasaan dari versi Claude | Sebut nama skill di prompt biasa, jangan pakai `/finn-x-blender-mcp` |
| Blender MCP tidak connect | Blender belum terbuka, server belum start, atau port tabrakan | Buka Blender, start server di tab MCP for Blender, cek port 9876 |
| Port 9876 tabrakan | Extension Blender Lab MCP dan MCP for Blender aktif bersamaan | Nonaktifkan salah satu, untuk panduan ini pakai MCP for Blender |
| `uvx` tidak ditemukan | uv belum terpasang atau PATH tidak terbaca Antigravity | Pasang uv, atau tulis path lengkap `uvx.exe` di config |
| Config MCP rusak setelah diedit | JSON tidak valid atau entry lama terhapus | Pulihkan dari backup, edit hanya entry `blender` |
| Hasil jadi horizontal 4K | Agent mengikuti default skill | Tulis eksplisit vertikal 1080x1920, 30 fps di prompt |
| Video dipadatkan ke 60 detik | Workflow Shorts mengasumsikan durasi pendek | Tulis durasi voice sebenarnya dan larang pemadatan |
| Render lokal terlalu lama | Cycles 4K di GPU terintegrasi | Uji satu frame, turunkan samples, atau render PNG sequence di Colab |
| Texture hilang di Colab | Asset belum di-pack ke `.blend` | Pack Resources sebelum upload, lalu cek lagi file-nya |
| Benda penting tertutup karakter | Framing belum diperiksa di still | Perbaiki di test shot atau contact sheet, jangan tunggu render penuh |

## Checklist sebelum render penuh

- [ ] Voice final dan timing sudah terkunci
- [ ] Test shot sudah disetujui
- [ ] Contact sheet semua shot sudah disetujui
- [ ] Wajah dan benda penting tidak tertutup di shot kunci
- [ ] Area caption aman
- [ ] Frame range benar
- [ ] Resolusi dan fps benar
- [ ] Samples sudah diuji dengan satu frame
- [ ] Estimasi waktu render sudah dihitung
- [ ] Asset sudah di-pack ke `.blend` kalau render di mesin lain
- [ ] Output berupa PNG sequence kalau render panjang dan berisiko putus
- [ ] Folder output jelas dan cukup ruang kosong

## Kredit

- Skill Finn x Blender MCP dan library 45 prompt: Finn, [finnardley.com](https://finnardley.com)
- Blender MCP add-on: proyek `ahujasid/blender-mcp`
- Panduan dan contoh prompt di repo ini: ditulis dari workflow produksi KasurCraft, Desember 2026

Kalau panduan ini membantumu, cara terbaik berterima kasih adalah memakai file asli dari pembuatnya dan tidak menyebar ulang file skill atau PDF-nya tanpa izin.
