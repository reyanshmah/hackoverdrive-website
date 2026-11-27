# HackOverdrive website

A single static page: `index.html`, `favicon.svg` and `og-image.png` (the image shown when the link is shared). No build step.

## Before you deploy: fill in two links

Search `index.html` for these and replace them:

- `FORM_URL`: your "get notified" Google Form link (2 places' worth: the red button in the hero)
- `DISCORD_URL`: your permanent Discord invite link (appears twice)

## Deploy

1. Push this folder to a new GitHub repo named `hackoverdrive-website`.
2. On vercel.com: Add New → Project → import that repo → Deploy. No settings to change.
3. Later, add your domain under the project's Settings → Domains.

Every push to GitHub redeploys the site automatically.
