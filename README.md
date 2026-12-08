# Loopbound — support & privacy

Public host for the game, served at
<https://benjamin-mogensen.github.io/loopbound-site/>. It holds the two pages App
Store Connect requires:

- <https://benjamin-mogensen.github.io/loopbound-site/support.html>
- <https://benjamin-mogensen.github.io/loopbound-site/privacy.html>

This site is intended as the **marketing URL and support URL** on the App Store
record. The store button on `index.html` is a placeholder until the listing
exists; replace it, and add the `apple-itunes-app` meta tag, when the App Store ID
is assigned.

Source of truth: the private `LoopboundNoAds` repo — `ORCHESTRATION/DECISIONS.md`,
`ORCHESTRATION/ASSUMPTIONS.md` and the shipping app's behaviour. Copy the current
policy here and push when it changes.

The game itself never fetches these pages; they exist for App Store transparency
and customer support only.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Product page: what the game is, features, the free-try/one-unlock promise |
| `support.html` | How to play, FAQ, restore purchases, contact |
| `privacy.html` | Privacy policy: no data collected, StoreKit-only network, no permissions |
| `assets/` | Icon and screenshots exported from the shipping build |

**`assets/home.png` is stale and must be recaptured before submission.** It is a
700×1018 capture of a build that showed only the logo, the tagline and the
Unlock Everything button; the shipping home screen has Continue, the Daily card
and the nine-pack shelf, so the picture and the page disagree. A screenshot of a
build that no longer exists is a 2.3.3 exposure on the marketing URL, not a
cosmetic one. `assets/game.png` and `assets/victory.png` are still missing, so
the index is two screenshots short of its three-column layout.

`assets/icon.png` is the shipping app icon, downscaled from the 1024 px asset in
`LoopboundNoAds/App/Resources/Assets.xcassets/AppIcon.appiconset/` (D-083).
Regenerate it from that file if the icon ever changes; it is not drawn here.

## Publishing

GitHub Pages serves the repository root from `main`. Push to `main` and the site
rebuilds automatically. There is no build step, no JavaScript and no external
requests, so the pages work from `file://` as well.

## Placeholders

- **The App Store listing link.** The id is known (`6844295580`); the swap is
  prepared in a comment in `index.html` and belongs in the same window as the
  build upload (D-084). `support.html` also says "The App Store listing will be
  linked here when it goes live" and must change with it.
- **`assets/home.png`** — recapture from the shipping build; **`assets/game.png`**
  and **`assets/victory.png`** — still missing.
