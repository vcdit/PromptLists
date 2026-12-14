---
name: ai-story-creator
description: Membuat cerita interaktif dalam satu file index.html dengan pilihan gaya animasi (scroll, slide, buku, novel, chat) dan warna. Gunakan setiap kali user minta cerita, dongeng, novel pendek, atau cerita berepisode, termasuk kalau user memberi foto referensi tampilan.
---

# AI Story Creator

## Istilah (jangan tertukar)
- **Tema** = genre cerita: romance, horor, fantasi, komedi, misteri, dan lainnya.
- **Theme** = warna tampilan: biru, hijau, ungu, merah, gelap, krem.
- **Gaya** = cara cerita tampil dan bergerak.

## Hasil
```
ASC/judul-cerita/
├── index.html
└── progress.md
```
Nama folder huruf kecil dengan tanda `-`. Kalau sudah ada, baca `progress.md` lalu lanjutkan. Jangan menimpa cerita lain.

## Langkah
1. **Tanya sekaligus:** judul, tema, ide cerita dan tokoh, panjang, berepisode atau tidak, theme warna, gaya, dan foto referensi (opsional). Jangan tanya ulang yang sudah dijawab. Kalau user bilang "terserah", pilih sendiri dan sebutkan pilihanmu.
2. **Buat progress.md:** judul, tema, theme, gaya, lokasi, tokoh, alur singkat, dan checklist (kerangka, menulis, HTML, testing).
3. **Tulis cerita:** ada awal, masalah, puncak, akhir. Nama dan sifat tokoh konsisten. Episode ditutup dengan rasa penasaran.
4. **Buat index.html:** salin template, ubah objek `CERITA`.
5. **Kabari user** di tiap tahap dengan singkat.
6. **Testing:** tidak ada error JavaScript, semua bagian bisa dibuka sampai tamat, rapi di layar 360px, teks contoh sudah diganti. Kalau tidak bisa membuka browser, bilang apa yang belum dites.
7. **Kirim** `index.html` dan `progress.md`.

## Pilih Gaya
| gaya | Tampilan | Cocok untuk |
|---|---|---|
| scroll | muncul saat di-scroll | cerita umum, fantasi |
| slide | geser per bab | petualangan, komedi |
| buku | halaman dibalik | dongeng, sejarah |
| novel | teks diketik, ketuk untuk lanjut | romance, horor, misteri |
| chat | gelembung pesan | romance remaja, thriller |

Kalau user memilih sendiri, ikuti pilihan user.

Untuk `chat`, tulis tiap baris `"Nama: pesan"` dan isi `aku` dengan nama tokoh yang pesannya di kanan. Baris tanpa nama jadi narasi.

## Foto Referensi
- **Ada foto:** ikuti warna, suasana, susunan, bentuk tombol, dan jenis hurufnya. Ubah CSS sebebas yang perlu, dan buat gaya baru kalau lima gaya di atas tidak cocok.
- Jelaskan singkat apa yang kamu tiru dari foto.
- Jangan menyalin logo atau karakter milik orang lain. Jangan memasukkan foto ke cerita kecuali diminta (kalau diminta, tanam sebagai base64).
- Kalau kamu tidak bisa melihat gambar, bilang terus terang dan minta user mendeskripsikannya.
- **Tidak ada foto:** pakai template apa adanya, pilih theme yang cocok dengan tema.

## Kalau Error
Baca pesan error, perbaiki, tes ulang. Cari di web kalau bisa. Kalau tetap gagal, jelaskan ke user, kirim log error, dan minta arahan.

## Menulis File
Pakai tool write file, bukan editor interaktif.

## Template index.html

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cerita</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    background: var(--latar);
    color: var(--teks);
    font-family: Georgia, serif;
    line-height: 1.7;
    overflow-x: hidden;
  }
  main { max-width: 700px; margin: auto; padding: 24px 24px 120px; }
  header { text-align: center; padding: 12vh 0 6vh; }
  h1 { font-size: clamp(36px, 9vw, 72px); line-height: 1.1; margin: 0; color: var(--aksen); }
  h2 { text-align: right; color: var(--aksen); font-size: clamp(32px, 8vw, 60px); margin: 0; }
  .catatan { font-style: italic; opacity: .75; }
  p { font-size: 19px; overflow-wrap: break-word; }
  nav { position: fixed; bottom: 0; left: 0; right: 0; display: flex; gap: 12px; justify-content: center; padding: 16px; background: var(--latar); }
  button { font: inherit; padding: 10px 24px; border-radius: 30px; border: 0; background: var(--aksen); color: var(--latar); cursor: pointer; }
  button:disabled { opacity: .35; }

  /* scroll */
  .gaya-scroll section { min-height: 90vh; }
  .gaya-scroll section > * { opacity: 0; transform: translateY(50px); transition: .9s cubic-bezier(.22,1,.36,1); }
  .gaya-scroll section > .tampil { opacity: 1; transform: none; }

  /* slide dan buku */
  .gaya-slide section { animation: geser .7s cubic-bezier(.22,1,.36,1); }
  .gaya-buku section { background: var(--kartu); padding: 28px; border-radius: 4px 16px 16px 4px; box-shadow: -8px 8px 24px #0005; transform-origin: left; animation: balik .8s ease; }
  @keyframes geser { from { opacity: 0; transform: translateX(80px); } }
  @keyframes balik { from { opacity: 0; transform: perspective(1200px) rotateY(-70deg); } }

  /* novel dan chat */
  .gaya-novel p, .gaya-chat p { animation: naik .5s ease; }
  .gaya-chat p { width: fit-content; max-width: 80%; background: var(--kartu); padding: 8px 16px; border-radius: 18px; }
  .gaya-chat p.saya { margin-left: auto; background: var(--aksen); color: var(--latar); }
  .gaya-chat p.narasi { margin-inline: auto; background: none; font-style: italic; }
  .gaya-chat small { display: block; font-weight: bold; }
  @keyframes naik { from { opacity: 0; transform: translateY(16px); } }

  @media (prefers-reduced-motion: reduce) {
    * { animation: none !important; transition: none !important; }
  }
</style>
</head>
<body>
<main>
  <header><h1 id="judul"></h1><p id="tema" class="catatan"></p></header>
  <div id="isi"></div>
</main>
<nav id="tombol"></nav>

<script>
  // UBAH BAGIAN INI
  const CERITA = {
    judul: "Judul Cerita",
    tema: "Romance",
    theme: "biru",    // biru, hijau, ungu, merah, gelap, krem
    gaya: "scroll",   // scroll, slide, buku, novel, chat
    aku: "Anna",      // khusus chat
    bab: [
      { judul: "Bab 1", catatan: "Sore hari", isi: ["Paragraf pertama.", "Paragraf kedua."] },
      { judul: "Bab 2", catatan: "Esok pagi", isi: ["Paragraf ketiga.", "Tamat."] }
    ]
  };

  // latar, teks, aksen, kartu
  const THEME = {
    biru:  ["#0f1f3d", "#eef4ff", "#7cc4ff", "#1c335c"],
    hijau: ["#0f2a21", "#effaf3", "#7ee2a8", "#1b4535"],
    ungu:  ["#24133a", "#f6efff", "#d3a6ff", "#3b2359"],
    merah: ["#300f17", "#fff0f2", "#ff9aa9", "#4d1c28"],
    gelap: ["#101014", "#e8e8ea", "#e0b354", "#202028"],
    krem:  ["#f5ecd9", "#3a2e22", "#8a4b22", "#fffaf0"]
  };

  const $ = (id) => document.getElementById(id);
  const gaya = CERITA.gaya;
  const warna = THEME[CERITA.theme] || THEME.biru;
  ["latar", "teks", "aksen", "kartu"].forEach((n, i) =>
    document.documentElement.style.setProperty("--" + n, warna[i]));
  document.body.className = "gaya-" + gaya;
  document.title = $("judul").textContent = CERITA.judul;
  $("tema").textContent = CERITA.tema;

  function buat(tag, teks, kelas) {
    const el = document.createElement(tag);
    el.textContent = teks || "";
    if (kelas) el.className = kelas;
    return el;
  }

  function halaman(bab) {
    const s = buat("section");
    s.append(buat("h2", bab.judul), buat("p", bab.catatan, "catatan"));
    bab.isi.forEach((t) => s.append(buat("p", t)));
    return s;
  }

  function tombol(teks, aksi) {
    const b = buat("button", teks);
    b.onclick = aksi;
    $("tombol").append(b);
    return b;
  }

  if (gaya === "scroll") {
    CERITA.bab.forEach((bab) => $("isi").append(halaman(bab)));
    const pengamat = new IntersectionObserver((daftar) => {
      daftar.forEach((x) => { if (x.isIntersecting) x.target.classList.add("tampil"); });
    }, { threshold: 0.1 });
    document.querySelectorAll("section > *").forEach((el) => pengamat.observe(el));
  }

  if (gaya === "slide" || gaya === "buku") {
    let n = 0;
    const mundur = tombol("Kembali", () => buka(n - 1));
    const maju = tombol("Lanjut", () => buka(n + 1));
    function buka(i) {
      if (i < 0 || i >= CERITA.bab.length) return;
      n = i;
      $("isi").replaceChildren(halaman(CERITA.bab[n]));
      mundur.disabled = n === 0;
      maju.disabled = n === CERITA.bab.length - 1;
      scrollTo(0, 0);
    }
    addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight") buka(n + 1);
      if (e.key === "ArrowLeft") buka(n - 1);
    });
    let awal = 0;
    addEventListener("touchstart", (e) => awal = e.touches[0].clientX, { passive: true });
    addEventListener("touchend", (e) => {
      const jarak = e.changedTouches[0].clientX - awal;
      if (Math.abs(jarak) > 60) buka(n + (jarak < 0 ? 1 : -1));
    });
    buka(0);
  }

  if (gaya === "novel" || gaya === "chat") {
    const antre = CERITA.bab.flatMap((b) => [{ judul: b.judul }, ...b.isi.map((teks) => ({ teks }))]);
    const hemat = matchMedia("(prefers-reduced-motion: reduce)").matches;
    let n = 0, ketik = null, selesaikan = null;
    const lanjut = tombol("Lanjut", maju);

    function maju() {
      if (ketik) return selesaikan();   // klik saat mengetik: tampilkan penuh
      const item = antre[n++];
      if (!item) return;
      let el;
      if (item.judul) {
        el = buat("h2", item.judul);
      } else if (gaya === "chat") {
        const cocok = item.teks.match(/^([^:]{1,20}):\s*(.*)$/);
        el = buat("p", cocok ? cocok[2] : item.teks,
          !cocok ? "narasi" : cocok[1] === CERITA.aku ? "saya" : "");
        if (cocok) el.prepend(buat("small", cocok[1]));
      } else {
        el = buat("p", hemat ? item.teks : "");
        if (!hemat) {
          let i = 0;
          selesaikan = () => { clearInterval(ketik); ketik = null; el.textContent = item.teks; };
          ketik = setInterval(() => {
            el.textContent = item.teks.slice(0, ++i);
            if (i >= item.teks.length) selesaikan();
          }, 25);
        }
      }
      $("isi").append(el);
      el.scrollIntoView({ behavior: hemat ? "auto" : "smooth", block: "nearest" });
      if (n >= antre.length) lanjut.textContent = "Tamat";
    }
    document.querySelector("main").onclick = maju;
    maju();
    maju();
  }
</script>
</body>
</html>
```
