# Release and deployment

Prepared destination: `Vickeyclassic/vignesh-portfolio` (public). Local branch: `main`.
Do not create the remote repository, push, or publish until the owner approves.

After approval, create an empty public GitHub repository named `vignesh-portfolio`
under `Vickeyclassic` with description "Vignesh S — Java Full Stack Developer portfolio".
Do not initialize a remote README or license. The local origin is already configured.
Then run `git push -u origin main` from this project directory using your authenticated Git client.
Do not put credentials in URLs, source files or terminal commands.

## Free-tier Vercel preparation

After explicit publishing approval:

1. Use a personal Vercel Hobby account for this personal, non-commercial portfolio.
2. Choose Add New Project and import only `Vickeyclassic/vignesh-portfolio`.
3. Set root directory to the repository root, framework to Vite, install command
   to `npm ci`, build command to `npm run build`, and output directory to `dist`.
4. No environment variables, backend, paid add-ons or purchased domain are needed.
5. Review the project settings before selecting Deploy. Use the included `vercel.app`
   address. Do not choose Pro or buy a domain.
6. Once Vercel assigns the final production URL, add that verified URL as the canonical
   link and `og:url` in `index.html`. Do not guess a domain in advance.
7. Check all page sections, six screenshots, modal keyboard controls, and `/resume.pdf`
   on the deployed site. Confirm the PDF downloads and no personal phone number appears.

Git integration can automatically deploy future pushes. Review that behavior before
connecting the repository; this preparation does not authorize future publishing.

Current metadata includes title, description, Open Graph title/description/type/locale
and favicon. Canonical URL and `og:url` depend on the assigned production domain;
no social image is advertised without a dedicated preview asset.

References: [Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite),
[Hobby plan](https://vercel.com/docs/plans/hobby).

Verified production URL: https://vignesh-portfolio-theta-red.vercel.app/ (Vercel Hobby).

