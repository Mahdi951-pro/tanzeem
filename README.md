# TANZEEM — Tasnim High School & College (Website)

**Repository:** Website for *Tanzeem - Tasnim High School & College*
**Author / Maintainer:** [Your name or "Tanzeem - Tasnim"]
**Last updated:** [replace with date]

---

## Overview

This repository contains a modern, responsive single-page website (HTML/CSS/JS) for **Tanzeem - Tasnim High School & College**. It features a hero, programs, admissions, contact form (frontend-only), a motivation video section, and smooth GSAP animations. The design uses a glassmorphism style with gradient accents and is optimized for desktop and mobile.

---

## Features

* Clean, responsive design with modern typography (Poppins).
* Glass/gradient visual style, floating decorative shapes.
* GSAP animations (intro timeline, scroll reveal, subtle floating shapes).
* Hero section with school overview and campus photo.
* Programs, Admissions, About, Contact and Motivation (video) sections.
* Frontend-only contact form with `mailto:` fallback.
* Mobile menu & accessible markup (aria attributes).
* Easy-to-replace assets: `main.jpg`, `moti.mp4`, etc.

---

## File structure (example)

```
/index.html
/main.jpg             # campus photo (replace)
moti.mp4              # motivation video (replace)
/assets/              # optional folder for images, icons, css, js
README.md
```

---

## Setup & Local Preview

No build tools required — this is a static site. To preview locally:

### Option A — double-click `index.html`

Open `index.html` in your browser. (Some features like `video` and `mailto` behave differently when loaded from `file://`.)

### Option B — serve via a simple HTTP server (recommended)

From the project directory, run one of these commands:

**Python 3**

```bash
# macOS / Linux / Windows (PowerShell)
python -m http.server 8000
# then open http://localhost:8000
```

**Node (http-server)**

```bash
npm install -g http-server
http-server -p 8000
# open http://localhost:8000
```

Serving over HTTP avoids certain restrictions (CORS / media autoplay) that can appear when opening the file directly.

---

## Customization

**Branding / text**

* Edit the page title and meta description in the `<head>` of `index.html`.
* Update the site copy (About, Programs, Admissions) to match your actual offerings.

**Images & Video**

* Replace `main.jpg` with your campus photo (same path or update `src`).
* Replace `moti.mp4` with your motivation video (same path or update `src`).

**Colors & Fonts**

* Theme colors are configured in CSS `:root` variables (e.g., `--accent-1`, `--accent-2`).
* Font uses Google Fonts `Poppins` — change by editing the font link in `<head>`.

**Animations**

* GSAP is loaded from CDN. To disable animations, remove the GSAP `<script>` tags or set `prefers-reduced-motion` in your OS.

---

## Contact Form (current behavior)

* The form is frontend-only: it validates inputs and opens the user's mail client via `mailto:` with the message prefilled.
* **To receive messages directly**, add a server-side endpoint to accept submissions (e.g., Node/Express, PHP, or a serverless function) and update the form `action` to POST to that endpoint. For development, consider services like Formspree, Netlify Forms, or a simple backend API.

---

## Dependencies

* Google Fonts: Poppins
* GSAP (CDN): `gsap.min.js` and `ScrollTrigger.min.js`
* No build tools, frameworks or npm dependencies required for static usage.

---

## Accessibility & Best Practices

* Navigation includes `aria` attributes and roles for improved screen reader experience.
* Ensure images include descriptive `alt` text (edit `alt` attributes as needed).
* Consider adding `lang="bn"` sections or translations if publishing primarily for Bangla speakers.

---

## Deployment

You can host the site on any static-hosting platform:

* GitHub Pages
* Netlify
* Vercel
* Firebase Hosting
* Any standard web server (Apache, Nginx)

Steps for GitHub Pages:

1. Push this repo to GitHub.
2. In repository settings → Pages, set the source to `main` branch `/ (root)`.
3. Optionally add a custom domain.

---

## Development notes / TODO

* [ ] Replace frontend `mailto:` fallback with real backend for contact messages.
* [ ] Optimize `moti.mp4` for web (compress / transcode / add poster image).
* [ ] Add image optimization and responsive `srcset`.
* [ ] Add structured data (JSON-LD) for school contact and organization info.
* [ ] Add badges (build/deploy) and LICENSE file if needed.

---

## License

Include a license if this project is public (e.g., MIT). Replace this section with your chosen license.

---

## Contact

For updates or questions about the site:

* Email: `tanzeem000@gmail.com`
* Phone: `+880 1757-377362`

---

**Want this README in Bangla, or with automatic deployment steps (Netlify/GitHub Actions), or turned into a GitHub repo ready-to-deploy?** I can create those now.
