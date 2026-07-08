# INSIST — Landing Page

Landing page performance apparel INSIST ("For Men Who Don't Stop at 5 PM") — tema **Sprint Circuit**, dibangun mengikuti [Design System INSIST v1.0](./insist-design-system.html).

Halaman ini adalah **single-file HTML** (HTML + CSS + JS dalam satu file, tanpa proses build), jadi bisa langsung di-deploy ke GitHub Pages tanpa konfigurasi tambahan.

## Struktur

```
.
├── index.html   ← landing page utama (ini yang di-deploy)
└── README.md
```

## Menjalankan di lokal

Cukup buka `index.html` langsung di browser, atau jalankan server statis sederhana:

```bash
# Python
python3 -m http.server 8000

# atau Node
npx serve .
```

Lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages

1. Buat repo baru di GitHub, lalu push project ini:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: INSIST landing page"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```

2. Buka repo di GitHub → **Settings → Pages**.
3. Di bagian **Build and deployment**, pilih:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / folder `/ (root)`
4. Klik **Save**. Tunggu 1–2 menit, GitHub akan memberi tahu URL live-nya, biasanya:

   ```
   https://USERNAME.github.io/NAMA-REPO/
   ```

Karena `index.html` ada di root, GitHub Pages otomatis mengenalinya sebagai halaman utama — tidak perlu pengaturan tambahan.

### Pakai domain sendiri (opsional)

Kalau punya domain sendiri, tambahkan file `CNAME` berisi domain tersebut (mis. `insist.id`) di root repo, lalu arahkan DNS domain ke GitHub Pages sesuai [dokumentasi resmi GitHub](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Catatan Teknis

- Font (**Anton**, **Rajdhani**, **Inter**) dimuat dari Google Fonts CDN — butuh koneksi internet saat halaman dibuka, tidak perlu file font lokal.
- Tidak ada dependency, tidak ada langkah build/compile — murni HTML/CSS/JS statis, aman untuk GitHub Pages, Netlify, atau Vercel static hosting mana pun.
- Form waitlist di bagian bawah saat ini hanya simulasi front-end (`onsubmit` mengganti teks tombol). Untuk menyimpan data email sungguhan, hubungkan ke layanan seperti Formspree, Google Forms, atau backend sendiri.

## Warna & Tipografi

Ringkasan token utama (detail lengkap ada di Design System):

| Token | Nilai |
|---|---|
| Putih | `#FFFFFF` |
| Krem | `#F7F1E3` |
| Oranye | `#FF7A1A` |
| Gold | `#FFB648` |
| Ink | `#241B10` |
| Muted | `#8A7A62` |

Font: **Anton** (display), **Rajdhani** (label & angka), **Inter** (body teks).

---

INSIST — *For Men Who Don't Stop at 5 PM.*
