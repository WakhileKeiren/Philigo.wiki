
# 🔒 Security Policy

## Our Commitment

PhiliGo handles health information for children. We take that seriously.

This policy explains:
- What data PhiliGo collects (spoiler: almost none)
- How we protect it
- How to report a security issue
- What we will and won't do

---

## 📊 What Data PhiliGo Collects

**PhiliGo does not collect, transmit, or store any personal data on a server.**

Everything stays on your device:

- Hero name and age → stored in your browser's `localStorage`
- Pill history, streaks, coins → stored in your browser's `localStorage`
- Parent PIN → stored in your browser's `localStorage`
- Game high scores → stored in your browser's `localStorage`

**We have no backend. We have no database. We have no analytics. We have no tracking.**

If you delete your browser data, all PhiliGo data is gone. That's by design.

---

## 🛡️ How We Protect Data

Even though data stays on-device, we still take precautions:

- **No third-party scripts** — no Google Analytics, no Facebook Pixel, no trackers
- **No external API calls** — the app never sends data anywhere
- **Service worker caching** — offline assets are cached locally, not transmitted
- **HTTPS only** — GitHub Pages serves the app over HTTPS
- **No cookies** — we don't use cookies at all
- **No accounts** — no email, no password, no login

---

## 🚨 How to Report a Security Issue

**Do NOT open a public GitHub issue for security problems.**

Instead, email directly:

📧 **keirenmavimbela@gmail.com**
**https://linktr.ee/wakhilekeirenmavimbela**

Please include:
- A clear description of the issue
- Steps to reproduce
- What device and browser you used
- Any screenshots (if safe to share)

**What happens next:**
1. You get a reply within 72 hours
2. We investigate and confirm the issue
3. We fix it and credit you (if you want)
4. We publish a note in the release notes

---

## ✅ Supported Versions

PhiliGo is a single, always-updated app. There are no "versions" to support — the live URL is always the latest version.

If you're running an old copy you downloaded months ago, pull the latest from GitHub.

---

## 🚫 What We Won't Do

- We will not sell your data (we don't have any)
- We will not share your data with third parties (there is nothing to share)
- We will not add tracking without a clear, prominent notice
- We will not collect data from children

---

## 🧒 Children's Privacy

PhiliGo is built **for** children but does **not collect data from them**.

- No account creation
- No email required
- No personal identifiers transmitted
- All data is local to the device

This means PhiliGo complies with the spirit of COPPA, GDPR-K, and Eswatini's data protection principles — by simply not collecting anything.

---

