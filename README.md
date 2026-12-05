# Abstract Lab

Turn photos into abstract images on your phone. Abstract Lab has liquify-style brushes (warp, twirl, bulge/pinch, stretch, ripple, smear and lens), colour brushes (hue and vivid), colour adjustments and gradient maps, mirrors and kaleidoscopes, layers with blend modes, red, green and blue channel layers, a Random mix button, undo and redo, and saving at full resolution.

[Open](https://as1-design.github.io/abstract-lab/)

## Install on Android

Open the link in Chrome, then choose the menu (⋮) and **Add to Home screen** or **Install app**. After the first visit, the app works offline.

## Saving

You edit a smaller copy of the photo, so the brushes stay smooth. While you edit, the app repeats each change on a full-size copy in the background, so saving is quick. The Save sheet shows how long saving will take if the background copy is still catching up.

## Privacy

Photos stay on the device and are never uploaded. The app stores only its tool settings in the browser. Work in progress is not kept when the app is closed, so save the image first.

## Files

`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`. When you upload a new version, change `CACHE` in `sw.js` so that phones load it.
