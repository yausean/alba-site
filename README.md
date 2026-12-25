# Alba Kids website

This repository serves the homepage, [family guide](support.html) and
[privacy policy](privacy.html) at way2goalba.com. GitHub Pages serves the
root of `main`. Prepare changes on a draft branch.

## Editing and preview

The source files live in the private app repository. Copy only
`docs/index.html`, `docs/support.html`, `docs/privacy.html` and
`docs/site-assets/` to the website root. Keep the historical build anchors
in both reference pages. Older app versions link directly to them.

Open `index.html` locally, or run
`python3 -m http.server 8749 --bind 127.0.0.1` from the website checkout.
No build step or third-party scripts are required.

## Assets

- The four lossless WebP screenshots show the native 1.1.0 screens with
  fictional family data. Capture the tablet layout on an iPad simulator.
- The [App Store badge](https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg)
  is Apple's original SVG. Follow the [badge guidelines](https://developer.apple.com/app-store/marketing/guidelines/).
- The self-hosted Nunito Latin variable font comes from Fontsource.
  Its [SIL Open Font License](site-assets/Nunito-OFL.txt) travels with the font.
