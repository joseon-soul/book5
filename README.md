# Book 5 — Four Seasons in Seorak · QR Viewer

Live site: **https://joseon-soul.github.io/book5/?part=1**

Static, dependency-free viewer for the QR codes printed in *Hana's Time-Slip to Joseon — Book 5: Four Seasons in Seorak* (The Hana Adventure Coloring Series · Joseon Soul).
No CDN, no fonts, no analytics, no login — one HTML file, a `photos/` folder, four 30-second chapter videos, and a `videos.json` manifest.

## Files

```
index.html                    viewer (?part=1..4)
videos.json                   video manifest — {"ready": true, "parts": {...}}
part1_30s_story.mp4           Spring · The Mountain Wakes
part2_30s_story.mp4           Summer · Green and Loud
part3_30s_story.mp4           Autumn · The Mountain Turns Red
part4_30s_story.mp4           Winter · The Quiet Promise
photos/
  part1_1.jpg part1_2.jpg     Spring — Sinheungsa Temple (신흥사)
  part2_1.jpg part2_2.jpg     Summer — Biryong Falls (비룡폭포)
  part3_1.jpg part3_2.jpg     Autumn — Ulsanbawi (울산바위)
  part4_1.jpg part4_2.jpg part4_3.jpg   Winter — Bongjeongam (봉정암) / Seorak snow
```

## What each `?part=N` shows

1. **Chapter video** — the 30-second vertical (720×1280) animated story with English narration, played from `part{N}_30s_story.mp4`.
2. **Chapter card** — title, Korean subtitle, short English description, Korean-word chips.
3. **Open in Google Maps** button — official Google place link (cid URL).
4. **Field photograph gallery** — tap a photo for a lightbox with prev/next (keyboard ← → Esc).
5. **Photo credits** — title, author, license link, Wikimedia Commons source page per photo.

## Photo credits

Field photographs are from Wikimedia Commons under CC0, CC BY and CC BY-SA licenses:

| File | Title | Author | License |
|---|---|---|---|
| `part1_1.jpg` | Azaleas at Sinheungsa Temple | Flingsun | CC BY-SA 4.0 |
| `part1_2.jpg` | Pavilion at Sinheungsa Temple | Bernard Gagnon | CC0 |
| `part2_1.jpg` | Biryong Falls in the Green Forest | Jhkangphoto (Jinhyo Kang) | CC BY-SA 4.0 |
| `part2_2.jpg` | Biryong Falls, Portrait View | Olga Lipunova | CC BY-SA 3.0 |
| `part3_1.jpg` | Ulsanbawi in Autumn | Elananna | CC BY-SA 3.0 |
| `part3_2.jpg` | The Granite Crags of Ulsanbawi | kallerna | CC BY-SA 4.0 |
| `part4_1.jpg` | The Five-Story Stone Pagoda of Bongjeongam | 손묵광 (Son Muk-gwang) | CC BY-SA 4.0 |
| `part4_2.jpg` | Snow-Covered Ulsanbawi | SEUNGMIN WOO | CC BY-SA 3.0 |
| `part4_3.jpg` | Winter on the Seoraksan Ridge | Educational Broadcasting System (EBS) | CC BY 4.0 |

The photos were resized and re-encoded, and some were cropped. Source pages and license links are listed with each chapter on the site.

## Local preview

```bash
python3 -m http.server 8765
# http://localhost:8765/?part=1  ...  ?part=4
```

## Publishing

This folder is the site root: GitHub Pages serves `main` / `/ (root)`.
When adding or replacing a video, commit that single mp4 on its own and push once (keeps each push small).

Story and pictures by Joseon Soul · joseonreborn.com · @joseonsoul_kr
