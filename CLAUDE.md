# CLAUDE.md

This file gives Claude Code (claude.ai/code) guidance for working in this repository.

## What this is

A personal CV (curriculum vitae) for Cyrille TOUMI TCHATCHOUANG, written as static HTML. There is no JavaScript, no framework and no test suite. Content is written in French.

## Layout

- `src/index.html` is the **main, current CV**. It is styled with Tailwind CSS utility classes and laid out as a single A4 page (`.a4-format` = 210mm × 297mm, defined in `src/style/style.css`), meant to be printed or saved as PDF from the browser. Sections: header, Contacts, Langues, Profil, Formations, Expériences Professionnelles, Compétences, Projets Personnels, Centre d'intérêt. Recent commits edit this file.
- `src/style/input.css` holds the Tailwind entry point (only the three `@tailwind` directives).
- `src/style/style.css` contains hand-written CSS loaded alongside Tailwind: the A4 page box, the Nunito font, and a few color notes.
- `dist/output.css` is the **compiled Tailwind output and is committed**. Rebuild it after adding or changing Tailwind classes in `src/`, and commit it together with the HTML change.
- `src/cv/` holds an **older, standalone CV variant** (`index.html` + plain `style.css`, two-column grid, Font Awesome 4 icons, Poppins font). It does not use Tailwind. Its content (phone numbers, title, experience) differs from and lags behind `src/index.html`. Only edit it if the user asks.
- `src/img/avatar.png` and `src/cv/avatar.png` are profile pictures.

## Commands

```bash
npm install
# Rebuild Tailwind CSS (scans ./src/**/*.{html,js} per tailwind.config.js)
npx tailwindcss build src/style/input.css -o dist/output.css          # one-off
npx tailwindcss build src/style/input.css -o dist/output.css --watch  # while editing
```

To preview, serve the **repository root** with a static server (for example VS Code Live Server or `npx serve .`) and open `/src/index.html`. `src/index.html` loads the stylesheet with the absolute path `/dist/output.css`, so opening the file directly (`file://`) or serving from `src/` leaves the page without Tailwind styles.

## Dependencies

- `tailwindcss` ^3.3.2 (dev) is the only build tool.
- `@mdi/font` is listed in `package.json`, but the page actually loads Material Design Icons (`mdi mdi-*` classes) from the jsDelivr CDN. Google Fonts (Nunito) also comes from a CDN.

## Gotchas

- `README.md` is partly outdated: it mentions `src/data.js`, `src/App.js` and `src/styles.css`, none of which exist. Trust this file and the actual tree.
- Content must fit on one A4 page. When adding content to `src/index.html`, check that it doesn't overflow the fixed 297mm height.
- Commit messages in this repo are written in French.
