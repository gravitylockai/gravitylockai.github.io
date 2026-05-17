# Gravity Lock AI — Public Website

Single-page marketing site for **gravitylock.ai**, served from GitHub Pages.

## Contents

```
07 — Website/
├── index.html          Single-page site (no JS, no build step)
├── CNAME               Tells GitHub Pages to serve gravitylock.ai
├── assets/
│   └── logo.png        Brand logo (sourced from VDR 02M)
└── README.md           This file
```

## Deployment — one-time setup

### 1. Create the GitHub repository

The `gravitylockai` GitHub user/org already exists. Create one new repo under that account:

- **Repo name:** `gravitylockai.github.io`  *(this naming makes it a "user/org site," served at the root)*
- **Visibility:** Public
- **Initialize:** Empty (no README — we'll push our own)

### 2. Push the contents of this folder

From inside `07 — Website/`:

```bash
git init
git add .
git commit -m "Initial site: Gravity Lock AI"
git branch -M main
git remote add origin https://github.com/gravitylockai/gravitylockai.github.io.git
git push -u origin main
```

### 3. Enable GitHub Pages

In the repo on GitHub: **Settings → Pages**
- **Source:** Deploy from a branch
- **Branch:** `main`, folder `/ (root)`
- **Custom domain:** `gravitylock.ai`  *(GitHub will read the CNAME file automatically)*
- Check **Enforce HTTPS** once the certificate provisions (5–30 min after DNS resolves)

### 4. DNS — point the domains at GitHub

In **Namecheap → Domain List → gravitylock.ai → Manage → Advanced DNS**, set these records.

**Apex (gravitylock.ai → GitHub Pages):**

| Type | Host | Value           | TTL  |
| ---- | ---- | --------------- | ---- |
| A    | @    | 185.199.108.153 | Auto |
| A    | @    | 185.199.109.153 | Auto |
| A    | @    | 185.199.110.153 | Auto |
| A    | @    | 185.199.111.153 | Auto |

**www subdomain (www.gravitylock.ai → user site):**

| Type   | Host | Value                       | TTL  |
| ------ | ---- | --------------------------- | ---- |
| CNAME  | www  | `gravitylockai.github.io.`  | Auto |

**Remove** the existing Namecheap redirect record showing `gravitylock.ai → http://www.gravitylock.ai/` — it conflicts with the GitHub Pages setup and is currently a self-loop.

### 5. Mirror gravitylockai.com → gravitylock.ai

For the `.com`, the cleanest move is a 301 redirect to the canonical `.ai` domain.

**Option A (Namecheap built-in redirect, no DNS work needed):**
- Namecheap → gravitylockai.com → Manage → Redirect Domain
- Source: `gravitylockai.com`
- Destination: `https://gravitylock.ai/`
- Type: Permanent (301), Mask: off

**Option B (point .com at the same Pages site):** add the same A and CNAME records as gravitylock.ai, and add `gravitylockai.com` as an additional custom domain on the Pages settings (requires a second CNAME file or domain verification — Option A is simpler).

## Updating the site

Edit `index.html` locally, commit, push to `main`. GitHub Pages rebuilds in 30–60 seconds.

## Notes

- The CNAME file contains exactly one line: `gravitylock.ai` — do not edit through GitHub's web UI Pages settings or it will be overwritten with whatever's in the custom-domain box.
- No build tool, no JS dependencies. Pure HTML/CSS. Loads in under 50 KB.
- Logo source: `02 — Patents - Domain - Service Mark / 02M Domains_Logo_Service Mark / 3 Gravity_Lock_AI.png`
- Copy source: `00 — Executive Overview / GWT_00_03_EXE_Executive_Summary_v6_0.docx` + `GWT_00_05_EXE_Two_Page_Overview_v1_0.docx`
