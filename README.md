# Shrek Swamp Escape 2

Unity WebGL build of **Shrek: Escape from the Swamp** — ad-free, ready to self-host.

## Play locally

Serve this folder with any static file server, then open `index.html`:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

Or open `index.html` directly in a browser (some browsers restrict local WASM — a local server is recommended).

## Contents

```
├── index.html          # Ad-free game host (no interstitials, banners, or overlays)
├── style.css
├── logo.png
├── background.jpg
└── Build/
    ├── Shrek2.loader.js
    ├── Shrek2.framework.js
    ├── Shrek2.data.br    # Unity asset bundle (~62 MB)
    └── Shrek2.wasm.br    # WebAssembly runtime (~31 MB)
```

## Ad-free changes

The original embed shipped with:

- Yandex Games interstitial ads (`FullAdShow`)
- Rewarded video ads (`RewardedShow`)
- Sticky banner ads (`StickyAdActivity`)
- A custom bottom banner overlay (`#ad-container` iframe)

This build removes all of the above. The JavaScript bridge still satisfies Unity's `YandexGame` plugin so gameplay works without ad interruptions. Rewarded-ad prompts grant rewards instantly with no video.

## Requirements

- A modern browser with WebGL 2 support
- A local HTTP server (recommended for `.br` / WASM loading)

## Disclaimer

Game assets are third-party content distributed for **personal / educational use**. This repository contains only the WebGL build files and a clean host page — not original source project files.

Not affiliated with DreamWorks, Yandex Games, or the original developers.
