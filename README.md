# Durba Biswas — Portfolio

A personal portfolio site for Durba Biswas, Full-Stack Developer (Bangalore, India).

🌐 **Live:** https://portfolio-tan-xi-26.vercel.app/

## Tech

- Single-file static site (`index.html`) — HTML, CSS, vanilla JavaScript
- Google Fonts: Playfair Display, Inter, JetBrains Mono
- Font Awesome icons
- SVG cover art, no build step

## Project structure

```
.
├── index.html                # the portfolio site
├── assets/
│   └── avatar.png            # profile portrait
├── covers/
│   ├── ats-resume-tailor.svg
│   ├── meal-magic.svg
│   ├── payment-gateway.svg
│   └── ai-resume-analyzer.svg
├── certs/                    # certificate images
└── screenshots/              # per-project screenshots
    ├── ats-resume-tailor/
    ├── meal-magic/
    ├── payment-gateway/
    └── ai-resume-analyzer/
```

## Running locally

It's a static site — just open `index.html` in your browser. Or serve with any static server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy

The site is fully static, so any static host works:

- **Vercel** — connect this repo, no build settings needed
- **Netlify** — drop the folder in, or connect via Git
- **GitHub Pages** — enable in repo settings → Pages → main branch

## Contact

- LinkedIn — [linkedin.com/in/durba-biswas-db](https://www.linkedin.com/in/durba-biswas-db)
- GitHub — [github.com/Durba-Biswas-DB](https://github.com/Durba-Biswas-DB)
- Email — durba.biswas24@gmail.com
