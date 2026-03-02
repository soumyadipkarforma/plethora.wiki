# 🚀 Deployment

> How Plethora is built, deployed, and served.

---

## Branch Structure

```
soumyadipkarforma/plethora
├── main              → Python CLI scripts + shell wrappers
├── pypi-package      → Pip-installable Python library
├── website           → React web app (GitHub Pages source)
└── website-beta      → React web app + AI Chat
```

Each branch is **fully independent** — no shared files between branches.

---

## GitHub Pages

The web app is deployed via **GitHub Pages** from the `website` branch.

### Setup

1. Repository Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: `website` / `docs` folder

### URLs

| Site | URL | Source |
|------|-----|--------|
| Main | `soumyadipkarforma.github.io/plethora/` | `website:docs/` |
| Beta | `soumyadipkarforma.github.io/plethora/beta/` | `website:docs/beta/` |

### Build & Deploy (Main Site)

```bash
git checkout website
npm run build                    # Vite builds to dist/
# Preserve beta directory
cp -r docs/beta ~/beta-backup
rm -rf docs
cp -r dist docs
cp -r ~/beta-backup docs/beta
rm -rf ~/beta-backup
git add -A && git commit -m "Deploy" && git push
```

### Build & Deploy (Beta Site)

```bash
# 1. Build on website-beta branch
git checkout website-beta
npm run build
rm -rf docs && cp -r dist docs
git add -A && git commit -m "Build" && git push

# 2. Sync to website branch
git checkout website
# Copy beta build files
git checkout website-beta -- docs/
# This brings beta's docs/ — rename/move as needed
# Or use: extract files from website-beta
mkdir -p docs/beta
for f in $(git ls-tree -r --name-only website-beta docs/); do
  mkdir -p "$(dirname "docs/beta/${f#docs/}")"
  git show "website-beta:$f" > "docs/beta/${f#docs/}"
done
git add docs/beta && git commit -m "Sync beta" && git push
```

---

## Vite Configuration

### Main Site (`website` branch)

```javascript
// vite.config.js
export default defineConfig({
  plugins: [react()],
  base: '/plethora/',
})
```

### Beta Site (`website-beta` branch)

```javascript
// vite.config.js
export default defineConfig({
  plugins: [react()],
  base: '/plethora/beta/',
})
```

---

## Puter.js Integration

Both web branches load Puter.js for CORS-free fetching:

```html
<!-- index.html -->
<script src="https://js.puter.com/v2/"></script>
<script type="module" src="/src/main.jsx"></script>
```

The `website-beta` branch additionally uses `puter.ai.chat()` for the AI chat feature.

---

## PyPI Package

### Build

```bash
git checkout pypi-package
pip install build
python -m build
```

### Publish

```bash
pip install twine
twine upload dist/*
```

### GitHub Actions (Automated)

The `main` branch contains a GitHub Actions workflow that builds and publishes the PyPI package when triggered:

```yaml
# .github/workflows/pypi-publish.yml
# Builds from pypi-package branch
# Publishes to PyPI using trusted publishers
```

---

## Building from Source

### Prerequisites

- Node.js 18+ and npm (for web branches)
- Python 3.10+ and pip (for CLI / PyPI branches)

### Web App

```bash
git clone https://github.com/soumyadipkarforma/plethora.git
cd plethora
git checkout website  # or website-beta
npm install
npm run dev           # Development server at localhost:5173
npm run build         # Production build to dist/
```

### CLI Tool

```bash
git clone https://github.com/soumyadipkarforma/plethora.git
cd plethora
git checkout main
pip install requests beautifulsoup4 fpdf2 rich
python scrape.py "test query" --level low
```

### PyPI Package (Local)

```bash
git clone https://github.com/soumyadipkarforma/plethora.git
cd plethora
git checkout pypi-package
pip install -e .       # Install in editable mode
plethora "test query"  # Use the CLI entry point
```
