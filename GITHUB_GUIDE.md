# Pushing This to GitHub

Only text files go here — `DESIGN_BRAIN.md`, the roadmap, templates, n8n workflow exports. Keep actual design images in Google Drive; GitHub isn't meant for large binary/image storage and your work may be sensitive.

## One-Time Setup

1. Create a new repo on github.com (e.g. `design-brain-system`) — don't initialize with a README, you already have files
2. On your machine, open a terminal in this folder
3. Run:

```
git init
git add .
git commit -m "Initial design brain system"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/design-brain-system.git
git push -u origin main
```

## Going Forward (every time DESIGN_BRAIN.md changes)

```
git add DESIGN_BRAIN.md
git commit -m "Update rules: add clutter rule from log pattern"
git push
```

## Recommended .gitignore

Create a file called `.gitignore` with this content, so you never accidentally commit images or secrets:

```
*.png
*.jpg
*.jpeg
.env
```

If you export your n8n workflow as JSON to back it up, that's safe to commit — it's just automation logic, no images inside it (unless you hardcoded a Groq key into a node, which you shouldn't — use n8n credentials/env vars instead).
