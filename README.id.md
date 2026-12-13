# libtibik

[English](README.md) &middot; [Deutsch](README.de.md) &middot; **Bahasa Indonesia** &middot; [Português (Brasil)](README.pt_BR.md) &middot; [Русский](README.ru.md) &middot; [简体中文](README.zh_CN.md)

<p align="center">
  <img src="icon.png" alt="Tibik icon" width="128">
</p>

<p align="center">
  <img src="assets/powered-by-autism.id.svg" alt="Digerakkan oleh autisme" height="28">
</p>

Tibik (libtibik) adalah mod quality-of-life untuk Sky: Children of the Light (Sky: Anak-Anak Cahaya) di Android dan Windows. Mod ini mengotomatiskan bagian-bagian yang berulang: farming lilin, mengumpulkan kupu-kupu pewarna, dan teleport antar dunia, serta menambahkan kontrol dalam game untuk posisi, energi, teriakan, dan enkripsi obrolan.

## <img src="assets/android.svg" alt="" height="18"> Mulai cepat - Android

1. Pasang Canvas, framework yang memuat mod Sky di Android:<br>
   https://github.com/skyprotocol/canvas-distribution/releases/latest
2. Unduh `libtibik.so` dari rilis terbaru:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
3. Buka Canvas.
4. Tambahkan `libtibik.so` sebagai mod. Ketuk "Tambah mod".<br>
   _Jangan buka `.so` dengan aplikasi lain (notepad, galeri, pengarsip); hanya Canvas yang bisa memuatnya._
5. Jalankan Sky dari sana.
6. Tibik muncul di palet mod Canvas begitu Sky berjalan.

## <img src="assets/windows.svg" alt="" height="18"> Windows / PC

<p align="center">
  <img src="assets/windows-unavailable.id.svg" alt="Windows sementara tidak tersedia" width="720">
</p>

Tibik untuk Windows sementara tidak tersedia. Langkah pemasangan di bawah ini hanya disimpan sebagai referensi.

<details>
<summary><b>Langkah pemasangan sebelumnya (hanya untuk referensi)</b></summary>

Kamu butuh Sky dari Steam. Sky di PC hanya ada untuk Windows.

Ada dua cara. Pilih yang pertama kalau kamu ragu.

### Cara mudah: biar aplikasinya yang kerja

Tibik Launcher memasang mod untuk kamu, dan bisa mencabutnya lagi nanti.

1. Buka rilis terbaru:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
2. Unduh file yang namanya diawali `Tibik-Launcher-Setup`.
3. Buka file yang baru kamu unduh.<br>
   Windows mungkin menampilkan jendela biru bertuliskan **Windows protected your
   PC**. Klik **More info**, lalu **Run anyway**. Windows bilang begitu karena
   aplikasinya masih baru. Bukan karena ada yang salah.
4. Aplikasinya memasang dirinya sendiri lalu terbuka. Windows tidak meminta izin
   apa pun.
5. Aplikasinya mencari folder Sky kamu sendiri. Kalau tidak ketemu, buka
   **Settings** dan pilih foldernya sendiri.
6. Kalau ada bar kuning bertuliskan *Sky can't use mods yet*, klik **Set up**.
   Baca yang muncul, lalu klik **Set up** sekali lagi.
7. Di kartu Tibik, klik **Install**. Baca yang muncul, lalu klik **Add**.
8. Jalankan Sky dari Steam, seperti biasa.
9. Tibik muncul begitu kamu masuk ke dalam game.

Untuk mencabutnya nanti, buka aplikasinya dan klik **Remove** di kartu Tibik.
Kamu tidak perlu panduan ini lagi.

### Apa yang berubah di komputer kamu

Ini menaruh file bernama `winhttp.dll` di sebelah game. Windows membuka file itu
saat Sky mulai. Begitulah mod bisa masuk.

Beberapa program antivirus tidak suka hal ini. Antivirus kamu mungkin menghapus
file itu, atau menampilkan peringatan. Itu antivirus sedang bekerja. Itu bukan
tanda ada yang salah. Kamu bisa membatalkan semuanya - lihat di bawah.

Ini sama saja di kedua cara. Aplikasinya cuma menyalinkan file untuk kamu.

<details>
<summary><b>Atau lakukan sendiri</b></summary>

Pakai cara ini kalau kamu tidak mau menjalankan aplikasi lain.

1. Unduh `Tibik-Windows.zip` dari rilis terbaru:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
2. Tutup Sky kalau sedang terbuka.
3. Cari folder Sky kamu. Di Steam, klik kanan **Sky: Children of the Light**.
   Pilih **Manage**, lalu **Browse local files**. Sebuah folder terbuka.
   `Sky.exe` ada di dalamnya.
4. Buka zip yang tadi kamu unduh.
5. Salin semua isi zip ke folder itu. Biarkan folder-folder kecil di dalamnya
   apa adanya. Setelah selesai, folder Sky kamu berisi ini:

   ```
   Sky.exe
   winhttp.dll
   html-config.json
   htmodloader\mods\tibik\tibik.dll
   ```

6. Jalankan Sky dari Steam, seperti biasa.
7. Tibik muncul begitu kamu masuk ke dalam game.

</details>

</details>

### Mematikannya lagi

Kalau kamu pakai aplikasinya, buka lalu klik **Remove**. Sisanya diurus dia.

Kalau sendiri, tutup Sky, lalu hapus satu file ini:

```
htmodloader\mods\tibik\tibik.dll
```

Setelah itu Sky jalan tanpa Tibik.

Biarkan sisa isi folder itu tetap di tempatnya. Di sana ada pengaturan, waypoint,
daftar Heart targets, dan lembar musik kamu. Di sana juga ada `identity.json`,
yaitu login Tibik kamu di PC ini. Kalau file itu terhapus, sementara kamu belum
punya frasa pemulihan dan tidak ada perangkat lain yang masih login, akunnya
tidak bisa dikembalikan. Frasa pemulihan dibuat di dalam mod, lewat "About" →
"Account" → "Recovery phrase". Untuk mulai dari awal, pakai "Reset settings" di
tab "About" mod, jangan menghapus file.

Jangan hapus folder `htmodloader` juga. Folder di atas ada di dalamnya.

`winhttp.dll` dan `html-config.json` adalah pemuat mod (mod loader). Ia hanya
menjalankan Tibik, jadi dua file itu boleh ikut dihapus kalau kamu mau pemuatnya
hilang juga.

## Bahasa

**Kami berbicara bahasa Anda!**

<!-- coverage:start -->
| Bahasa | Cakupan | Penerjemah |
| --- | --- | --- |
| 🇺🇸 English | 100% (1665/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇮🇩 Bahasa Indonesia | 99% (1664/1665) | - |
| 🇧🇷 Português (Brasil) | 99% (1658/1665) | Zixzto |
| 🇻🇳 Tiếng Việt | 99% (1664/1665) | [vulogah](https://github.com/vulogah), HugeFrog24 |
| 🇨🇳 简体中文 | 98% (1632/1665) | ciyun415, zzj123 |
| 🇩🇪 Deutsch | 95% (1575/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇷🇺 Русский | 95% (1575/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇬🇪 ქართული | 92% (1534/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
<!-- coverage:end -->

**Cara mengganti bahasa:**<br>
Buka tab "About" → gulir ke "Language" → "Manage translation packs".

**Cara menyumbang terjemahan:**<br>
Ambil templat string → terjemahkan → uji secara lokal (impor dari perangkat) → buka PR (pull request). Setelah digabungkan (merge), terjemahan akan tersedia bagi semua orang lewat pengelola bahasa dalam game.

Baru pertama kali membuat pull request? Lihat [panduan](https://docs.github.com/en/pull-requests) GitHub.

## Rencana

| Status | Fitur | Fungsi |
| --- | --- | --- |
| ⏳ | Aksi pertemanan dengan orang asing | Tawarkan pelukan, tos, dan aksi pertemanan lainnya kepada pemain yang belum menjadi teman Anda. Dengan teman yang sudah ada, semua ini sudah berfungsi |

## Bug dan saran

Menemukan bug atau punya saran? [Buka issue](https://github.com/HugeFrog24/libtibik/issues). Untuk bug, jelaskan apa yang terjadi dan apa yang Anda harapkan, lalu sertakan:

- Model perangkat
- Versi Sky
- Tangkapan layar (jika ada)

**Tangkapan layar dapat membantu menemukan log Anda.** Buka **Log → Share** di Tibik dan kirim tangkapan layar yang menampilkan seluruh **halo diagnostik**, yaitu bingkai persegi dari titik-titik berwarna. Jika halo sudah terlihat di sekitar ikon menu, Anda dapat menyertakannya dalam tangkapan layar masalah tersebut.

<p align="center">
  <img src="assets/diagnostics/halo-example.png" alt="Contoh halo diagnostik: empat cincin persegi dari titik-titik berwarna di sekitar ikon Tibik" width="240">
</p>

*Hanya ilustrasi dengan ID perangkat dan sesi buatan. Kirim tangkapan layar dari Tibik Anda sendiri.*

Halo mengidentifikasi instalasi Tibik dan sesi saat ini agar pengembang dapat mencari log yang sudah diunggah. Halo tidak berisi kata sandi. Jika halo tidak tersedia atau Anda diminta mengirim berkas log, gunakan **Log → Share → Save to device / Send file**, atau **Log → Copy log**.
