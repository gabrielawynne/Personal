<div align="center">

<img src="logo.svg" alt="Personal Website logo" width="150">

# Personal Website

The source of **[gabrielwynne.com](https://gabrielwynne.com)**: portfolio, resume and contact, with a browser-based admin page that edits the site through the GitHub API.

[**System design**](DESIGN.md) · [Pages](#pages) · [Editing the portfolio](#editing-the-portfolio) · [Running locally](#running-locally)

</div>

## Pages

| Page | What's on it |
|---|---|
| `index.html` | Home |
| `portfolio.html` | Project cards from `js/projects.json`, filterable by tag |
| `resume.html` | Resume |
| `contact.html` | Contact |
| `admin.html` | Add, edit and delete portfolio projects (needs a GitHub token) |

Light and dark mode are built in and remembered per browser.

## Editing the portfolio

1. Open `/admin.html` on the live site.
2. Paste a GitHub personal access token with write access to this repo's contents (a fine-grained token limited to this repo is best). It's stored only in that browser.
3. Add or edit projects; pictures can be cropped in the page before upload.

Each save is a commit to this repo, and GitHub Pages republishes the site.

## Running locally

Any static file server works:

```bash
python -m http.server 8000
```

Or with the webpack dev server: `npm install`, then `npm start`.

<sub>Logo: ASCII art drawn in code.</sub>
