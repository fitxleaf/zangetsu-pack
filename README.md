# Zangetsu Curated Pack (`zangetsu-pack`)

Pakej pemasangan ringkas berasaskan **APK rasmi Zangetsu** (`Spyou/Zangetsu`) dengan senarai sumber (*sources*) yang telah ditapis dan fail *backup* siap guna untuk **Telefon Android** dan **Android TV / Google TV**.

## Struktur Fail
- `index.html` — Halaman muat turun mesra telefon & alat kawalan jauh Android TV (*D-pad*).
- `sources/index.json` — Manifest *JS providers* pilihan (4K HDHub, UHD Movies, HDHub4u, HiAnime, AniKoto, Kartoons).
- `backup/zangetsu-backup.json` — Fail *backup* Zangetsu v1 bersih (tanpa data peribadi) yang memautkan `sources/index.json`, repo CloudStream Phisher, serta memasang 6 *JS providers* teras dan 5 *plugin* CloudStream aktif (`StreamPlay`, `SuperStream`, `MovieBoxProvider`, `AnimePahe`, `Anichi`) secara automatik semasa *Restore*.

## Rujukan Komuniti
- [Zangetsu Guide, Repos & Sources (r/animeapp)](https://www.reddit.com/r/animeapp/comments/1xf0fkp/zangetsu_guide_repos_sources/)

## Penafian (Disclaimer)
Halaman dan konfigurasi ini disediakan sekadar perkongsian peribadi dengan menghimpunkan pautan serta sumber terbuka yang memang tersedia secara awam di internet. Tiada sebarang fail media atau video dihoskan di sini. Penggunaan aplikasi serta sumber pihak ketiga adalah atas budi bicara pengguna sendiri, dan pemilik repo ini tidak bertanggungjawab atas sebarang kesulitan, gangguan, atau isu yang timbul pada masa hadapan.

## Cara Guna & Hoskan (Untuk Pemilik)
1. Cipta repo GitHub awam bernama **`zangetsu-pack`** di bawah akaun **`fitxleaf`** dan muat naik semua fail dalam folder ini ke branch `main`.
2. Aktifkan **GitHub Pages** (branch `main`, root `/`) atau *deploy* folder ini ke **Cloudflare Workers Static Assets** / **Cloudflare Pages**.
3. Untuk **Android TV**, pendekkan URL halaman muat turun anda menggunakan pemendek pautan *Downloader* (AFTVnews) supaya penerima hanya perlu menaip kod 5–6 digit.

## Cara Kemas Kini Sumber Pada Masa Hadapan
- Untuk menambah atau membuang *JS provider*, sunting sahaja `sources/index.json` di GitHub.
- Penerima tidak perlu memuat turun APK atau fail *backup* baharu.
