# Handover To USA Team

## Project Summary

This folder contains the CBX Temperature Controlled Solutions India website as a static, production-ready HTML handoff.

The site has four standalone pages:

- `index.html`
- `solutions.html`
- `industries.html`
- `faqs.html`

Each file includes its own embedded CSS and JavaScript. There is no shared asset pipeline or framework setup at this stage.

## Current Technical Setup

- Static HTML only
- Inline CSS in `<style>` tags
- Inline JavaScript in `<script>` tags
- Google Fonts loaded from Google CDN
- Logo embedded directly into HTML as a base64 image
- Pages can be opened directly from disk or served with any static web server

## Build Status

There is currently no `package.json` and no npm-based build pipeline. The site is intended to run as static files.

If the USA team wants a formal build/deploy workflow later, recommended options are:

- Keep as static HTML and deploy directly to GitHub Pages, Netlify, Vercel, or any static host.
- Add a lightweight build tool only if reusable components or asset optimization become necessary.

## Recommended GitHub Backup Steps

1. Initialize a Git repository if one does not already exist.
2. Add all website and documentation files.
3. Commit the backup.
4. Push to a private or public GitHub repository as appropriate.

## Do Not Lose

The core website files are:

- `index.html`
- `solutions.html`
- `industries.html`
- `faqs.html`

The support files added for handover are:

- `.gitignore`
- `README.md`
- `HANDOVER_TO_USA_TEAM.md`

## Local Preview

From the project folder:

```bash
python -m http.server 8765
```

Open:

```text
http://127.0.0.1:8765/index.html
```

## Notes For Future Edits

- Avoid changing UI, layout, colors, or content without CBX approval.
- If converting to a framework, preserve the current visual design first.
- Keep monitoring positioned as a built-in feature, not as a separate product.
