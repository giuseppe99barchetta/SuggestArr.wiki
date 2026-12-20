# Contributing

Thank you for helping. The full guide is [CONTRIBUTING.md](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/CONTRIBUTING.md). Please also follow the [Code of Conduct](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/CODE_OF_CONDUCT.md); see [Accessibility](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/ACCESSIBILITY.md) and [Security](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/SECURITY.md) too.

## Ways to help

- **Report a bug** or **suggest a feature** in a [GitHub issue](https://github.com/giuseppe99barchetta/SuggestArr/issues). Include your version, what you expected, and relevant log lines with tokens and private URLs removed.
- **Improve the docs.** The documentation lives in the repository (`docs/`), so it stays in sync with the code.
- **Send a pull request** for a fix or feature.
- Ask questions and share ideas on [Discord](https://discord.gg/JXwFd3PnXY).

## Pull requests

1. Fork the repository and create your branch from **`nightly`**.
2. Add tests for new code.
3. Update the docs when behaviour or setup changes.
4. Open a pull request with a clear explanation. CI runs on pull requests to `nightly` and `main`.

Checklist: tests added or updated, documentation updated, no hardcoded styles introduced.

## Project layout

| Folder | Content |
| --- | --- |
| `api_service/` | Python backend (Flask-style API, jobs, database layer, tests in `api_service/test`) |
| `client/` | Vue web UI (Tailwind CSS v4), unit tests and Playwright end-to-end tests |
| `docs/` | Installation, Feature, API and other guides |
| `docker/` | Dockerfile and entrypoint |
| `unraid/` | Unraid template |

## Running the checks

```bash
# Backend
python -m pip install -r api_service/requirements.txt -r api_service/requirements.dev.txt
cd api_service && python -m pytest

# Frontend
cd client
npm ci
npm test            # unit tests
npm run lint
npm run lint:styles # advisory style checks
npm run build
npm run test:e2e    # Playwright
```

Run the web UI in development with `npm run serve` (Vite, default port 5173); it talks to a backend on `http://localhost:5000`.

## Frontend rules

The UI is styled with Tailwind CSS v4 utilities in the templates; Vue components have no `<style>` blocks.

- Use the theme colours from `client/src/assets/main.css` (`canvas`, `panel`, `ink`, `brand`, `good`, `caution`, `bad`…) instead of hardcoded hex or rgb values.
- Use `rounded-ctl` for controls and `rounded-card` for cards.
- Reuse the shared `.ui-input`, `.ui-label`, `.ui-btn*` and `.ui-alert-*` classes and the `SectionCard`, `PageHeader` and `AppDialog` components.

## Regenerating screenshots

The screenshots in the repository `README` come from a script that renders the real UI against a mocked API with fictional users: `cd client && npm run screenshots` (set `TMDB_API_KEY` for real posters; without it placeholder titles are used).
