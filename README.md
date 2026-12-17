<div align="center">

# Devansh Kashyap — Portfolio

**I build software _from the ground up._**

Personal portfolio of a 19-year-old developer writing interpreters, database engines<br/>
and terminal tools from scratch in C and C++.

[![Live site](https://img.shields.io/badge/live-devanshkashyap.vercel.app-ff5a1f?style=for-the-badge&labelColor=0f0f11)](https://devanshkashyap.vercel.app)
[![GitHub](https://img.shields.io/badge/github-kashyap--devansh-f2f0eb?style=for-the-badge&logo=github&logoColor=f2f0eb&labelColor=0f0f11)](https://github.com/kashyap-devansh)

![React](https://img.shields.io/badge/React_19-0f0f11?style=flat-square&logo=react)
![Vite](https://img.shields.io/badge/Vite_8-0f0f11?style=flat-square&logo=vite)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0f0f11?style=flat-square&logo=framer)
![Vercel](https://img.shields.io/badge/Vercel-0f0f11?style=flat-square&logo=vercel)

<br/>

<a href="https://devanshkashyap.vercel.app">
  <img src="docs/screenshots/home-hero.webp" alt="Portfolio home page: the DEVANSH wordmark surrounded by orbiting tech icons" width="100%" />
</a>

</div>

---

## Tour

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/home-scroll.webp" alt="Selected work section with coded project covers" /></td>
    <td width="50%"><img src="docs/screenshots/projects-scroll.webp" alt="Projects page with live recorded previews" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Selected work</b> — every cover is drawn in code, tinted per project</sub></td>
    <td align="center"><sub><b>Projects</b> — hover a card to play a recorded demo of the real app</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/about.webp" alt="About page with portrait" /></td>
    <td width="50%"><img src="docs/screenshots/resume.webp" alt="Résumé page rendered as a printable sheet" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>About</b> — who I am, what I'm building, where I learned it</sub></td>
    <td align="center"><sub><b>Résumé</b> — a live HTML sheet that also prints to the PDF download</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="68%"><img src="docs/screenshots/home-light.webp" alt="Home page in the light theme" /></td>
    <td width="32%"><img src="docs/screenshots/mobile.webp" alt="Home page on a phone" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Light theme</b> — toggle in the navbar, remembered per browser</sub></td>
    <td align="center"><sub><b>Mobile</b> — fully responsive</sub></td>
  </tr>
</table>

## Featured projects

| Project | What it is | Built with |
| --- | --- | --- |
| [**DSA/Animator**](https://github.com/kashyap-devansh/dsa-animator) · [live](https://dsa-animator-kappa.vercel.app) | Code-synced algorithm visualizer | React, Framer Motion |
| [**Ark**](https://github.com/kashyap-devansh/Ark) | SQL-like database engine with a hand-written parser | C++ |
| [**Curio**](https://github.com/kashyap-devansh/Curio) | Interpreted programming language | C |
| [**Scrive**](https://github.com/kashyap-devansh/Scrive) | Vim-like terminal text editor | C++ |
| [**UNO Engine**](https://github.com/kashyap-devansh/uno-engine) | Card game engine | C++ |
| [**Ledger**](https://github.com/kashyap-devansh/Ledger) | Inventory system with file storage | C |

## Highlights

- **Motion with a purpose:** masked word reveals, scroll-scrubbed text, parallax, magnetic buttons, a live terminal and Lenis smooth scrolling. All of it respects `prefers-reduced-motion`.
- **Live project previews:** each card carries a coded cover, and hovering it plays a recording of the actual project.
- **Beat-synced background music** with a mute toggle in the navbar.
- **Two themes:** dark by default and a warm light theme, applied before first paint so there is no flash.
- **Résumé as code:** one source renders the `/resume` page and prints the downloadable PDF.
- **SEO ready:** sitemap, robots.txt, Open Graph previews and `Person` structured data.

## Run it locally

```bash
npm install
npm run dev       # local dev server
npm run build     # production build in dist/
npm run preview   # serve the production build
```

## Editing content

All copy, projects, skills and links live in **`src/data/site.js`**.
To add LinkedIn, set `profile.linkedin` there and it appears in the footer and contact section.

The résumé lives in **`src/data/resume.js`**. It renders at `/resume` with clickable links, and
`/resume?pdf` renders the same sheet with every link removed. After editing, regenerate the
download with:

```bash
npm run resume:pdf   # builds, prints /resume?pdf to public/resume.pdf (needs Chromium)
```

## Project structure

```
src/
├── components/   navbar, footer, cursor, loading screen, project cards, motion helpers
├── pages/        Home, Projects, About, Resume
├── data/         site.js (all site content) · resume.js (résumé content)
└── assets/       icons and images
public/           résumé PDF, music, preview recordings, robots.txt, sitemap.xml
```

## Design

- **Palette (60/30/10):** a warm neutral surface, ink, and a single signal-orange accent. Each project
  also carries a hue lifted from its artwork that only appears on hover.
- **Type:** Archivo (display), Instrument Serif italic (accents), Geist Mono (HUD labels).

---

<div align="center">
<sub>Designed and built by <a href="https://github.com/kashyap-devansh">Devansh Kashyap</a> · deployed on Vercel</sub>
</div>
