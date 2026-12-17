# webpage

Static pages for ClubShed, published with GitHub Pages straight from the `main` branch.

## Publishing a page

1. Add or edit a file on `main`, either on github.com (**Add file › Upload files**) or with git.
2. Wait about a minute. The site rebuilds by itself.
3. A file's path is its address:
   - `index.html` → `https://clubshed.github.io/webpage/`
   - `events/agm.html` → `https://clubshed.github.io/webpage/events/agm.html`
   - `events/index.html` → `https://clubshed.github.io/webpage/events/`

Link between pages with relative paths (`events/agm.html`, `../index.html`, `img/logo.png`), not paths that start with `/`.
The site lives under `/webpage/`, so a leading `/` points at the wrong place.

## Rules

- **Everything published here is public**, and so is anything in this repository once it's public.
- No real people's details: no member names, emails, phone numbers, dates of birth, payments or injuries, and nothing copied out of the ClubShed app or a data export.
- No passwords, API keys or tokens.
