# Academic Atelier — Premium Single-Page Faculty Portfolio

A polished React + Tailwind CSS + Framer Motion website for a senior faculty member. **All bracketed details are placeholders, not factual claims.** Photographs are AI-generated illustrative images, not real faculty photographs.

## Run locally

Requires Node.js 18+ and npm.

```sh
npm install
npm run dev
```

Open the localhost URL printed by Vite. Build for deployment with `npm run build` and upload the generated `dist/` to a static hosting provider such as Vercel, Netlify, or GitHub Pages (configure base path if hosting under a repository subpath).

## Customize

1. Edit `src/content.js` to replace the name, role, biography, verified milestones, subjects, projects, publications, awards, and activities.
2. Place actual authorized photographs in `public/images/` and change the references in `src/content.js` and the hero background in `src/style.css`.
3. Add only exact, verified email / LinkedIn / scholarly publication URLs. Empty values intentionally render disabled placeholders rather than fake links.
4. Adjust section ordering in `src/App.jsx`, design tokens in `tailwind.config.js`, and spacing in `src/style.css`.
5. Update the document title and meta description in `index.html`.

## Features

Responsive single-page sections, anchored navigation, mobile navigation, smooth scrolling, motion-reduced accessibility support, scroll reveal, hover affordances, animated counters measuring **site content only**, and accessible keyboard gallery navigation (Escape, arrow keys).

## Visual attribution

Visual in this file was generated with Microsoft Copilot. The supplied imagery is illustrative and must not be presented as authentic faculty documentation.

## Notes

The contact area uses a safe direct `mailto:` link when an email is supplied; it does not claim to transmit form submissions. Publication links remain inactive until verified URLs are added. Project is a template, not a published website.
