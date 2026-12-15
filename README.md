# AccoladeVentures – Sri Lanka Expo 2027 · Digital Invitation

Animated mobile e-invitation. Opens with a glowing 3D particle ring around the AV logo (tap the logo), then: hero with live 3D hologram background and countdown, group companies, exhibition gallery, 4-day timeline with calendar save, venue and directions, share button, and a contact footer with flowing light-streak background. Background music plays after the guest taps the logo.

- **Event:** 14–17 January 2027 · BMICH, Colombo · Booths H1–H5
- **Contact:** 076 565 6555 · https://accoladeventures.com/
- `index.html` is the whole invitation; `assets/` holds logos (4K transparent masters in `assets/logo-4k/`), banners, music and the share-section video.

## Publish free (GitHub Pages)
1. Create a repository on GitHub and upload everything in this folder (keep the `assets` folder next to `index.html`).
2. Settings → Pages → Branch: `main` / root → Save.
3. Your link: `https://<your-username>.github.io/<repo-name>/` – share this in WhatsApp.

(Netlify Drop, Cloudflare Pages or any web host also works: just upload the folder.)

## Before you send it
- **WhatsApp preview picture:** in `index.html`, near the top, the `og:image` line points to `https://YOUR-LINK/assets/og-image.jpg`. Replace `YOUR-LINK` with your live address (for example `your-username.github.io/repo-name`).
- **Music:** `assets/music.mp3` (Netuno Soundtracks, "Empower the Future"). Please keep to the licence terms of that track.

## Edit
- Companies: the `CO` list in the script (names, and the `assets/logo-*.png` / `assets/banner-*.jpg` files). Replace any image by overwriting the file in `assets/` with the same name.
- Contact number / website: search for `076 565 6555` and `accoladeventures.com` in `index.html` (footer).
- Share-section background: `assets/share-bg-4k.mp4` (3840 px wide, plays once, holds the final frame) with `assets/share-bg-poster.png` as its still image.
- The hero (3D hologram), opening (particle ring) and footer (light streaks) backgrounds are drawn in code, so they stay sharp at any resolution including 4K.

- **Winter rain:** slow-motion round raindrops fall over the whole invitation, and the gold accents are now icy blue. Speed/amount: see the `winter rain` script at the end of `index.html` (`9+Math.random()*9` = seconds per drop, bigger is slower; `60` = number of drops). Remove: delete the `<div id="rain">` line and that script.

- **Images:** all logos, banners and pictures are now embedded inside `index.html`, so they show even if the `assets` folder is missing. Keep the `assets` folder next to `index.html` for the music and background video. Always extract the zip fully (do not open index.html from inside the zip) and upload the `assets` folder to GitHub too.


- **Expo background picture:** the "The Expo" section now has the expo-hall photo behind it (embedded in `index.html`; a copy is `assets/expo-hall-bg.jpg`), behind it.

- **Music:** `assets/music.mp3` is a 50-second cut (with soft fade in/out) of the background track; it loops. To use the full track, replace the file.
