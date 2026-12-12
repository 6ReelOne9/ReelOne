# ReelOne — personal open-source portfolio

A dependency-free static website. No build step, server, API keys, analytics, external fonts or paid service required. The only browser storage is the selected color theme.

## Preview
Open `index.html` in any modern browser. Navigation, project search, category filters and light/dark mode work locally. All site content and styling are contained in this file.

## Personalize before publishing
Open `index.html` in a text editor and search for `EDIT YOUR WEBSITE HERE`. Change the `SITE` object:

- `brand`, `name`, `firstName`, `intro`, and `bio` — your identity and text.
- `logo` — the starter logo is an R monogram. To replace it, create an `assets` folder, place your actual logo in it and set `logo: 'assets/logo.png'`. The favicon is a separate inline SVG at the top of the HTML file; replace that link if desired.
- `email` — optional public email. Leave blank if you prefer not to publish one.
- `socials` — enter real profile URLs and optional handles. Empty URLs are deliberately non-clickable; remove entries you do not want displayed.
- `projects` — replace example entries. Set `example: false` for real projects. `featured: true` adds a card to the home page (up to three). Add source, releases, docs and website URLs as available. Empty links are automatically omitted. Categories and search update automatically.

Example project object (replace all example text/URLs with actual project information):

```js
{ name: 'My project', description: 'What it does', category: 'Utilities',
  tags: ['Python', 'CLI'], featured: true, example: false,
  source: '', releases: '', docs: '', website: '' }
```

## Publish on GitHub Pages (free public repository)
1. Sign in at https://github.com/ or register at https://github.com/signup.
2. Create a **public** repository at https://github.com/new named exactly `YOUR-GITHUB-USERNAME.github.io` (replace the placeholder with your actual username).
3. Upload `index.html` and `.nojekyll` from this package to the repository root. Upload `assets/` too if you add your own logo. README is optional. Commit to `main`.
4. Open the repository's Settings → Pages. Under Build and deployment select Deploy from a branch, `main` and `/ (root)`. Save.
5. Once GitHub reports deployment complete, visit `https://YOUR-GITHUB-USERNAME.github.io/`. The site runs on GitHub's servers, not your laptop.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Optional developer subdomain
Apply for an available name (e.g. `reelone.is-a.dev`) at https://github.com/is-a-dev/register. Follow their current DNS and verification documentation at https://docs.is-a.dev/. Only configure GitHub Pages' Custom domain once following the provider's verified ownership/DNS setup; do not assume a domain is approved. Enable Enforce HTTPS when GitHub makes it available. The free GitHub Pages address is sufficient to start. Free tiers and community subdomains are subject to provider policies and availability.

## Maintenance and privacy
- Update the HTML via GitHub and commit changes; Pages redeploys the site.
- Never place passwords, tokens, private email addresses or secrets in a public repository or website.
- Contact uses a mailto link, not a server-side form. No user accounts or database are included.
- Example projects and missing social links are explicitly labeled. Replace or remove them before announcing the site.
- No software license has been chosen on your behalf. To grant others open-source reuse rights, choose a license appropriate for your website code and each project; see https://choosealicense.com/.
