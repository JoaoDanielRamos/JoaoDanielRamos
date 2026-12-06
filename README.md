# GitHub profile README: orbit banner (short design)

Date: 2026-12-05. Repo: JoaoDanielRamos/JoaoDanielRamos.

## Why
The README is from 2022: a badge wall with old tools, broken Adobe logos and no word on what João does now.
He wants it to look cool to professionals while showing his taste: minimal, effective UI.

## What
The README holds one thing: an animated banner. Nothing else.

- Left: "João Ramos" in Geist (semibold, tight), under it "FULL-STACK WEB DEVELOPER · VANCOUVER" in Geist Mono, small caps, spaced.
- Right: his stack orbiting a small glowing dot on three rings, each logo in its brand colour, kept upright as the rings turn:
  - inner ring, design: Figma, Illustrator, Photoshop, InDesign
  - middle ring, back end and data: Node.js, Python, SQL, MongoDB, Supabase
  - outer ring, front end: React, Next.js, TypeScript, JavaScript, Tailwind, CSS, Sass
- No background: it sits on whatever GitHub theme the visitor uses (his own is a dimmed dark, #1e242a).
- Not wanted: Guidebellum's colours or fonts, Inter-style "AI" fonts, a tagline, a text section or links below the banner.

## Approaches
- **Animated SVG (chosen, the only good fit):** text turned into outlines and logo shapes drawn in, so nothing loads from outside; crisp, small, CSS animation inside the file.
- GIF or video: blurry, several MB, visible loop jump. Dropped.
- SVG that loads fonts or logos from outside: GitHub's image proxy blocks them; that is why the Adobe badges broke. Dropped.

## My calls (for João to check)
- Two files, `assets/banner-dark.svg` and `assets/banner-light.svg`, picked by `<picture>` with `prefers-color-scheme`. The light one uses dark text and fainter rings; Next.js turns black.
- Ring speeds 38 s / 56 s / 80 s; animation is turned off for visitors who ask for reduced motion.
- The banner links to joaoramos.com.
- Logos from the Simple Icons set; Illustrator, Photoshop and InDesign drawn as "Ai / Ps / Id" tiles; SQL as a plain database icon.
- The script that makes the SVGs stays on his machine, outside the repo. Only the two SVGs and the README are committed.
- Nothing is committed or pushed without his yes.

## Left to the builder
Exact sizes and spacing (around 850 × 280, the width of the README box), how to outline the text, starting angles of the logos.
