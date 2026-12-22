# Personal Website: System Design

How gabrielwynne.com works and why it's built this way.

## The problem

A portfolio site that:

- costs nothing to host and is fast everywhere,
- is easy to update **from any browser** (add a project, swap a picture) without opening an editor or running a build,
- works on phones and has a dark mode.

## Architecture

```
GitHub repo (master) ──GitHub Pages──> gabrielwynne.com   (CNAME)
   │
   ├─ index / portfolio / resume / contact .html     static pages
   ├─ css/style.css                                    one stylesheet, light + dark
   ├─ js/main.js                                       header, menu, dark mode, portfolio grid
   ├─ js/projects.json   ◄── the portfolio's data
   ├─ img/                ◄── project pictures
   └─ admin.html  ── GitHub REST API (your token) ──► edits projects.json and img/ in the repo
```

## Decisions

### Static pages on GitHub Pages

No server, no database, nothing to patch. The site is plain HTML/CSS/JS, so every page is a file and loads fast. Webpack (`npm start` / `npm run build`) is available from the HTML5 Boilerplate starter, but the deployed site doesn't need a build step.

### Portfolio data in one JSON file

`portfolio.html` fetches `js/projects.json` and renders a card per project (title, description, tags, image, GitHub link). Tag **filter buttons** are generated from the union of all tags, so adding a tag to a project adds a filter with no code change.

**Why JSON instead of writing the cards in HTML:** the data has one place to live, and both the public page and the admin page read the same file.

### The admin page: the repo is the database

`admin.html` is a tiny CMS that edits the site **through the GitHub Contents API**:

1. You paste a GitHub personal access token once; it's kept in `localStorage` on that browser only.
2. It `GET`s `js/projects.json` (content + its `sha`).
3. Add/edit/delete a project in a form, then it `PUT`s the new JSON back, base64-encoded, with the old `sha`. The API rejects the write if the file changed since it was read, so two edits can't silently overwrite each other.
4. Images go through an in-browser **crop tool** (drag a selection, resize handles), are drawn to a `<canvas>`, exported as JPEG (quality 0.92), and uploaded to `img/` with a timestamped name.

Every save is a **git commit**, so the site's full edit history and undo come for free, and GitHub Pages redeploys on its own.

**Why this instead of a hosted CMS:** no account, no server, no monthly cost, and nothing extra that can go down. The security boundary is the token: whoever has a token with write access to the repo can edit the site, and nobody else can, even though `admin.html` itself is public.

### Header and dark mode

- The header is a floating rounded bar over the hero on wide screens and **expands to full width** once you scroll (or on narrow screens), by toggling width and border radius on `scroll`/`resize`.
- Dark mode is a class on `<html>`, saved in `localStorage`. A small inline script in `<head>` applies it **before first paint**, so there's no white flash, and a `preload` class blocks CSS transitions until two animation frames have passed so the page doesn't animate into its initial state.
- A `storage` event listener keeps dark mode in sync across open tabs.

## Tradeoffs

- **The token lives in the browser.** Fine on your own machine; use a fine-grained token limited to this one repo's contents.
- **Each admin save is a full-file rewrite** of `projects.json`. Fine for a handful of projects.
- **No server-side rendering:** the portfolio cards appear after the JSON loads, and search engines that don't run JavaScript see an empty grid.

## Concepts to study

- **Static hosting** and custom domains (CNAME, DNS).
- **REST APIs:** the GitHub Contents API, base64 file bodies, optimistic concurrency with `sha`.
- **Client-side image processing** with `<canvas>` and `toBlob`.
- **Avoiding flash of unstyled/incorrect theme** (inline head scripts, preload classes).
- **Progressive enhancement** and what JS-rendered content costs for SEO.
