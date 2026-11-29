# Sindrom Koroner Akut · Scroll

Halaman edukasi Sindrom Koroner Akut (SKA) berbasis GSAP ScrollTrigger. Penjelasan dan panel video komik bergerak mengikuti scroll, dibagi dalam empat bagian: Definisi, Epidemiologi, Etiologi, dan Faktor Risiko.

## Menjalankan secara lokal

```bash
python3 -m http.server 8766
```

Lalu buka http://localhost:8766/ di browser. Halaman ini butuh koneksi internet untuk GSAP dan font.

## Isi

- `index.html`: halaman scroll (GSAP 3.14 + ScrollTrigger dari CDN)
- `media/`: klip video per bagian (setiap frame keyframe, supaya scrub mulus) dan gambar pasien
