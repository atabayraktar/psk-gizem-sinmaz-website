# Psk. Gizem Sınmaz

Website for Gizem Sınmaz, a clinical psychologist in Çanakkale, Turkey, offering in-person and online therapy.

**Live:** https://pskgizemsinmaz.com

## What's in it

- Calm, soft design aimed at making a first contact feel easy
- Services, work areas (anxiety, depression, trauma, relationships, self-esteem) and therapy formats
- Session details for in-person and online appointments
- About section, FAQ and contact
- Blog with posts stored in one JSON file (`src/data/blogs.json`)
- Floating contact buttons and smooth scrolling
- SEO: meta tags, Open Graph and structured data

## Tech stack

| | |
|---|---|
| Framework | Next.js 14 (Pages Router), React 18 |
| Styling | Sass (SCSS) |
| Scrolling | Lenis |
| Hosting | Firebase Hosting (static export) |
| Tooling | Claude Code |

## Running it

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # static output: out/
firebase deploy
```

Pages live in `src/pages/`, sections in `src/components/`, blog posts in `src/data/blogs.json`.
