# synergee.dev

The SynergEE, LLC company website, published with GitHub Pages.

## Layout

- `index.html`: the home page: capabilities, apps, projects and contact
- `<app-name>/index.html`: an app's own page (for example `signal-sleuth/`)
- `<app-name>/privacy/index.html`: that app's privacy policy, the link to give its app store
- `assets/`: shared styles and images
- `CNAME`: tells GitHub Pages to serve the site at synergee.dev

## Editing the home page

- Capabilities: each area is a `<div class="tile">` block in `index.html`. Edit the heading and sentence, or copy a block to add an area.
- Contact: change the email address in the Contact section and the app pages if you add another forwarding address, such as `info@synergee.dev`.

## Adding an app

1. Copy the `signal-sleuth` folder and rename the copy after the new app, in lowercase with hyphens (for example `field-notes`).
2. Edit the new folder's `index.html` and `privacy/index.html` for the new app.
3. Put its icon and screenshots in `assets/`.
4. In the home page `index.html`, copy the Signal Sleuth card and change it for the new app.
5. Commit. The site updates within a minute or two.

The new app's privacy policy link will be `https://synergee.dev/<app-name>/privacy/`.
