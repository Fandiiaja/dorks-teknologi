# DORKS — Teknologi

Website resmi **DORKS Teknologi** — perusahaan teknologi yang merancang perangkat lunak, kecerdasan buatan, dan aplikasi dengan satu prinsip: *setiap detail dikerjakan dengan sengaja, tidak ada yang berlebihan.*

🌐 **Live:** https://fandiiaja.github.io/dorks-teknologi/

## Fitur

- **DORKS Assistant** — chatbot AI bilingual di pojok kanan bawah: tanya tentang perusahaan, produk AI, aplikasi, atau kontak
- **Bilingual ID/EN** — toggle bahasa di kanan atas, pilihan tersimpan di browser; asisten ikut berbahasa
- **Section AI** — ruang peluncuran produk kecerdasan buatan DORKS
- **Halaman Aplikasi** — slot unduhan App Store & Google Play
- **Kontak** — email, telepon, dan alamat
- **Responsive** — tampil penuh dari desktop hingga mobile, menu burger di layar kecil
- **Aksesibel** — focus states, `prefers-reduced-motion`, HTML semantik

## Teknologi

Satu file HTML mandiri (`index.html`) — tanpa framework, tanpa build step. CSS dan JavaScript tertanam. Tipografi [Fraunces](https://fonts.google.com/specimens/Fraunces) & [Instrument Sans](https://fonts.google.com/specimens/Instrument+Sans) via Google Fonts.

## Deploy

Situs ini di-deploy otomatis via **GitHub Pages** dari branch `main` (root). Setiap push ke `main` akan langsung memperbarui situs dalam ±1 menit.

## Pengembangan

Cukup buka `index.html` di browser — tidak ada dependensi. Setelah mengedit, commit dan push:

```bash
git add .
git commit -m "perbarui konten"
git push
```

## Upgrade ke LLM sungguhan

DORKS Assistant saat ini memakai otak pengetahuan lokal (pattern matching, tanpa server). Untuk jawaban LLM asli (Gemini/Groq/OpenRouter), cukup isi `AI_CONFIG.endpoint` di `index.html` dengan URL proxy Anda (mis. Cloudflare Worker) yang menerima `POST {message, lang}` dan mengembalikan `{reply}`. **Jangan pernah taruh API key di repo ini** — repo ini publik; key harus aman di sisi proxy.

---

© 2025 DORKS Teknologi
