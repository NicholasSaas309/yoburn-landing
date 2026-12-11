# YoBurn — Landing Page

Static landing page for the YoBurn offer (BuyGoods, aff_id 23866).

## Deploy (Vercel)
This is a plain static site. `index.html` lives at the repository root, so Vercel
serves it with **no build step** and no 404:

1. Import this repo in Vercel.
2. Framework preset: **Other** (no build command, output = root).
3. Deploy.

## Structure
```
index.html
assets/
  css/   bootstrap, bootstrap-icons, aos, main, custom, fonts
  fonts/ rubik (bundled locally)
  js/    bootstrap bundle, aos
  img/   product kits, cards, badges, favicon
  video/ video1.mp4, video2.mp4 (loop + mute toggle)
```

All assets are local — there are no external CDN dependencies except the
head tracking script.

## Notes
- The **Reviews** section uses clearly-marked SAMPLE placeholder text. Replace it
  with real, verified customer reviews before running traffic.
- Prices / checkout links: 2 bottles $158, 3 bottles $207, 6 bottles $294.
