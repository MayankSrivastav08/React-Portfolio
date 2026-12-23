# Mayank Srivastav — Portfolio

A responsive React portfolio for Mayank Srivastav, an aspiring software developer and B.Sc. Computer Science student.

## Features

- About, selected projects, skills, resume request, and contact sections
- Responsive layouts for mobile, tablet, and desktop
- Projects and social profiles link to their public destinations
- Below-the-fold portfolio sections are loaded with `React.lazy` and `Suspense`
- Production assets are bundled and minified by Vite
- Reduced-motion support and semantic navigation landmarks

## Run locally

Requires Node.js 18 or newer.

```bash
npm install
npm run dev
```

## Production build and preview

```bash
npm run build
npm run preview
```

Vite writes the optimized static site to `dist/`. The preview server serves that production output locally so you can check navigation, external links, and responsive layouts before publishing.

## Deploy to Vercel

The Vercel defaults for Vite match this project. After pushing it to GitHub:

1. In Vercel, choose **Add New → Project** and import this GitHub repository.
2. Select the Vite framework preset. Use `npm run build` as the build command and `dist` as the output directory.
3. Deploy. Vercel will provide an HTTPS URL and create deployments from later Git pushes.
4. To use a custom domain, open the project's **Settings → Domains**, follow the DNS instructions, and let Vercel provision SSL after verification.

## Content and publishing notes

- The resume is not included yet; the Resume section offers an email request link until a public resume file is supplied.
- The project source links currently point to Mayank's portfolio and Library Management System.
- Cross-browser and device checks should be run on the final deployed URL (for example, current Chrome, Firefox, Safari, and Edge, plus a narrow mobile viewport).
