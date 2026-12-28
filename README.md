# Ayush Singh — Developer Portfolio

Personal portfolio for **Ayush Singh**, an IGNOU BCA student based in Delhi, India, exploring frontend development, Python and practical software projects.

**Live website:** https://ayush-singh-portfolio-ebon.vercel.app  
**Source code:** https://github.com/ayushsinghrajputt00-del/ayush-sing-portfolio

## Overview

This project is a responsive personal website designed to present my background, learning journey, technical interests and selected work in one place.

### Current features

- Editorial-style, responsive portfolio layout
- React component-based interface
- Custom visual transition and WebGL rendering modules
- Dark/light theme with local preference persistence
- Responsive navigation
- Contact form that prepares an email draft in the visitor's mail app
- Basic SEO metadata, sitemap and robots configuration

## Technology

| Area | Tools |
|---|---|
| UI | React 19 |
| Build tooling | Vite 7 |
| Language | JavaScript (ES modules), JSX |
| Styling | CSS |
| Visual effects | Custom WebGL / Canvas modules |
| Contact | Email client via `mailto:` |
| Deployment | Vercel |

## Run locally

**Requirements:** Node.js and npm.

```bash
git clone https://github.com/ayushsinghrajputt00-del/ayush-singh-portfolio.git
cd ayush-singh-portfolio
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

## Production build

```bash
npm run build
npm run preview
```

The production build is generated in `dist/`.

## Repository structure

```text
.
├── public/
│   ├── 404.html
│   ├── favicon.svg
│   ├── privacy.html
│   ├── robots.txt
│   ├── sitemap.xml
│   └── terms.html
├── src/
│   ├── capture/
│   ├── gl/
│   ├── ui/
│   ├── main.jsx
│   └── styles.css
├── index.html
├── package.json
└── README.md
```

## Development notes

- Keep project claims, skills and experience accurate and verifiable.
- Add new work to the portfolio only when a working demo or source repository is available.
- Do not commit API keys, passwords, private credentials, local environment files or personal data.
- Before submitting changes, run `npm run build` and review the site on mobile and desktop.

## Contact

- **Email:** ayushsinghrajput00@gmail.com
- **GitHub:** https://github.com/ayushsinghrajputt00-del
- **Instagram:** https://www.instagram.com/iiuss__/

---

Built and maintained by Ayush Singh.
