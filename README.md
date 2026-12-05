# ☕ BrewFlow — Temukan Ritme Seduhanmu

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120" width="110" height="110">
    <rect x="6" y="6" width="108" height="108" rx="26" fill="#FBF2E3" stroke="#3A1B0E" stroke-width="3" />
    <path d="M64 16 C56 32, 58 46, 56 58" fill="none" stroke="#0F766E" stroke-width="6" stroke-linecap="round" />
    <path d="M28 42 L92 42 L73 78 L47 78 Z" fill="#3A1B0E" />
    <line x1="46" y1="48" x2="42" y2="70" stroke="#FBF2E3" stroke-width="3.2" stroke-linecap="round" />
    <line x1="60" y1="48" x2="60" y2="70" stroke="#FBF2E3" stroke-width="3.2" stroke-linecap="round" />
    <line x1="74" y1="48" x2="78" y2="70" stroke="#FBF2E3" stroke-width="3.2" stroke-linecap="round" />
    <path d="M90 46 C104 46, 104 66, 84 66" fill="none" stroke="#3A1B0E" stroke-width="5.5" stroke-linecap="round" />
    <ellipse cx="60" cy="80" rx="20" ry="5" fill="#3A1B0E" />
    <path d="M60 87 C56 93, 56 97, 60 99 C64 97, 64 93, 60 87 Z" fill="#0F766E" />
    <text x="60" y="110" text-anchor="middle" font-family="Inter, Arial, sans-serif" font-size="14" font-weight="800" fill="#3A1B0E">BrewFlow</text>
  </svg>
```

## ✨ Fitur Utama

* **🔄 Dua Pilihan Dripper:**

  * **V60 Switch (Hybrid Immersion):** Dilengkapi indikator posisi sakelar secara *real-time* (**TERBUKA**, **TUTUP / RENDAM**, dan peringatan **TEKAN BUKA SAKELAR!** pada fase akhir).

  * **V60 Konvensional:** Panduan *pour-over* klasik dari tuangan pertama hingga fase *drawdown* akhir.

* **❄️ Mode Sajian Panas (Hot) & Dingin (Iced):**

  * Mode **Dingin / Es** secara otomatis membagi total cairan menjadi **40% es batu** di dalam *server* dan **60% air panas** untuk ekstraksi, serta menyesuaikan rekomendasi ukuran gilingan dan suhu air.

* **⚖️ Kalkulator Dua Arah (Berat Kopi ↔ Target Hasil Akhir):**

  * Hitung resep berdasarkan **gramasi kopi** (`15g` – `40g` preset atau input kustom) maupun **target volume wadah/tumbler** (`225ml` – `750ml`, seperti untuk tumbler 600 ml).

* **🎛️ Kustomisasi Profil Rasa & Kekuatan (Prinsip 4:6):**

  * **40% Air Awal (Profil Rasa):** *Lebih Asam (Bright)*, *Seimbang (Standar Kasuya)*, atau *Lebih Manis (Sweet)*.

  * **60% Air Sisa (Kekuatan / Body):** *Ringan* (1 tuangan), *Sedang* (2 tuangan), atau *Kuat* (3 tuangan).

* **⏱️ Brew Timer & Peringatan Suara (*Audio Cue*):**

  * Menampilkan **Tuangan Fase Ini**, **Target Timbangan**, dan **Timbangan Berikutnya** secara berdampingan.

  * Dilengkapi **hitung mundur 3 detik** (*countdown beep*) menjelang tuangan berikutnya, nada khusus saat menutup/membuka sakelar V60 Switch, serta *auto-stop* setelah 6 menit.

* **📋 Salin Resep Sekali Klik:**

  * Menyalin ringkasan takaran dan jadwal tuangan ke *clipboard* untuk dibagikan atau disimpan sebagai catatan seduh.

## 🚀 Cara Menjalankan

Aplikasi **BrewFlow** dibangun sebagai *single-file web application* tanpa memerlukan proses *build* atau instalasi dependensi tambahan:

1. *Clone* repositori ini atau unduh file `tetsu_kasuya_switch.html` (`index.html`).

2. Buka langsung file tersebut menggunakan peramban (*browser*) modern di HP maupun desktop (Chrome, Safari, Firefox, Edge).

3. Klik tombol **Tes Suara** di bilah atas untuk memastikan notifikasi audio aktif sebelum mulai menyeduh.

## 🛠️ Teknologi yang Digunakan

* **HTML5 & Vanilla JavaScript** — Logika kalkulasi metode 4:6 dan manajemen *state* timer.

* **Tailwind CSS (CDN)** — Antarmuka responsif dan nyaman dibaca saat menyeduh.

* **Web Audio API** — Generator efek suara peringatan tuangan dan hitung mundur tanpa file audio eksternal.

* **SVG & Lucide Icons** — Identitas visual **BrewFlow** serta ikon antarmuka minimalis.

## 📄 Lisensi

**BrewFlow — Temukan Ritme Seduhanmu.** Bebas digunakan dan dimodifikasi untuk kebutuhan seduh kopi harian maupun pengembangan pribadi.
