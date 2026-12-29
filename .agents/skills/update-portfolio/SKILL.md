---
name: update-portfolio
description: >-
  Use this skill when updating Brayann Barbosa's portfolio (index.html) to add,
  feature, reorder, or remove live apps, websites, open-source projects, or
  favicon assets, verify pt-br/en i18n parity, and open a PR against main.
---

# Update Portfolio Workflow

## 1. Sync with `main`
Before editing or creating a release branch:
```bash
git fetch origin
git checkout -b <feat-or-chore/short-slug> origin/main
```

## 2. Edit `index.html`
- **Featured / Live Products (`#live-projects`)**:
  - Featured spotlight uses `.live-featured-card` at the top of `#live-projects`.
  - Group remaining items into **Apps** first, then **Sites**.
- **Open Source (`#projects`)**:
  - Keep cards aligned with live GitHub repositories and concise architectural impact.
- **Bilingual Dictionaries (`translations`)**:
  - Add or update matching keys in **both** `pt-br` and `en` objects.
  - Remove obsolete keys from both dictionaries when removing an item.

## 3. Verify `data-i18n` Parity & Links
Run a quick Python check before committing:
```bash
python3 -c '
import re
html = open("index.html", encoding="utf-8").read()
keys = set(re.findall(r"data-i18n=\"([^\"]+)\"", html))
pt_block = re.search(r"\"pt-br\":\s*\{(.*?)\n\s*\},", html, re.S).group(1)
en_block = re.search(r"\"en\":\s*\{(.*?)\n\s*\}\s*\};", html, re.S).group(1)
pt_keys = set(re.findall(r"\"([^\"]+)\"\s*:", pt_block))
en_keys = set(re.findall(r"\"([^\"]+)\"\s*:", en_block))
missing_pt = keys - pt_keys
missing_en = keys - en_keys
assert not missing_pt and not missing_en, f"Missing: pt={missing_pt}, en={missing_en}"
print(f"OK: {len(keys)} i18n keys verified across pt-br and en")
'
```

## 4. Commit & Open PR (when requested)
- Stage changes, commit with a conventional message (`feat:` / `chore:` / `fix:`), push the branch, and open a PR targeting `main`:
```bash
gh pr create --base main --head <branch> --title "<title>" --body "<summary>"
```
