# How to publish this portfolio on GitHub (+ optional GitHub Pages)

## A. Put it on GitHub (5 minutes)

From a terminal, inside this `marketing-ops-portfolio` folder:

```bash
cd "ruta/a/marketing-ops-portfolio"
git init
git add .
git commit -m "Marketing Operations & RevOps portfolio"
git branch -M main
```

Create an empty **public** repo at https://github.com/new named `marketing-ops-portfolio`
(no README). Then connect and push:

```bash
git remote add origin https://github.com/migueccubillos/marketing-ops-portfolio.git
git push -u origin main
```

> Tip: with GitHub CLI it's one command —
> `gh repo create marketing-ops-portfolio --public --source=. --remote=origin --push`

Your portfolio is now live at:
`https://github.com/migueccubillos/marketing-ops-portfolio`
(GitHub renders the README and the Mermaid diagrams automatically.)

## B. Optional — a clean link with GitHub Pages

This gives you a website URL like `https://migueccubillos.github.io/marketing-ops-portfolio/`
that's nicer to paste into application forms.

1. In your repo: **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)**. Save.
4. Wait ~1 minute, then refresh — the public URL appears at the top of the Pages settings.

The included `_config.yml` applies a clean theme and is configured so **Mermaid diagrams render on
GitHub Pages too** (each case study loads Mermaid from a CDN). GitHub Pages uses `README.md` as the home page.

> How it works: `_config.yml` disables Rouge syntax-highlighting so the diagram source stays readable,
> and a small `<script>` at the bottom of each case study converts ```mermaid blocks into rendered
> diagrams. On the normal GitHub repo view the script is ignored and Mermaid renders natively — so
> **both the repo link and the Pages link show the diagrams.**

## C. Where to use the link

- LinkedIn → Featured + Contact info (website).
- CV header (replace/append next to clarovisa.eu).
- Application forms asking for "portfolio / personal website."
- Outreach messages to hiring managers.

## Before you publish — quick checklist

- [ ] Company names are filled in (Granatum Bioworks / CAYAM NGO). If you'd rather keep an employer
      anonymous publicly, swap the name back to a generic descriptor (e.g., "a B2B company").
- [ ] Re-read each result line — all metrics are yours; confirm they read the way you want.
- [ ] Optional: add 1–2 screenshots (dashboards, anonymized) to an `assets/` folder for visual proof.
