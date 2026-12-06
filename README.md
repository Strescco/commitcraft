# CommitCraft

A tiny, dependency-free **Conventional Commits message generator** for open source contributors. Pick a type, write a short description, preview the message live, and copy it — that's it.

Built for **MLH Global Hack Week: Open Source Week 2026** (Day 4) as part of the challenge *"Use GitHub Copilot to Build a Simple Application"*.

![CommitCraft screenshot](preview.png)

## Why this exists

Good commit messages make open source review faster: maintainers can scan a changelog, `git log` stays readable, and first-time contributors learn a real convention instead of writing `fix stuff` for the fifth time. CommitCraft makes the [Conventional Commits](https://www.conventionalcommits.org/) format effortless.

## Features

- **Type picker** — `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`
- **Scope + description** — with a 72-character counter for the subject line
- **Optional body** — explain the *why*, not the *what*
- **Breaking-change footer** — adds a proper `BREAKING CHANGE:` footer
- **Live preview** — the exact message updates as you type
- **One-click copy** — clipboard API with a fallback for older browsers
- **Random examples** — 8 realistic examples to learn the format
- **Recent messages** — your last 8 copied messages, saved locally (click one to load it back into the form)

## Run it

No build step, no dependencies, no server needed. Just open the file:

```bash
# Option 1: open directly in a browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows

# Option 2: serve it locally (any static server works)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Example output

```
feat(auth): add password reset flow

Users can now request a reset link from the login page.
The token expires after 1 hour.
```

## Tech

- Plain **HTML + CSS + JavaScript** in a single `index.html`
- No frameworks, no build tools, no network calls
- History is stored in `localStorage` only — nothing leaves your browser

## License

MIT — see [LICENSE](LICENSE).
