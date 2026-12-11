# Vignesh S — Developer Portfolio

A responsive, recruiter-focused portfolio built with React, Vite, modern CSS and Lucide icons. No backend or API keys are required.

## Local development

Requires Node.js 22 and npm.

```powershell
cd D:\JavaFullStack\Projects\vignesh-portfolio
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

```powershell
npm run lint
npm run build
npm run preview
```

## Content and assets

- `src/App.jsx`: profile, project data, skills and reusable components. `src/main.jsx` mounts the app.
- `src/styles.css`: responsive layout, dark theme and reduced-motion support.
- `public/favicon.svg`: personal branding icon.
- The reviewed privacy-friendly resume is included at **`public/resume.pdf`**; it contains no personal phone number. The download action is enabled only when the server returns a PDF content type; the Vite HTML fallback does not enable it. Never commit a fabricated resume.
- Six genuine application screenshots are stored in `public/images/projects/`, with aspect-preserving previews and a native modal gallery (Escape closes; focus returns to the opener). Sources: [Phoenix gallery](https://github.com/Vickeyclassic/phoenix-gym-business/blob/main/docs/screenshots/README.md) and [StockFlow gallery](https://github.com/Vickeyclassic/stockflow/blob/main/docs/screenshots/README.md). Both document synthetic records from isolated test databases. Images were visually reviewed: no real contact details or credentials are displayed. Source PNGs are already compact (22–103 KB each); a JPEG quality-85 comparison produced larger files, so the smaller originals were retained without degrading text. Lazy loading and explicit dimensions reduce loading cost and layout movement.
- Google Fonts supplies DM Sans and Manrope with local system fallbacks. The site remains usable without font network access.

## Deployment to Vercel

Import this folder as its own project, select the Vite preset, use `npm run build` and output directory `dist`. No environment variables or SPA rewrite rules are needed: navigation uses page anchors. Alternatively, upload the production output to a static host. Deployment has not been performed.

After choosing a production domain, add a canonical URL and `og:url` to `index.html`; add `og:image` only after supplying a real social preview asset. Current metadata includes a title, description, locale and Open Graph title/description/type.

## Accessibility and behavior

Semantic landmarks, skip navigation, keyboard focus styles, native expandable project details, accessible mobile navigation with Escape dismissal, section tracking, reduced-motion support, email/social links and dynamic copyright year. No tracking, contact backend, phone number, private repositories, invented professional experience or fake metrics.


The display name is **Vignesh S** throughout; S is the surname initial. The design retains its code illustration and dark theme, with larger text, clearer badges, tighter spacing and sticky-header anchor offsets.

Release settings and approval-gated GitHub/Vercel instructions: [DEPLOYMENT.md](DEPLOYMENT.md).
