# Heartline

Visual novel ngobrol bebas dengan karakter AI. Pilih satu dari enam karakter, lalu bicara langsung dengannya. Ekspresi karakter berubah sesuai emosi dari jawaban AI. Semuanya jalan di browser, satu file HTML, tanpa server.

## Fitur

- **Enam karakter** dengan kepribadian, latar, dan 10 ekspresi masing-masing (normal, senang, ketawa, malu, marah, sedih, kaget, mikir, maaf, jahil).
- **Ngobrol bebas dengan AI.** Tidak ada pilihan dialog tetap, kamu bebas mengetik apa saja.
- **Bisa pakai banyak penyedia AI:** Groq (gratis), OpenRouter, Gemini, OpenAI, Anthropic, DeepSeek, Mistral, Pollinations, atau mode Demo tanpa AI.
- **Keyboard game** sendiri untuk HP, jadi keyboard bawaan tidak menutupi layar.
- **Riwayat obrolan (LOG)** dan tombol ulang obrolan.
- **Ganti gambar ekspresi sendiri** lewat menu pengaturan (upload atau tempel link).
- **Tombol Bantu (🛠):** karakter membantu mengedit file HTML. Upload file, tulis mau diubah apa, lihat preview, lalu terima atau tolak hasilnya.
- **Data game offline:** gambar yang masih berupa link online bisa diunduh sekali dan disimpan di browser, jadi buka berikutnya lebih cepat.
- **Layar judul dan main menu.**

## Cara main

1. Buka game (lihat bagian "Cara menjalankan").
2. Tap layar judul, lalu **New Game** dan pilih karakter.
3. Buka **Settings** (atau tombol ⚙ di dalam obrolan), pilih penyedia AI, dan isi API key milikmu sendiri.
4. Mulai ngobrol.

### Mendapatkan API key Groq (gratis)

1. Daftar di [console.groq.com](https://console.groq.com).
2. Buat API key di menu **API Keys**.
3. Tempel key itu di pengaturan game, pilih penyedia **Groq**, lalu **Simpan**.

Tanpa key, kamu masih bisa mencoba lewat mode **Demo**, tapi jawabannya hanya contoh acak dan bukan dari AI.

## Cara menjalankan

- **Lewat GitHub Pages (disarankan):** kalau repo ini sudah dipasang di GitHub Pages, buka alamat situsnya di browser. Pastikan file utamanya bernama `index.html`.
- **Lokal:** unduh filenya dan buka langsung di browser (Chrome atau Edge disarankan). Beberapa fitur penyimpanan browser mungkin terbatas kalau dibuka sebagai file lokal.

## Privasi dan keamanan

- **API key hanya disimpan di browser kamu** (penyimpanan lokal) dan dikirim langsung ke penyedia AI yang kamu pilih. Key tidak ada di dalam kode dan tidak dikirim ke tempat lain.
- Setiap pemain memakai key miliknya sendiri, jadi tidak ada kuota milik pembuat yang terpakai.
- Isi obrolan dikirim ke penyedia AI yang kamu pilih, jadi ikuti kebijakan privasi mereka.
- **Jangan unggah file Backup Key ke repo atau tempat umum**, karena isinya API key kamu.

## Struktur

```
index.html      # seluruh game (HTML, CSS, JavaScript)
README.md       # file ini
LICENSE         # lisensi kode
latar/          # (opsional) gambar latar lokal, mis. latar/kirana.jpg
karakter/       # (opsional) gambar ekspresi lokal, mis. karakter/kirana/senang.png
```

Folder `latar/` dan `karakter/` bersifat opsional. Game mencari gambar di sana lebih dulu sebelum memakai link online.

## Kustomisasi cepat

Di bagian paling bawah file HTML ada pengaturan sederhana:

- `GAME_TITLE`: nama game.
- `SHOW_TITLE_TEXT`: tampilkan atau sembunyikan teks judul (matikan kalau gambarmu sudah ada tulisannya).
- `TITLE_IMG` dan `MENU_IMG`: link gambar layar judul dan menu.
- `MENU_HAS_BUTTONS`: `true` kalau gambar menu sudah punya tombol sendiri.

Tambahkan `#hotspot` di akhir alamat untuk melihat area tap tombol menu (kotak merah putus-putus), berguna saat mengganti gambar menu.

## Lisensi

Kode game dirilis dengan lisensi **MIT** (lihat file `LICENSE`). Kamu bebas memakai, mengubah, dan membagikannya.

**Gambar** (karakter, latar, layar judul, menu) **tidak termasuk dalam lisensi MIT.** Hak ciptanya tetap pada pembuatnya. Jangan pakai ulang gambar tanpa izin.

## Kontribusi

Saran dan perbaikan dipersilakan lewat Issues atau Pull Request. Perubahan hanya masuk setelah disetujui pemilik repo.
