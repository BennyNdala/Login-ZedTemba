# Copilot instructions — Login repository

Purpose
- This repository currently contains a single file: `login.html` (empty). The goal of this guidance is to help AI coding agents become productive quickly: identify the repository shape, ask clarifying questions, and make small, safe changes by default.

Big picture
- Repo shape: single-file static site (HTML). No detected build/test system or dependencies.
- Intent inference: filename `login.html` implies a login UI; do not assume backend or authentication service exists unless you find code/config that indicates one.

What to do first (high-value, low-risk)
- If `login.html` is empty: ask the repo owner what they want (UI only, static mock, or integrated auth). Do not push a full auth flow without confirmation.
- Suggested safe starter change: scaffold a simple, accessible login form in `login.html` with `form#loginForm` and inputs named `username` and `password`. Keep styles inline or in a sibling `styles.css` if the repo grows.

Examples (minimal, explicit)
- Form IDs / names to use so humans and tests can target elements reliably:
  - form id: `loginForm`
  - username input: `name="username" id="username"`
  - password input: `name="password" id="password"`
  - submit button: `id="loginSubmit"`

Developer workflows
- There is no build step. To preview locally:

```bash
# Serve on a local HTTP server (recommended) from repository root
python -m http.server 8000
# then open http://localhost:8000/login.html

# On Windows you may also open directly:
start login.html
```

- If you add JS/CSS or node tooling, document new commands in `README.md` and update this file.

Conventions & patterns for this repo
- Keep changes minimal and self-contained: single-file edits or added sibling assets (e.g., `styles.css`, `script.js`).
- Use semantic HTML and accessible labels for form controls.
- Prefer explicit element IDs (see Examples) instead of brittle selectors.

Integration points and dependencies
- No external services or dependencies were found. If you integrate an auth backend, document the endpoint URL and expected JSON shape in `README.md`.

When to ask before editing
- Large design/feature changes (e.g., adding OAuth, database-backed auth) — always ask.
- If you detect a package.json, build config, or server files, stop and summarize findings before proceeding.

Merge strategy
- If `.github/copilot-instructions.md` already exists, merge by preserving existing human-written guidance and append new, verified notes about discovered files or commands.

If anything above is unclear or you want more examples (e.g., a ready-to-drop login scaffold), tell me which direction you prefer and I will update this file.
