# clone-thingey — your "just upload it and it's live" website host

Drop a website file in this repository and it gets published to the web
automatically. **No build step, no server to manage.** Whatever is in the repo
is what visitors see.

## Your live URL

```
https://frieshimself-cpu.github.io/clone-thingey/
```

(Give the very first deploy a minute or two after pushing.)

## How to put your website here

### Option A — straight from the GitHub website (no tools needed)

1. Open this repo on GitHub.
2. Click **Add file → Upload files** (or drag files onto the page).
3. Add your `index.html` plus any CSS / JS / images.
4. Click **Commit changes**.
5. Wait ~1 minute, then open the live URL above. Done.

Your `index.html` in the repo root is the home page. Other files sit next to it,
e.g. `about.html` is served at `.../clone-thingey/about.html`.

### Option B — with git

```bash
git clone <this-repo-url>
cd clone-thingey
# copy your website files in, then:
git add .
git commit -m "Add my site"
git push
```

## How it works

A GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) runs on every
push. It takes everything in the repo (except git/CI internals) and publishes it
to GitHub Pages exactly as-is.

## One-time setup (only if the first deploy doesn't go live)

The workflow tries to switch Pages on by itself. If your live URL still shows a
404 after the first run, enable it manually:

1. Repo **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Re-run the workflow from the **Actions** tab (or push any change).

> Note: GitHub Pages is free for **public** repositories. If this repo is
> private, you'll need a GitHub Pro/Team/Enterprise plan, or make it public.

## A couple of tips

- Use **relative** links (`styles.css`, `./img/logo.png`), **not** absolute ones
  (`/styles.css`). The site lives under the `/clone-thingey/` sub-path, so
  absolute paths break.
- Want a custom domain? Add a `CNAME` file with your domain, then point your
  DNS at GitHub Pages.
