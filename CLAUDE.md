# webpage: instructions for Claude

This repository is a static website published with GitHub Pages straight from the `main` branch.
Whatever is on `main` is live on the public internet about a minute after it's pushed. The repository itself is public too.

## Where pages appear

- If a file called `CNAME` exists, the site is at `https://<the domain in that file>/`.
- Otherwise it is at `https://clubshed.github.io/webpage/`.

A file's path is its address: `events/agm.html` is `<site>/events/agm.html`, and `events/index.html` is `<site>/events/`.

## How to publish

1. `git pull` first.
2. Put each page or small site in its own folder named after it in lower-case with hyphens (e.g. `agm-2027/index.html`), unless the person asks for a different place. Keep its images, CSS and JS inside that folder.
3. Use relative links only (`img/logo.png`, `../index.html`). Never start a link with `/`: on `clubshed.github.io/webpage/` that points outside the site.
4. Commit with a short plain message and push straight to `main`. No branch or pull request is needed.
5. Tell the person the full address of each new or changed page, and that it goes live in about a minute.

## Rules

- **Never publish real people's details**: no member or player names, emails, phone numbers, dates of birth, addresses, payment amounts, injuries, or anything copied from the ClubShed app or a data export. If the content has any, stop and tell the person.
- No passwords, API keys, tokens or private links.
- Never delete or edit `CNAME` or `.nojekyll`.
- Don't delete or overwrite someone else's page without the person saying so.
- Keep files reasonably small (compress large images; no videos over 50 MB).
