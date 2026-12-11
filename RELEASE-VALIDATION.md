# Release validation — 11 December 2026

- `npm run lint`: passed without warnings or errors.
- `npm run build`: passed; Vite output is `dist`.
- Built-site preview: resume link enabled, gallery image loaded, no browser console errors or warnings.
- Desktop (1280px) and mobile (390px and 320px): no horizontal overflow. Existing design and six screenshots preserved.
- Mobile menu opens and closes after selection; anchor headings clear the sticky header.
- Both project detail panels expand. Both galleries load all three images; Next cycles images; Escape closes the native dialog and restores focus.
- Resume download completed in browser. `/resume.pdf` returns HTTP 200 with PDF MIME type; built PDF hash matches source.
- Resume: one rendered page and extracted text reviewed, no personal phone number. PDF links match portfolio contact/project destinations. Existing C2PA Content Credentials attachment retained; checked for private-project references, phone labels and private keys.
- Tracked text files scanned for common credential/token/private-key patterns, personal Indian mobile-number patterns and private-project references: no findings. Tracked image inventory contains only the six reviewed public demo screenshots. Pattern scanning is not a formal security audit.
- GitHub profile and both repositories: HTTP 200. LinkedIn URL matches supplied destination but automated requests return HTTP 403. Email uses the supplied `mailto:` address; no email was sent.
- Accessibility checks: semantic landmarks, English document language, one H1, named buttons, screenshot alt text, visible keyboard focus, native disclosure/modal keyboard behavior, skip link and reduced-motion CSS. Manual checks do not constitute a full WCAG audit.
- SEO: title, description, viewport, theme color, favicon and Open Graph title/description/type/locale present. Canonical and `og:url` await the actual production domain; no domain was invented.
- `.gitignore` excludes dependencies, build output, environment files, Vercel state, logs, keys and temporary review files. The locked original `public/portfolio resume.pdf` is excluded; the identical release copy is `public/resume.pdf`. `.vercelignore` also excludes the original for direct CLI uploads.
- Vercel build settings and free Hobby deployment instructions are in `vercel.json` and `DEPLOYMENT.md`.
- Remote target configured locally: `https://github.com/Vickeyclassic/vignesh-portfolio.git`. Public lookup returned 404; remote creation, push and publishing await approval.
