# How to get this live on GitHub (2 options)

Your repo: https://github.com/darthvremsi4-cmyk/bringingadventure2u
Custom domain: bringingadventure2u.com (already in CNAME file)

## OPTION 1 — EASIEST: Upload in your browser (no code, 60 seconds)

1. Go to https://github.com/darthvremsi4-cmyk/bringingadventure2u
2. Click the blue link that says **"uploading an existing file"** (in the Quick Setup box)
3. Drag & drop these 4 things from this folder:
   - `index.html`
   - `CNAME`
   - `README.md`
   - the whole `assets/` folder (with the 2 jpg inside)
4. Scroll down → Click green **"Commit changes"**
5. Go to **Settings → Pages** (left sidebar near bottom)
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)** → Save
6. Wait 1-2 minutes → Your site is live at darthvremsi4-cmyk.github.io/bringingadventure2u
7. In the same Pages settings, type `bringingadventure2u.com` in **Custom domain** → Save

> For the domain: Go to where you bought bringingadventure2u.com and add the IPs GitHub shows you.
> GitHub will give you 4 A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153

---

## OPTION 2 — From this workspace (if you want me to push for you)

I have everything committed locally (see `git log` below). I just need permission to push.

Create a **Temporary** Personal Access Token:
1. GitHub → Click your profile picture (top right) → **Settings**
2. Left sidebar → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
3. **Generate new token (classic)** → Note: `bringingadventure push` → Expiration: 7 days
4. Check ONLY `repo` → Generate → COPY the token (starts with `ghp_...`)

Paste that token here and I will run:
```
git push -u origin main
```
You can delete/revoke the token right after (Settings → Developer settings → Tokens).

Then I can also enable Pages for you.

---

### What's in this commit?
```
73d0325 Launch: The Shadow Maiden - Book Two - Obsidian Chronicles
 - index.html (35KB, single page site)
 - assets/book-cover.jpg + cover-banner.jpg
 - CNAME (bringingadventure2u.com)
 - README.md + .gitignore
```

### Local commands (if you downloaded the zip and want to push from your PC)
```bash
# unzip bringingadventure2u-site.zip
cd bringingadventure2u
git init -b main
git add .
git commit -m "Launch: The Shadow Maiden"
git remote add origin https://github.com/darthvremsi4-cmyk/bringingadventure2u.git
git push -u origin main
```
