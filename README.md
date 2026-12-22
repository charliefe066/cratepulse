# CratePulse — Ready-to-Deploy Static Web App

Standalone HTTPS-ready version of **CratePulse** (live microphone BPM & Camelot key detection + DJ harmonic recommendations + interactive Camelot Wheel + Next Up Crate).

Mobile browsers (Safari on iPhone, Chrome on Android) require a **top-level `https://` URL** for microphone access (`getUserMedia`).

## Quickest 1-minute Deploy Options

### Option 1: Netlify Drop (no CLI required)
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop this `cratepulse-app` folder onto the page.
3. Open the generated `https://...netlify.app` link on your phone in Safari or Chrome and tap **Listen with Mic**.

### Option 2: Vercel CLI
```bash
npx vercel --prod
```

### Option 3: GitHub Pages
1. Push this folder to a GitHub repository.
2. In **Settings → Pages**, set the source to the branch containing `index.html`.
3. Open the `https://<username>.github.io/<repo>/` link on your phone.

## Tip for iPhone & Android
After opening the deployed HTTPS URL on your phone:
- Tap **Share → Add to Home Screen** (iOS Safari) or **Menu → Install app / Add to Home screen** (Android Chrome).
- Tap **Mic Info** inside the app anytime to verify which browser is running, confirm HTTPS + top-level context, and check microphone permission status.
