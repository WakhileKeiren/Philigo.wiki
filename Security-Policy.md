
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

📧 **[your-email@example.com]**

> Replace with your real email address, or use the contact on your Linktree.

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

## 🔧 How to Add This Security Policy to Your GitHub Repo

GitHub has a special place for security policies. Here's how to enable it:

### Step 1: Create the file

1. In your repo, click **Add file → Create new file**
2. Name it: `SECURITY.md`
3. Paste this policy (or your own)
4. Commit

### Step 2: Verify it appears

1. Go to your repo's **Security** tab
2. You should see **"Security policy"** listed on the left sidebar
3. Click it — your policy appears

### Step 3: Enable private vulnerability reporting

1. Go to **Settings → Security → Code security and analysis**
2. Find **"Private vulnerability reporting"**
3. Click **Enable**
4. Now researchers can report issues privately through GitHub

### Step 4: Enable Dependabot (optional)

1. Same settings page
2. Find **"Dependabot alerts"** → Enable
3. Find **"Dependabot security updates"** → Enable

PhiliGo has zero dependencies, so Dependabot won't find anything — but it's good practice.

---

## 📋 Security Checklist for Contributors

Before submitting a pull request, check:

- [ ] No `eval()` or `Function()` constructors
- [ ] No `innerHTML` with unsanitised user input
- [ ] No hardcoded API keys or secrets
- [ ] No external scripts loaded from untrusted CDNs
- [ ] No data sent to third-party servers
- [ ] All user input is escaped before display
- [ ] No `localStorage` keys that could leak PII

---

## 📜 License Note

This security policy is provided as-is. It does not create any legal warranty or obligation. PhiliGo is a personal project, not a certified medical device.