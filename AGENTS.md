---
description: Guardrails de posicionamento, design Liquid Glass, i18n e fluxo Git/PR para o portfólio b92c.github.io.
---

# Portfolio Guidelines (`b92c.github.io`)

## Identity & Positioning
- Present Brayann Barbosa as **Forward Deployed Engineer | AI Engineer** and **Tech Lead at HostGator LATAM** (7+ years of experience).
- Keep the **Apple Liquid Glass** dark aesthetic (`Plus Jakarta Sans` + `Inter`, `backdrop-filter: blur(24px)`, animated background blobs).
- Keep the full career timeline in `#experience` (all LinkedIn roles, not only the most recent two).
- In `#skills`:
  - Place **AI & Emerging Tech** (LangGraph, LangChain, agent orchestration, LLMs) as the **first column**.
  - Focus Languages on Go, Python, SQL, NoSQL, and React; Infrastructure on Docker, Kubernetes, CI/CD, AWS, GCP, and Linux.
  - **Never** re-add `Struct Alignment`.

## Single-File Architecture & i18n
- `index.html` is the single-file entry point alongside root favicon assets (`favicon.ico`, `favicon.png`, `apple-touch-icon.png`).
- Maintain section order: `#hero` -> `#about` -> `#live-projects` -> `#cases` -> `#projects` -> `#experience` -> `#skills` -> `#contact`.
- Every user-facing string in `index.html` must use `data-i18n` and stay **100% synchronized** between `pt-br` and `en` in the `translations` object.

## Git & Pull Request Workflow
- **Never commit directly to `main`.**
- Only commit, push, or open PRs when explicitly requested by the user.
- When asked to publish changes: run `git fetch origin`, branch off `origin/main`, commit cleanly, push to `origin`, and open a PR against `main` via `gh pr create`.
