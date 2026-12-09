# Personal website

A small personal website that fits in **one file**. Open `index.html` in any browser and it works — no build step, no dependencies, no trackers.

## What's on the page

| Part | What it does |
|---|---|
| Header | Your name on the left, links to About / Work / Contact on the right, plus a light–dark button |
| Hero | Big headline with a coloured gradient on part of the text, one paragraph about you, two buttons |
| About | Two short paragraphs |
| Work | Three cards — each one links to a project |
| Contact | An email link plus pill-shaped links (GitHub, etc.) |
| Footer | Copyright year (filled in automatically) |

The theme button remembers the choice. If you never touch it, the page follows your computer's light or dark setting.

## How to change it

Everything is in `index.html`. Search for these placeholders and replace the text between the tags:

- `Your Name` — appears in 3 places (header, About, footer)
- the `<h1>` headline and the paragraph under it
- the three cards — change the small label, the title and the description
- `you@example.com` — your real email (2 places)

Keep the tags (`<p>`, `<h3>`, …) and only change the words inside them.

## Colour

Near the top of the file, in the `:root` block:

- `--bg` background, `--bg-soft` card background, `--ink` text
- `--accent` the blue used for buttons and links

Change one value and the whole page follows. Use any hex colour, e.g. `#e8590c`.

## Status

Published but not wanted — placeholder content, kept as a starting point.

- Repo: https://github.com/go2devink-web/personal-website
- Live: https://personal-website.smashy-karts.workers.dev

## Deploying again

```powershell
wrangler deploy
```

The site files live in `public/`. `wrangler.jsonc` tells Cloudflare to serve that folder as a static site.
