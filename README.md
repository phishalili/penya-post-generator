# Penya Post Generator

A simple web app for making Penya Kosova social media posts as 1080×1080 PNG images.

**Live:** https://phishalili.github.io/penya-post-generator/

- Upload a background photo (drag it to reposition, use the slider to zoom)
- Write a title and a description
- Optionally upload a sponsor logo (drawn on its own at the bottom, transparent PNGs work best)
- The Penya crest is always at the top center
- Drag the title or description on the preview (or use the sliders) to reposition them
- Resize the Penya crest (Logo tab) and the sponsor logo (Sponsori tab)
- Pick title and description colors (default yellow), with quick swatches or any custom color
- Mobile-first layout: preview stays on top, tabs below, big download bar at the bottom
- Click **Shkarko PNG** to download

## Install on Android
Open the live link in Chrome, then tap **Instalo aplikacionin** (or Chrome menu ⋮ → *Add to Home screen / Install app*). It then opens like a normal app and works offline. On phones, **Ndaj / Ruaj në galeri** lets you save the image or send it straight to Instagram/WhatsApp.

Everything runs in the browser. Nothing is uploaded anywhere.
The layout positions are constants at the top of the script in `index.html`.

![Example](docs/example-export.png)
