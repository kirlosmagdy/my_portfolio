<div align="center">

# Kirolos Magdy — Portfolio

**Data Engineer · Analytics Engineer · Data Analyst**

A dark, cinematic 3D portfolio — every role, project and CV in one place.
No frameworks, no build step, no dependencies to install: plain HTML, CSS and vanilla JavaScript, with Three.js bundled locally so it also runs fully offline.

[**🌐 Live site — kirolosmagdy.vercel.app**](https://kirolosmagdy.vercel.app/) &nbsp;·&nbsp;
[LinkedIn](https://linkedin.com/in/kirolos-magdy1) &nbsp;·&nbsp;
[GitHub](https://github.com/kirlosmagdy) &nbsp;·&nbsp;
[Email](mailto:kirolosmagdy242@gmail.com)

[![Live](https://img.shields.io/badge/LIVE-kirolosmagdy.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://kirolosmagdy.vercel.app/)
[![No build step](https://img.shields.io/badge/build_step-none-e39b25?style=for-the-badge)](#-how-it-is-built)
[![Three.js](https://img.shields.io/badge/3D-three.js-308466?style=for-the-badge&logo=threedotjs&logoColor=white)](#-how-it-is-built)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](#-how-it-is-built)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](#-how-it-is-built)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#-how-it-is-built)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)](#-how-it-is-built)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://kirolosmagdy.vercel.app/)

</div>

<img src="docs/screenshots/hero.webp" alt="Home page: 3D portrait disc, orbiting rings and floating stack chips" width="100%" />

---

## Why this exists

Recruiters and hiring managers don't read CVs the same way, and the same project is worth telling differently to a **Data Engineer**, an **Analytics Engineer** and a **Data Analyst** role. Instead of three static CV sites, this one site holds:

* **three tailored CVs** (one per role) with their own preview + download,
* **ten projects**, each written up for the roles it belongs to — pipeline diagram, bullets, stack and repo link,
* **a single link** that can be shared straight into an application (`/#data-engineer`, `/#analytics-engineer`, `/#data-analyst`).

The whole page is generated from **one data file**, which makes adding a new project a 10-line change instead of a redesign.

## Features

| | |
|---|---|
| 🎴 **Roles deck** | Three 3D flip cards. Click one and it flips to its key numbers and opens a detail stage: tailored CV (preview + download), skill matrix, and every project listed in that CV. |
| 🧱 **Project library** | A wide *client work* spotlight card plus a 9-card grid with role filters. Any card expands into a large panel with the pipeline flow diagram, all bullet points, the stack, the "listed in my CVs" badges, a **View repository** button and — for live products — an **Open the live site** button. |
| 🛰️ **3D scene** | A Three.js particle field that morphs with the active role (pipeline → schema → bars), an orbiting-ring portrait disc, and a subtle noise/vignette layer. Bundled locally, so no CDN and no internet needed. |
| 🗺️ **Journey timeline** | Freelance work, education and certifications in one timeline, typed by kind (work / edu / cert) with generated counters. |
| 📄 **CV system** | Each role streams its own PDF in an in-page modal, or downloads it directly. Page-1 previews are pre-rendered, so the cards stay fast. |
| ✉️ **Contact** | One-click copy email, WhatsApp and phone actions, LinkedIn/GitHub links, five freelance profiles, and a contact form that posts through Netlify Forms (or falls back to the visitor's mail app anywhere else). |
| ⌨️ **Interaction detail** | Keyboard navigation (← → / Esc), swipe on phones, deep links to a role, a floating role dock, scroll-reveal, tilt-on-hover, and a loader. |
| ♿ **Respectful of the visitor** | Honours `prefers-reduced-motion`, real `<button>`/`<a>` semantics, ARIA labels and focus handling in both the CV and project dialogs. |
| 📱 **Responsive** | One layout from 360 px to ultrawide — the roles deck scrolls sideways on phones, the project grid reflows 3 → 2 → 1. |

<div align="center">
<img src="docs/screenshots/projects.webp" alt="Projects section with the client-work spotlight card and role filters" width="74%" />
<img src="docs/screenshots/mobile.webp" alt="Mobile home page" width="22%" />
</div>

## 🔧 How it is built

There is **no framework, no bundler and no `npm install`**. Three files of vanilla JavaScript do the work:

| File | Responsibility |
| --- | --- |
| `index.html` | Page skeleton and static markup (hero, sections, dialogs, form). |
| `assets/js/data.js` | **All content** — profile, roles, CVs, projects, skills, timeline, freelance links — as plain objects. |
| `assets/js/main.js` | Renders everything from `data.js`, then wires the interactions: flip cards, filters, FLIP-animated project panel, CV modal, copy-to-clipboard, form, reveal/tilt effects. |
| `assets/js/scene.js` | The Three.js particle scene: geometry morphs per role, pauses when a dialog opens, disabled under reduced motion. |
| `assets/css/style.css` | Design system: warm-black palette, amber accent, teal secondary, fluid type scale, self-hosted fonts. |

**Stack:** HTML5 · modern CSS (custom properties, `@property`, mask/gradients, container-friendly grid) · vanilla ES2020 JavaScript · Three.js `r1xx` (vendored) · Space Grotesk / Inter / Instrument Serif / JetBrains Mono (self-hosted `.woff2`) · deployed on Vercel.

```text
.
├── index.html
├── assets
│   ├── css/style.css
│   ├── js/data.js          # ← all the content lives here
│   ├── js/main.js
│   ├── js/scene.js
│   ├── cv/                 # the 3 downloadable CVs (PDF)
│   ├── img/                # portrait cut-out, avatar/OG image, CV previews, favicon
│   └── vendor/             # three.js + the 4 self-hosted fonts
├── docs/
│   ├── EDITING-GUIDE.md    # how to change any content or colour
│   └── screenshots/
├── netlify.toml            # cache headers (Netlify mirror only)
└── README.md
```

## 🚀 Run it locally

```bash
git clone https://github.com/kirlosmagdy/my_portfolio.git
cd my_portfolio
```

Then either **double-click `index.html`** — it works straight from the file system, no server needed — or serve it if you prefer a real origin:

```bash
python3 -m http.server 8080     # → http://localhost:8080
```

## ✏️ Updating the content

Every word on the page comes from `assets/js/data.js`: add a project to `PROJECTS`, list its key in a role's `projects`, and it appears everywhere — the grid, the filters, the role stage and the counts. Step-by-step instructions (projects, CVs, portrait, colours, timeline, freelance links) are in **[docs/EDITING-GUIDE.md](docs/EDITING-GUIDE.md)**.

Two rules worth remembering:

1. **Replace a CV** by overwriting the PDF in `assets/cv/` (same file name) and re-exporting page 1 to `assets/img/cv-*.webp`.
2. **Keep the folder structure** if you upload files manually — `assets/css`, `assets/js`, `assets/cv`, `assets/img`, `assets/vendor`.

## ☁️ Deployment

The site is live on **Vercel → [kirolosmagdy.vercel.app](https://kirolosmagdy.vercel.app/)**, deployed straight from this repository's `main` branch: no build command, no output directory tricks, framework preset **Other**, publish root `.`.

* **Vercel** (primary): every push to `main` triggers a production deployment. Manual deploy: `npx vercel --prod`.
* **Netlify** (optional mirror): `kirolosmagdy.netlify.app` — drag the folder onto *Deploys*; `netlify.toml` adds the cache headers and the form works through Netlify Forms.
* **GitHub Pages** (optional): publish the repository root as-is.

## 📬 Contact

**Kirolos Magdy** — Data Engineer · Analytics Engineer · Data Analyst — Alexandria, Egypt

[kirolosmagdy242@gmail.com](mailto:kirolosmagdy242@gmail.com) · [+20 120 766 7431](tel:+201207667431) · [LinkedIn](https://linkedin.com/in/kirolos-magdy1) · [GitHub](https://github.com/kirlosmagdy) · [Live portfolio](https://kirolosmagdy.vercel.app/)

Open to full-time **Data Engineer / Analytics Engineer / Data Analyst** roles and freelance data work.

---

<div align="center"><sub>Designed and built by Kirolos Magdy · hand-written HTML, CSS and JavaScript · no template</sub></div>
