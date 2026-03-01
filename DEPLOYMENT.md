# Roothea — Organic Wellness Salon 🌿
### Deployment & Setup Guide

---

## Project Structure
```
glacial-asteroid/
├── index.html          # Main website
├── style.css           # All styles & design tokens
├── main.js             # Lightweight vanilla JS
├── hero_salon.png      # Hero background image
├── spa_experience.png  # Spa section background
├── botanical_facial.png
├── ingredients_flatlay.png
├── transformation_glow.png
├── journal_nature.png
└── DEPLOYMENT.md       # This file
```

---

## Running Locally

No build step needed — it's pure HTML/CSS/JS.

### Option 1: VS Code Live Server
1. Install **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**
3. Opens at `http://127.0.0.1:5500`

### Option 2: Python HTTP Server
```bash
# Python 3
python -m http.server 8080
# Then visit: http://localhost:8080
```

### Option 3: Node.js (npx serve)
```bash
npx serve .
# Then visit: http://localhost:3000
```

---

## Deploying to Netlify (Recommended)

### Method A: Drag & Drop (Fastest)
1. Go to [app.netlify.com](https://app.netlify.com)
2. In the **Sites** dashboard, drag and drop the entire `glacial-asteroid/` folder
3. Your site is live in ~10 seconds!
4. Get a free `.netlify.app` URL or connect your custom domain

### Method B: CLI Deploy
```bash
npm install -g netlify-cli
netlify login
netlify deploy --dir . --prod
```

---

## Deploying to Vercel

### Method A: Vercel CLI
```bash
npm install -g vercel
vercel login
vercel --name roothea-wellness
# Follow prompts — no build step needed
```

### Method B: GitHub + Vercel (Auto-deploy)
1. Push this folder to a GitHub repo
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the GitHub repo
4. Leave all defaults (no build command needed for static sites)
5. Click **Deploy**

---

## Custom Domain Setup

### Netlify
1. Go to **Site Settings → Domain Management**
2. Click **Add Custom Domain**
3. Enter your domain (e.g., `roothea.com`)
4. Follow DNS instructions

### Vercel
1. Go to **Project → Settings → Domains**
2. Enter your domain and follow DNS verification steps

---

## Performance Optimizations Applied
- ✅ Lazy loading on all below-fold images
- ✅ `preconnect` hints for Google Fonts
- ✅ `decoding="async"` on gallery images
- ✅ Minimal JS (no frameworks, no heavy libraries)
- ✅ CSS custom properties for fast rendering
- ✅ IntersectionObserver for scroll animations (no scroll event heavy lifting)
- ✅ `passive: true` on scroll listeners

## Optional Next Steps
- Convert `.png` images to `.webp` for even faster loads:
  ```bash
  # Using ImageMagick
  convert hero_salon.png -quality 80 hero_salon.webp
  ```
- Add Google Analytics or Plausible Analytics
- Integrate a real booking system (Calendly, Acuity, or a custom backend)
- Connect the newsletter form to Mailchimp or ConvertKit
- Add `robots.txt` and `sitemap.xml` for full SEO

---

*Crafted with care by HRILAX*
