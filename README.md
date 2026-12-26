# VR Apps Hub (GitHub Pages)

Multi-app static hosting hub for Cardboard / Irusu VR scenes and web apps on Android Chrome. Served over **HTTPS** via GitHub Pages so Chrome permits gyroscope head tracking.

## Live Links
- **VR Apps Hub:** https://anmolshingare.github.io/cardboard-vr-demo/
- **Cosmic Horizon — VR Observatory:** https://anmolshingare.github.io/cardboard-vr-demo/apps/cosmic-horizon/
- **Quick Test Scene:** https://anmolshingare.github.io/cardboard-vr-demo/apps/quick-test-scene/

## Folder Structure
```text
Cardboard_VR_Demo/
├── index.html                   # Launcher hub displaying all registered VR apps
├── .nojekyll                    # Serves all folders directly (faster, no Jekyll filtering)
├── apps/
│   ├── registry.js              # List of VR apps shown on the hub page
│   ├── cosmic-horizon/
│   │   └── index.html           # Cosmic Horizon — Cardboard VR Observatory
│   ├── quick-test-scene/
│   │   └── index.html           # Cardboard VR Quick Test Scene
│   └── _template/
│       └── index.html           # Starter folder to copy for future VR apps
└── shared/
    └── README.md                # Space for shared textures, audio, models, or helpers
```

## How to Host a New VR App
1. Create a folder: `apps/<app-name>/` (use lowercase letters and hyphens, e.g. `apps/solar-system/`).
2. Put your `index.html` (and any local `.js`, `.css`, images, audio, or 3D models) inside that folder.
3. Add one entry to `apps/registry.js` with `title`, `description`, `path`, `tag`, `status`, and `added`.
4. Commit on a sandbox branch, review/merge to `main`, and push to GitHub. GitHub Pages automatically publishes it at:
   `https://anmolshingare.github.io/cardboard-vr-demo/apps/<app-name>/`

## Phone Gyroscope Checklist (Moto + Irusu)
1. Open the `https://` link in Chrome on your phone (never open downloaded `.html` files directly from storage).
2. Tap the lock/settings icon left of the address bar → **Permissions** / **Site settings** → set **Motion sensors** to **Allow**.
3. Rotate to landscape, tap **Enter Cardboard VR**, and place the phone inside your Irusu headset.
4. If rotation still does not move, confirm your phone model has a hardware gyroscope using an app like **DevCheck** or **Sensor Box**.
