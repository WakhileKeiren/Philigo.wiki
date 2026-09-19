# ⚙️ Settings & Configuration

PhiliGo works out of the box, but there are a few settings you can change.

---

## 🎨 Theme (Light / Dark)

**What it does:** Switches the whole app between light and dark mode.

**How to change:**
1. Open PhiliGo
2. Tap **Profile** (bottom nav)
3. Tap **Theme**
4. It toggles between Light and Dark
5. Your choice is saved automatically

**Where it's stored:** `localStorage` key `philigo_v2` → `theme` field

**How to add your own theme:**
1. Open `css/styles.css`
2. Find `:root { ... }` — these are light mode variables
3. Find `[data-theme="dark"] { ... }` — these are dark mode variables
4. Add a third block: `[data-theme="yourtheme"] { ... }`
5. Override variables like `--bg`, `--text`, `--green`
6. In `app.js`, change `state.theme` to your new theme name

---

## 🌐 Language (English / siSwati)

**What it does:** Switches the Education Hub between English and siSwati.

**How to change:**
1. Open PhiliGo
2. Tap **Learn** (bottom nav)
3. Tap **🇬🇧 English** or **🇸🇿 siSwati**
4. Content switches instantly

**How to add a new language:**
1. Open `js/games.js`
2. Find `const EDU_EN = [...]` and `const EDU_SS = [...]`
3. Copy one array and translate every string
4. Name it `EDU_FR` (for French, for example)
5. In `app.js`, find the language toggle logic and add your code
6. Add a button in `index.html` under `.lang-toggle`

---

## 🔔 Notifications (On / Off)

**What it does:** Toggles in-app reminder banner visibility.

**How to change:**
1. Profile → Notifications
2. Tap to toggle

**Note:** PhiliGo does not currently send push notifications. The reminder banner appears inside the app when you open it.

**How to add real push notifications:**
1. Add a `Notification.requestPermission()` call in `app.js`
2. Use the `Notification` API to schedule reminders
3. For background notifications, you need a service worker with `showNotification()`
4. For scheduled reminders, consider a library like `Push.js` or a backend

---

## 🖼️ Image Source (Online / Local)

**What it does:** Switches between loading images from the internet and loading them from a local `images/` folder.

**How to change:**
1. Profile → Settings → Image Source
2. Toggle between Online and Local

**How to add local images:**
1. Create a folder `images/` in your repo
2. Add JPG/PNG files named after each item (e.g., `fries.jpg`, `kota.jpg`)
3. In the app, toggle Image Source to Local
4. If an image is missing, it falls back to a placeholder

---

## 🔐 Parent PIN

**What it does:** Protects the caregiver dashboard from children.

**How to change:**
- The PIN is set during onboarding
- To change it later, clear app data and re-onboard (or edit `state.pin` directly in `localStorage`)

**How to add a "change PIN" screen:**
1. Add a new screen in `index.html`: `<section class="screen" id="sc-change-pin">`
2. Add a menu item in Profile: `<div class="pm-item" onclick="nav.go('change-pin')">Change PIN</div>`
3. In `app.js`, add a small form with two inputs (old PIN + new PIN)
4. On submit, verify old PIN, then set `state.pin = newPin; save();`

---

## 🎵 Sound Effects

**What it does:** PhiliGo uses the Web Audio API to generate simple tones — no audio files needed.

**How to change:**
1. Open `js/app.js`
2. Find the `sound` object
3. Each method (`coin`, `tap`, `win`, `lose`, `pop`, `error`, `notify`) uses `beep(freq, dur, type, vol)`
4. Change the frequency (Hz) or duration (seconds) to alter the sound
5. To add a new sound: `mysound() { beep(440, 0.1); }`

**How to add real audio files:**
1. Add `.mp3` files to an `audio/` folder
2. In `app.js`, replace `beep()` calls with `new Audio('audio/coin.mp3').play()`
3. Preload sounds to avoid delay: `const coinSound = new Audio('audio/coin.mp3');`

---

## 📳 Haptic Feedback (Vibration)

**What it does:** Vibrates the phone on taps, wins, and errors.

**How to change:**
1. Open `js/app.js`
2. Find `haptic(pattern)`
3. Pattern can be a number (milliseconds) or an array like `[100, 50, 100]`
4. To disable: in `haptic()`, just `return;` at the top

**Note:** Haptics only work on Android Chrome and some other browsers. iOS Safari does not support `navigator.vibrate()`.

---

## 📱 PWA Settings (Manifest)

**What it does:** Controls how the app appears when installed on a phone.

**How to change:**
1. Open `manifest.json`
2. Edit these fields:
   - `name` — full app name
   - `short_name` — name on home screen (max 12 chars)
   - `theme_color` — status bar colour (hex)
   - `background_color` — splash screen colour
   - `display` — `standalone` (app-like) or `fullscreen`
   - `orientation` — `portrait` or `any`
3. Commit and reinstall the PWA

**How to add real icons:**
1. Generate icons at [realfavicongenerator.net](https://realfavicongenerator.net/)
2. Download the package
3. Create a folder `icons/` in your repo
4. Upload `icon-192.png` and `icon-512.png`
5. In `manifest.json`, add:
```json
"icons": [
  { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
  { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
]