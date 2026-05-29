# Ashishtek – US IT Bench Sales & Staffing

Production-ready static website for Ashishtek Consultancy Services — a US IT bench sales and staffing firm.

## 🗂️ Project Structure

```
ashishtek/
├── index.html          # Main HTML page
├── css/
│   └── styles.css      # All styles (extracted from inline)
├── js/
│   └── main.js         # All scripts (extracted from inline)
├── assets/             # Images, icons, and other static assets
├── package.json        # NPM scripts & devDependencies
├── vercel.json         # Vercel deployment configuration
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## 🚀 Local Development

### Prerequisites
- Node.js v16+
- npm v8+

### Install & Run

```bash
# Install dependencies
npm install

# Start local dev server at http://localhost:3000
npm run dev

# Or preview at http://localhost:4000
npm run preview
```

## 📦 Deployment

### Deploy to Vercel (Recommended)

**Option 1 — Vercel CLI**
```bash
npm install -g vercel
vercel login
vercel --prod
```

**Option 2 — GitHub + Vercel Dashboard**
1. Push this project to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your GitHub repo
4. Vercel auto-detects static site settings from `vercel.json`
5. Click **Deploy** — done!

**Option 3 — Drag & Drop**
1. Zip the project folder (excluding `node_modules`)
2. Go to [vercel.com/new](https://vercel.com/new)
3. Drag and drop the zip

### Build Command
This is a **pure static site** — no build step required.
- `npm run build` prints a confirmation message (no compilation needed)
- All files are deployment-ready as-is

## ✅ Features

- **Fully responsive** — mobile, tablet, desktop
- **Animated hero** with floating orbs, grid background, and gradient text
- **Interactive modals** — Callback Request & Free Consultation booking
- **Scroll reveal animations** via IntersectionObserver
- **Marquee ticker** for visa types
- **Floating CTA button** with tooltip
- **Performance headers** — long-term cache for CSS/JS/assets via vercel.json
- **Security headers** — XSS protection, frame options, content type sniffing

## 🎨 Tech Stack

- Pure HTML5 / CSS3 / Vanilla JavaScript
- Google Fonts: [Inter](https://fonts.google.com/specimen/Inter) + [Syne](https://fonts.google.com/specimen/Syne)
- No frameworks, no build tools, no runtime dependencies
- Hosted on Vercel (static)

## 📞 Contact

Update the following placeholders before going live:

| Placeholder | Location | Replace With |
|-------------|----------|--------------|
| `+1 (XXX) XXX-XXXX` | `index.html` (contact strip + footer) | Real phone number |
| `info@ashishtek.com` | `index.html` (contact strip) | Real email address |
| `linkedin.com/company/ashishtek` | `index.html` (contact strip) | Real LinkedIn URL |

---

© 2025 Ashishtek Consultancy Services. All rights reserved.
