# Deopher Quimbo — Portfolio Website

A modern, dark-mode portfolio for **Deopher T. Quimbo**, a BS Information Systems student at
Davao Del Norte State College. Built with plain HTML5, CSS3, and JavaScript (no framework, no
build step) so it can be deployed directly on GitHub Pages.

**Live structure preview:** open `index.html` in a browser, or deploy with the steps below.

---

## Features

- Full-screen animated hero with a custom canvas **node-network** visualization (a nod to
  systems analysis / data structures) and a Typed.js rotating role line
- Glassmorphism cards throughout (skills, timeline, projects, experience)
- Scroll-reveal animations via AOS, tilt/glare on cards via VanillaTilt.js, subtle GSAP
  parallax on the hero glow
- Animated education timeline and experience timeline
- Six placeholder Information Systems project cards (Student Management System, Inventory
  System, Library Management System, Attendance Monitoring System, POS System, Portfolio site)
- Resume section with a real, generated one-page **PDF resume** you can download or preview
- Working contact form UI (front-end only — see [Wiring the contact form](#wiring-the-contact-form))
- Custom cursor, scroll-progress bar, page loader, back-to-top button, responsive mobile menu
- Dark theme only, tuned for the specified palette (see [Design tokens](#design-tokens))
- SEO: meta description/keywords, Open Graph + Twitter cards, JSON-LD structured data,
  `robots.txt`, `sitemap.xml`, canonical tag
- Accessible: semantic landmarks, visible focus states, `prefers-reduced-motion` support,
  `aria-live` form status, labeled form fields

## Technologies used

| Purpose | Library | Loaded via |
|---|---|---|
| Icons | Font Awesome 6 | CDN |
| Scroll-reveal animation | AOS | CDN |
| Typing effect | Typed.js | CDN |
| Motion / parallax | GSAP | CDN |
| Card tilt effect | VanillaTilt.js | CDN |
| Fonts | Poppins, Inter, Space Grotesk | Google Fonts |

No npm install, no bundler — everything runs from static files.

## Project structure

```
portfolio/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   ├── img/
│   │   └── og-cover.svg
│   ├── icons/
│   └── files/
│       └── resume.pdf
├── favicon.svg
├── robots.txt
├── sitemap.xml
├── .gitignore
└── README.md
```

> Note: the spec asked for `favicon.ico`; this build ships a scalable `favicon.svg` instead
> (referenced from `index.html`), since SVG favicons render crisply at every size and are
> supported by all current browsers. Swap in a `.ico`/`.png` if you need legacy support.

## Installation

1. Download or clone this folder.
2. Open `index.html` directly in a browser — no server or build step required.

For local development with live-reload, you can optionally use any static server, e.g.:

```bash
npx serve .
# or
python3 -m http.server 5500
```

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `deopherquimbo.github.io` for a user site, or any
   name for a project site).
2. Push this folder's contents to the repository root:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Your site will publish at:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<repo-name>/` (for any other repo name).
7. Update the `og:url`, `canonical`, and `sitemap.xml` URLs in `index.html`/`sitemap.xml` to
   match your real published URL.

## Customization guide

- **Colors** — all defined once as CSS custom properties at the top of
  `assets/css/style.css` under `:root` (`--primary`, `--secondary`, `--accent`, `--bg`, etc.).
  Change them there and the whole site updates.
- **Fonts** — swap the Google Fonts `<link>` in `index.html` and the `--font-*` variables in
  `style.css`.
- **Content** — all text lives directly in `index.html`; each section is clearly commented
  (`<!-- ============ ABOUT ============ -->`, etc.).
- **Projects** — duplicate a `.project-card` block in the Projects section and update the
  icon class in `project-thumb[data-icon="..."]` (add a matching CSS rule if you introduce a
  new icon) plus the tags, description, and links.
- **Resume PDF** — replace `assets/files/resume.pdf` with your own file, keeping the same
  filename, or update the `href` in the Hero and Resume sections.

### Wiring the contact form

The form currently only shows a confirmation message locally — it does not send email. To
make it functional without a backend, the fastest options are:

- [Formspree](https://formspree.io) — point the form's `action` to your Formspree endpoint.
- [EmailJS](https://www.emailjs.com) — call their JS SDK from `assets/js/script.js` inside the
  existing `submit` handler.
- A serverless function (e.g. a small Cloudflare Worker or Netlify Function) that forwards to
  `qdeopher@gmail.com`.

## Performance & accessibility notes

- Fonts are preconnected; third-party scripts are loaded from CDNs with no blocking build step.
- Animations respect `prefers-reduced-motion`.
- All interactive elements have visible focus states for keyboard users.
- Canvas particle count scales down automatically on smaller viewports.

## License

Free to use and modify for personal portfolio purposes.

## Contact

**Deopher T. Quimbo**
Davao City, Philippines
Email: [qdeopher@gmail.com](mailto:qdeopher@gmail.com)
Phone: 0991 296 8924
