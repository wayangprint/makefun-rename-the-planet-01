# BUILD REPORT — makefun-rename-the-planet-01

## Kompetisi

- Slug: `u-motasimfuad-rename-the-planet-094b0369`
- Judul: "Rename the Planet"
- Hadiah: $3.10 total, 10 tempat (1st $0.95), tutup 26 Nov 2026 23:05 WIB
- Repo GitHub (dibuat parent): `wayangprint/makefun-rename-the-planet-01`

## Batas karakter RULES (menang atas angka tugas)

- RULES.txt kit, bagian "The gate": entri adalah **1–200 karakter** UTF-8, bukan hanya
  whitespace. Sama dengan angka tugas (di bawah 200) — tidak ada konflik.
- Baris entri: **124 karakter** — di dalam rentang 1–200.

## Teks entri (persis, satu baris)

> Rename Saturn "The Influencer" — it wears a ring for the photos, but the ring is only ice and dust pretending to be jewelry.

- Jumlah karakter: 124 (dihitung dengan `len()` Python atas isi file, terverifikasi;
  `wc -m` membaca 126 karena locale menghitung byte em-dash — 124 karakter benar)
- sha256 entry.txt: `17b38716f2a47c611e10701199d75606b79bd32be02582b432aff2cae17401de`
- Tanpa newline di akhir file entry.txt (terverifikasi dengan `od -c`).

## Program

- `main.ts` — Node 22, stdlib saja, tanpa network/random/clock. Menulis satu baris
  ke entry.txt (hormat `MAKEFUN_OUTPUT_DIR`, fallback `/output` bila ada, kalau
  tidak di samping script) + echo ke stdout. Guard `guardLength` menolak
  menulis bila panjang di luar 1–200 karakter.
- Revisi (thinking_revised): setelah main.ts pertama jalan, dilakukan revisi nyata
  — draf pertama (Mars "The Landlord", struktur nama + daftar sifat, 96 karakter)
  diganti total dengan baris berbeda planet, struktur, dan kata (Saturnus
  "The Influencer", struktur penamaan + setup + punchline, 124 karakter),
  plus struktur kode diubah dari objek `renameBeats` +
  `assembleLine`/`checkLineLength`/`outputFolder`/`publishLine` menjadi array
  `renaming` + `buildLine`/`guardLength`/`resolveOutputDir`/`writeEntry`.
  Bukan sekadar ganti string. Koreksi selama revisi: join klausa sempat
  menghasilkan em-dash ganda ("photos, — but") — diperbaiki dengan menaruh
  em-dash di akhir klausa pertama dan join spasi biasa.

## Alasan pilihan

- Sesuai subjek: menamai planet tata surya (Saturnus) + alasan dalam kalimat yang
  sama. Alasan membenarkan nama: cincin adalah ciri khas Saturnus sendiri —
  cincin itu sungguh terdiri dari es dan debu — jadi leluconnya tidak cocok
  untuk planet lain. Lucu dari ide, bukan dari plesetan nama planet. Sudut
  segar: bukan plesetan nama yang sudah jelas ("Ring Lord" dsb.) melainkan
  influencer yang memakai cincin demi foto. Ketat: 124 karakter, punchline
  ("pretending to be jewelry") di kata-kata terakhir.

## Verifikasi determinisme (2x run)

- Run 1: `MAKEFUN_OUTPUT_DIR=/tmp/scratch-135a node main.ts`
- Run 2: `MAKEFUN_OUTPUT_DIR=/tmp/scratch-135b node main.ts`
- sha256 kedua entry.txt: `17b38716f2a47c611e10701199d75606b79bd32be02582b432aff2cae17401de`
  (identik dengan entry.txt di repo) — `cmp` mengonfirmasi byte-identik.

## Kit

- Kit: `~/workspace/superteam-raenest/makefun/rename-the-planet-01/u-motasimfuad-rename-the-planet-094b0369-kit/`
- kit.json `bundle_sha256`: `a7e9de689f23ac472fa4f8f9e026f8e6293248e208043122c07fe4fe11bb45a6`
  — sama dengan nilai yang diberikan koordinator (COCOK).
- sha256 tarball kit (artefak berbeda dari bundle_sha256):
  `b65e9ea6332c7731c40eac8ce09f8abe59a95c1651024167c02c6a63f87789fb`

## Commit lokal

- Commit SHA (entry commit): `9764f3cdc726a39b0797a58cd9503c98204f46bb`
  (8 file: main.ts, entry.txt, README.md, LICENSE, .makefun/owner.json,
  requirements.json, BUILD-REPORT.md, .gitignore). BUILD-REPORT.md kemudian
  diperbarui dengan SHA ini dalam commit lanjutan — lihat `git log` untuk
  HEAD final.

## Daftar file

- `main.ts`
- `entry.txt`
- `README.md`
- `LICENSE` (MIT, baris pertama `SPDX-License-Identifier: MIT`)
- `.makefun/owner.json` (wallet `2cy7DSBQwGoXa3w7qEr9VgtxhjLCF8KqpCRc3opcpFTt`)
- `requirements.json`
- `BUILD-REPORT.md`
