# 🤝 Contributing

> Help make Plethora better.

---

## How to Contribute

1. **Fork** the repository
2. **Clone** your fork
3. **Create a branch** for your feature or fix
4. **Make changes** and test them
5. **Submit a pull request**

## Branch Guide

| Branch | What to Contribute |
|--------|-------------------|
| `main` | CLI scripts, Python scraper, shell wrappers, setup scripts |
| `pypi-package` | Python package, pyproject.toml, library API |
| `website` | React web app, UI components, export features |
| `website-beta` | AI chat, Puter.js integration, beta features |

## Development Setup

### Web App
```bash
git checkout website  # or website-beta
npm install
npm run dev
```

### CLI
```bash
git checkout main
pip install requests beautifulsoup4 fpdf2 rich
python scrape.py "test" --level low
```

### PyPI Package
```bash
git checkout pypi-package
pip install -e .
plethora "test" --level low
```

## Guidelines

- Keep branches independent (no cross-branch file sharing)
- Add the "Plethora — made by Soumyadip Karforma" watermark to all report outputs
- Test with multiple search queries before submitting
- Follow existing code style

## Report Issues

- 🐛 [GitHub Issues](https://github.com/soumyadipkarforma/plethora/issues)
- 📧 soumyadipkarforma@gmail.com

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
