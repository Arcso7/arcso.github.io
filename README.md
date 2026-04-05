# Áron Kőrös — Portfolio Website
## Deployment Guide (GitHub Pages — Free)

---

### Files in this portfolio

```
portfolio/
├── index.html        ← Home / Cover page
├── story.html        ← My Story (journal narrative + milestones)
├── experience.html   ← Professional experience (3 roles)
├── skills.html       ← Technical & soft skills + languages
├── education.html    ← ELTE degrees + Erasmus Modena
├── contact.html      ← Contact details + live QR code
├── style.css         ← Complete design system
└── README.md         ← This file
```

---

### Step 1 — Create a GitHub account

1. Go to **https://github.com** and sign up for a free account.
2. Choose a username — this will become part of your portfolio URL.
   Example username: `aronkoros` → URL will be `https://aronkoros.github.io`

---

### Step 2 — Create the repository

1. After signing in, click the **+** icon → **New repository**
2. Name it exactly: `[yourusername].github.io`
   Example: `aronkoros.github.io`
3. Set it to **Public**
4. Do NOT check "Add a README file"
5. Click **Create repository**

---

### Step 3 — Upload the files

**Option A — Browser upload (no coding needed):**
1. On your new repository page, click **uploading an existing file**
2. Drag and drop ALL files from this folder:
   - index.html
   - story.html
   - experience.html
   - skills.html
   - education.html
   - contact.html
   - style.css
3. Scroll down, click **Commit changes**

**Option B — GitHub Desktop (easier for future updates):**
1. Download GitHub Desktop: https://desktop.github.com (free)
2. Clone your repository to your computer
3. Copy all portfolio files into the cloned folder
4. In GitHub Desktop: write a commit message → Click **Commit to main** → **Push origin**

---

### Step 4 — Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top tab)
3. Click **Pages** in the left sidebar
4. Under **Source**, select **Deploy from a branch**
5. Under **Branch**, select **main** → **/ (root)**
6. Click **Save**
7. Wait 2–3 minutes, then visit: `https://[yourusername].github.io`

---

### Step 5 — Update the QR code URL

Once your site is live:
1. Open `contact.html` in a text editor
2. Find the line: `'https://[yourusername].github.io'`
3. Replace `[yourusername]` with your actual GitHub username
4. Re-upload the updated `contact.html` to GitHub
5. The QR code on the Contact page will now point to your live site

---

### Step 6 — Download and print the QR code

1. Visit your live portfolio: `https://[yourusername].github.io/contact.html`
2. Click **↓ Download QR Code**
3. A PNG file will download to your computer
4. Paste this QR code image onto your printed CV (at least 3×3 cm)
5. HR specialists can scan it with any smartphone camera

---

### Updating the portfolio later

To make changes:
1. Edit the relevant HTML file on your computer
2. Re-upload it to GitHub (drag and drop, then commit)
3. Changes go live within 1–2 minutes

---

### Technical notes

- **No build step required** — pure HTML/CSS/JavaScript
- **Fonts** load from Google Fonts (requires internet)
- **Images** load from Unsplash (requires internet) — to use your own photo, replace the `src` URLs in each `<img>` tag
- **QR code** generated client-side using QRCode.js (open source, from Cloudflare CDN)
- **Mobile-friendly** — fully responsive down to 375px screen width
- **No cookies, no tracking, no server required**

---

### To add your own photo (optional)

In `index.html`, find:
```html
<img src="https://images.unsplash.com/photo-1486406146926..." alt="Financial district skyline" />
```
Replace the `src` with the path to your image file (upload it to the same folder on GitHub).

---

*Built with HTML · CSS · JavaScript · GitHub Pages · QRCode.js*
*All tools used are free and open source.*
